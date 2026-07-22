# AGENTS.md

## Project overview

This repository is the **「代码随想录」LeetCode study guide** — a **Markdown-only** documentation tree (`README.md`, `problems/`, `pics/`). There is no web app, `package.json`, Docker Compose stack, or CI pipeline in this clone.

Primary workflow: read articles in order from `README.md`, optionally copy C++ (or other language) snippets from problem pages and compile locally for debugging.

## Cursor Cloud specific instructions

### What does not exist here

- No `npm` / `pnpm` / `pip` install step for the repo itself
- No dev server, database, or `.env` files
- No `make lint`, `make test`, or GitHub Actions workflows

### Toolchain for local code from articles

- **C++ (recommended in README):** `g++` is sufficient. Example compile:

  ```bash
  g++ -std=c++17 -Wall -O2 -o /tmp/solution /tmp/solution.cpp && /tmp/solution
  ```

- Snippets in `.md` files are often **LeetCode `Solution` class only** — add your own `main()` and includes (`iostream`, `vector`, etc.) as shown in `problems/前序/力扣上的代码想在本地编译运行？.md`.

- Other languages appear in some problem pages (Java, Python, Go, JavaScript); install those runtimes only if you need them — they are not repo dependencies.

### Smoke checks (environment healthy)

1. `test -f README.md && find problems -name '*.md' | wc -l` — expect hundreds of problem markdown files (currently ~289 under `problems/`).
2. Optional: compile/run a copied snippet (e.g. LeetCode 746 or 704 examples from the 前序 / 0704 articles).

### Services

| Service | Required? |
|---------|-----------|
| Any in-repo server | No |
| LeetCode (external) | Only when submitting solutions online |

### Git

- Default branch: `master`
- No pre-commit hooks or Husky in this repository
