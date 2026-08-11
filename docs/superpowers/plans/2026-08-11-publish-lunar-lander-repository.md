# Publish Lunar Lander Repository Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish a clean, public GitHub repository that clearly explains and runs the LunarLander neuroevolution project.

**Architecture:** Keep the existing single-script implementation unchanged. Add repository-level documentation and ignore rules, then create a new GitHub repository and push only source and curated documentation.

**Tech Stack:** Python 3, Gymnasium Box2D, NumPy, Git, GitHub CLI.

---

### Task 1: Add Public-Release Ignore Rules

**Files:**
- Create: `.gitignore`

- [ ] Add rules for `.venv/`, `venv/`, `__pycache__/`, generated `log*.txt`, experiment result directories, and local OS/editor files.
- [ ] Confirm `git status --short --ignored` marks environments, caches, and generated logs as ignored while leaving source and documentation eligible for tracking.

### Task 2: Rewrite Project README

**Files:**
- Modify: `README.md`

- [ ] Replace the brief method list with a visitor-oriented README containing the project purpose, algorithm overview, network shape `(8, 12, 2)`, current wind-enabled environment defaults, fitness behavior, setup dependencies, exact mode `0` training and mode `1` evaluation commands, project structure, reproducibility caveats, and MIT license reference.
- [ ] State that training writes `log0.txt` through `log4.txt`, that evaluation accepts a saved log path, and that generated logs are intentionally excluded from the public release.
- [ ] Validate Markdown structure and command references against `NE-LunarLander-alunos.py`.

### Task 3: Create and Push the Public Repository

**Files:**
- No source files beyond `.gitignore` and `README.md`.

- [ ] Inspect `git status`, `git diff`, and `git log --oneline -10`; stage only the README, ignore rules, existing license, source script, report, analysis documents, CSV results, and the approved design/plan docs.
- [ ] Create `ricardoo022/lunar-lander-neuroevolution` as a public GitHub repository with a concise description using `gh repo create --public --source=. --remote=origin`.
- [ ] Commit the curated release with message `Publish Lunar Lander neuroevolution project`.
- [ ] Push the current branch to the new `origin` remote.

### Task 4: Verify Publication

**Files:**
- No additional files.

- [ ] Run `git status --short --ignored` and confirm ignored artifacts are not tracked.
- [ ] Run `gh repo view ricardoo022/lunar-lander-neuroevolution --json name,visibility,url,description` and confirm `PUBLIC`, the expected URL, and the project description.
- [ ] Run `git ls-remote origin` and confirm the pushed branch exists.
- [ ] Check out the committed README content with `git show HEAD:README.md` and confirm it includes installation and usage instructions.
