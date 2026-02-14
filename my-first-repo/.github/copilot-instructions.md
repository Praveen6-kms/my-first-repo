# Copilot instructions for this repository

This repository is a tiny static site. The goal of these instructions is to help AI coding agents be immediately productive and avoid making unsafe or incorrect assumptions.

Summary
- Minimal static website containing `index.html` and two content files: `hobby1.txt` and `hobby2.txt`.
- Repository currently contains an unresolved Git merge conflict inside `index.html` (see example below).

High-level architecture
- No server-side code or build system. Files are served as static assets. Treat the repo as a single-page static site.

Key files and examples
- `index.html`: page entry. Current contents include Git conflict markers with two alternatives:

  - HEAD variant: `<h1>My name is Khan.<img src =""/></h1>`
  - `test-branch` variant: `<h1>My name is Khan.<button>Submit</button></h1>`

- `hobby1.txt`, `hobby2.txt`: plain text content files (inconsistent capitalization). Use them as static content examples.

Discoverable patterns and actionable rules for the agent
- Resolve merge conflicts carefully: do not auto-commit conflict resolutions. Instead, open a short PR or ask the human for confirmation when both sides change UI elements (example: image vs button in `index.html`).
- Preserve user-visible text exactly unless asked to normalize spelling/capitalization.
- This repo has no tests or build system. Safe developer actions include:
  - Run a local static server to preview changes: `python -m http.server 8000` (from repo root) or `npx serve .` if Node is available.
  - Inspect Git branches and history before rewriting shared files: `git status`, `git log --oneline --graph --all`, `git branch --show-current`.

Conventions and style
- Keep changes minimal and focused. This repository appears to be a learning or demo project — avoid large refactors without asking.
- Match existing simple HTML style (no frameworks, no bundlers).

Integration points and external dependencies
- None detected. No package.json, no CI config, no external APIs. Assume only standard tooling (Git, Python, Node optional).

When in doubt
- Ask the repository owner for intent when encountering:
  - Merge conflicts (example: `index.html` conflict markers `<<<<<<<` / `=======` / `>>>>>>>`).
  - Ambiguous content edits (capitalization changes, missing image sources).

Next actions for an agent
- Report the merge conflict and propose one of: keep `img` variant, keep `button` variant, or combine them. Request explicit sign-off before committing.
- Offer to normalize text files (`hobby1.txt` / `hobby2.txt`) if the owner wants consistent capitalization.

If you edit files
- Make a small, well-described commit and include the rationale in the commit message. Prefer opening a PR for non-trivial changes.

Contact
- Ask the repo owner to provide additional conventions if this project grows (e.g., naming rules, formatting preferences, or CI workflows).
