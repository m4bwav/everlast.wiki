Errors a missing or wrong prerequisite gives, and their fixes.

## Git and Bash

- **`'git' is not recognized`** or **`git: command not found`.** See [Install Git](Install-Git), then open a new terminal.

## GitHub CLI

- **`gh: command not found`.** See [Install the GitHub CLI](Install-GitHub-CLI).
- **`HTTP 401` or `To get started with GitHub CLI, please run: gh auth login`.** Sign in ([Sign in](Install-GitHub-CLI#sign-in)).

## Python

- **`'python' is not recognized`** or **`command not found`.** See [Install Python](Install-Python). On macOS and Linux, use `python3`.
- **`SyntaxError` when running `everlast.py`.** The Python is older than 3.9. Check `python --version`.

## Vault

- **`vault: ... (missing)`.** Run `python scripts/everlast.py vault init`, or clone your private vault repository to the path in `everlast.config.json`.
- **`vault sync` fails with an authentication error.** Git cannot reach the vault's remote. Check `git remote -v` in the vault folder and sign in (`gh auth login` for GitHub).
