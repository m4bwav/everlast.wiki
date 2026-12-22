New to this? Do these in order, skipping any you already have.

1. Git, with Git Bash on Windows ([Install Git](Install-Git)).
2. The GitHub CLI, signed in ([Install the GitHub CLI](Install-GitHub-CLI)). Optional; see that page for when you need it.
3. Python 3.9 or later ([Install Python](Install-Python)).
4. The plugin, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

From a clone (not run for this wiki):

<!-- snippets: skip (install commands change the agent setup) -->
```sh
git clone https://github.com/m4bwav/everlast <plugins root>/everlast-protocol
```

Then follow the README's [Install](https://github.com/m4bwav/everlast#install) section for your agent. The easy way is to paste `templates/INSTALL-PROMPT.txt` into your agent and let it do every step, vault included.

## Check the tools

Each of these should print a version:

```sh
git --version
gh --version
python --version
```

On the PC that checked this page, on 2026-12-06:

```text
git version 2.55.0.windows.3
gh version 2.100.0 (2026-09-03)
Python 3.14.6
```

## First run

From the plugin folder:

```sh
python scripts/everlast.py vault where
```

It prints three lines of this form (your folders will differ):

```text
plugin root: C:\Users\you\claude-plugins\everlast-protocol
vault: C:\Users\you\everlast-vault (exists)
registry: C:\Users\you\everlast-vault\registry.json
```

No vault yet? `python scripts/everlast.py vault init` makes one. Then, in a project, ask your agent "set up everlast for this repo", and at the end of work "write down what we learned".
