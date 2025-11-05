# AppleMusic Project – Full Wiki Guide

> This guide walks through everything we’ve done — from GitHub SSH setup to Python project structure, CI/CD, testing, and troubleshooting.  
---

## 🧭 1. Repository Overview

### Folder structure
```
API/AppleMusic/
├── .gitignore
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
├── src/
│   └── amt/
│       ├── __init__.py
│       ├── catalog.py
│       └── cli.py
└── tests/
    ├── conftest.py
    └── test_catalog_search.py
```

### Key notes
- `src/amt/` → main program code  
- `tests/` → automated tests  
- `.venv`, `.env`, and caches (`.ruff_cache`, `.pytest_cache`) stay **local only** (ignored by `.gitignore`)
- Don’t name tests the same as code files (e.g., avoid `catalog.py` + `test_catalog.py` → name test as `test_catalog_search.py`).

---

## 🔐 2. Setting Up SSH for GitHub (macOS)

> SSH keys let your Mac connect securely to GitHub — no passwords required.

### Step-by-step
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
eval "$(ssh-agent -s)"
ssh-add -K ~/.ssh/id_ed25519      # (or use --apple-use-keychain on newer macOS)
pbcopy < ~/.ssh/id_ed25519.pub    # copies the key to clipboard
```

Then go to:  
**GitHub Web → Settings → SSH and GPG keys → New SSH key → Paste → Save**

Verify connection:
```bash
ssh -T git@github.com
# Expected output: “Hi <username>! You've successfully authenticated…”
```

If you used a custom filename (e.g. `60526063`), add this to `~/.ssh/config`:
```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/60526063
    AddKeysToAgent yes
    UseKeychain yes
```

---

## 🧱 3. Local Development Setup

### Create environment
```bash
cd API/AppleMusic
python -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt -r requirements-dev.txt
```

### Add your Apple Music API token
```bash
cp .env.example .env
# then edit .env and add:
# APPLE_MUSIC_DEV_TOKEN=your_token_here
# STOREFRONT=gb
```
Never commit `.env` — it’s ignored in `.gitignore`.

### Run lint and tests
```bash
export PYTHONPATH=src
ruff check src tests --fix
pytest -q
```

### Run the CLI app
```bash
python -m amt.cli "taylor swift anti-hero" --limit 5 --csv results.csv
```
✅ This searches Apple Music and saves results in a CSV file.

---

## 🧩 4. Core Python Code

### `src/amt/catalog.py`
```python
import os
import requests
from dotenv import load_dotenv

def _headers():
    load_dotenv()
    token = os.getenv("APPLE_MUSIC_DEV_TOKEN")
    if not token:
        raise RuntimeError("APPLE_MUSIC_DEV_TOKEN not set.")
    return {"Authorization": f"Bearer {token}"}

def search_songs(query, limit=10, storefront=None):
    if not query or not query.strip():
        return []
    store = storefront or os.getenv("STOREFRONT", "gb")
    url = f"https://api.music.apple.com/v1/catalog/{store}/search"
    params = {"term": query, "types": "songs", "limit": limit}
    resp = requests.get(url, headers=_headers(), params=params)
    resp.raise_for_status()
    return resp.json().get("results", {}).get("songs", {}).get("data", [])
```

---

### `src/amt/cli.py`
```python
import argparse, csv
from pathlib import Path
from .catalog import search_songs

def main():
    p = argparse.ArgumentParser(prog="apple-music", description="Search Apple Music")
    p.add_argument("query", nargs="*", help="search terms")
    p.add_argument("--limit", type=int, default=10)
    p.add_argument("--csv", dest="csv_path")
    a = p.parse_args()

    q = " ".join(a.query) if a.query else "beatles here comes the sun"
    songs = search_songs(q, limit=a.limit)
    if not songs:
        print("No results."); return 0

    for i, s in enumerate(songs, 1):
        at = s["attributes"]
        print(f"{i:2d}. {at['artistName']} — {at['name']} ({at.get('albumName','')})")

    if a.csv_path:
        rows = [{"artist": s["attributes"].get("artistName",""),
                 "track":  s["attributes"].get("name",""),
                 "album":  s["attributes"].get("albumName","")} for s in songs]
        pth = Path(a.csv_path)
        with pth.open("w", newline="", encoding="utf-8") as f:
            w = csv.DictWriter(f, fieldnames=["artist","track","album"])
            w.writeheader(); w.writerows(rows)
        print(f"Wrote {len(rows)} rows to {pth}")
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

---

## 🧪 5. Tests

### `tests/conftest.py`
```python
import sys
from pathlib import Path
# Ensure 'src' folder is discoverable for imports
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
```

### `tests/test_catalog_search.py`
```python
import os
from amt.catalog import search_songs

def test_search_songs_parses_response(monkeypatch):
    class FakeResp:
        def raise_for_status(self): pass
        def json(self):
            return {"results":{"songs":{"data":[
                {"attributes":{"artistName":"Artist","name":"Track","albumName":"Album"}}
            ]}}}
    def fake_get(url, headers=None, params=None, timeout=30):
        assert params["term"]; assert params["types"] == "songs"
        return FakeResp()

    os.environ["APPLE_MUSIC_DEV_TOKEN"] = "fake"
    import requests
    monkeypatch.setattr(requests, "get", fake_get)

    songs = search_songs("anything", limit=5)
    assert len(songs) == 1
    assert songs[0]["attributes"]["name"] == "Track"
```

---

## ⚙️ 6. GitHub CI Workflow

Create the file:  
`.github/workflows/ci-applemusic.yml`

```yaml
name: AppleMusic CI

on:
  push:
    branches: [ main ]
    paths: ['API/AppleMusic/**']
  pull_request:
    paths: ['API/AppleMusic/**']

jobs:
  build-test:
    runs-on: ubuntu-latest
    env:
      PYTHONPATH: API/AppleMusic/src
      APPLE_MUSIC_DEV_TOKEN: fake

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: |
          python -m pip install -r API/AppleMusic/requirements.txt
          python -m pip install -r API/AppleMusic/requirements-dev.txt

      - name: Lint & test
        run: |
          ruff check API/AppleMusic/src API/AppleMusic/tests --fix
          pytest -q API/AppleMusic
```

---

## 🔄 7. Git & Branch Workflow (Team of 5)

```bash
# create a feature branch
git checkout -b feature/add-cli-option

# after editing files
git add .
git commit -m "Add new CLI export option"
git push -u origin feature/add-cli-option
```

Then open a **Pull Request (PR)** on GitHub → wait for CI green check → **Merge** into `main`.

To sync your local main:
```bash
git checkout main
git pull origin main
```

---

## 🧰 8. Troubleshooting Quick Guide

### “Permission denied (publickey)”
→ Add your SSH key to GitHub (see SSH setup section).

### Ruff “import order” errors
```bash
ruff check src tests --fix
```

### Pytest “import file mismatch”
Rename the test file:
```bash
mv tests/test_catalog.py tests/test_catalog_search.py
find . -name "__pycache__" -type d -exec rm -rf {} +
```

### ModuleNotFoundError: amt
```bash
export PYTHONPATH=src
```

### Files missing on GitHub
You may be on a feature branch. Push it:
```bash
git push -u origin <branch-name>
```

---

## 🧾 9. Diagnostic Commands

```bash
git status -sb
git rev-list --left-right --count @{u}...HEAD 2>/dev/null || echo "No upstream set"
git log --oneline -3
git ls-files | grep '^API/AppleMusic'
find API/AppleMusic -maxdepth 2 -print
```

---

## ✅ 10. What Success Looks Like

- `pytest -q` → shows ✅ all tests passed  
- CI workflow → green check mark on GitHub  
- Folder structure → matches example  
- `.env`, `.venv`, `.ruff_cache`, `.pytest_cache` → not committed

**You are now fully set up for collaborative development with GitHub and Python 🚀**
