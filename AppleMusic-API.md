# AppleMusic Project – Team SDLC Guide

> This wiki shows how we builds and ships the AppleMusic tool professionally:
> set up GitHub access (SSH), code structure, Python environments, tests, CI (GitHub Actions), and how to fix common errors.

---

## Quick Links
- [[Setup-SSH]] – add your Mac’s SSH key so `git clone` works without passwords
- [[Local-Dev-&-Tests]] – run the tool locally, keep secrets out of Git
- [[CI-Workflow]] – our GitHub Actions workflow (lint + tests)
- [[Troubleshooting]] – “what went wrong” checklists and fixes

---

## Repository layout (what “good” looks like)
├── .gitignore
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
├── src/
│ └── amt/
│ ├── init.py
│ ├── catalog.py
│ └── cli.py
└── tests/
├── conftest.py
└── test_catalog_search.py


**Why this layout? 
- `src/amt/` holds the actual code; keeping it in `src` avoids accidental imports from the repo root.
- `tests/` contains automated checks so we know if something breaks.
- `pyproject.toml` stores code-style/lint settings so everyone’s editor agrees.

**Important gotcha:**  
Avoid a **basename clash** between code and tests.  
Bad: `src/amt/catalog.py` **and** `tests/test_catalog.py` (pytest may import the wrong file).  
Good: name the test something different, e.g. `tests/test_catalog_search.py`.

---

## Branch & PR flow 

1. Create a feature branch: `git checkout -b feature/<short-name>`
2. Commit small, reviewable changes.
3. Push and open a Pull Request to `main`.
4. CI must be green; at least one review required.
5. Merge; then `git pull` on your local `main`.

**Why this matters:** short-lived branches + CI + reviews = fewer surprises.

