<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `everlast.py` 0.8.11, printed from the tool's own help.

| command | what it does |
|---|---|
| [`init`](#init) | create the doc set in a repository, or its private sidecar or the user tier |
| [`index`](#index) | rebuild INDEX.md from the entries |
| [`note`](#note) | write one entry: a solution, a decision, a plan or a note |
| [`handoff`](#handoff) | replace HANDOFF.md with the text you give |
| [`log`](#log) | record one dated event as a file in log/ |
| [`log-show`](#log-show) | print the events, oldest first |
| [`migrate-log`](#migrate-log) | move an old log.md into the log/ folder |
| [`lint`](#lint) | check links, front matter, sizes and stale entries |
| [`search`](#search) | rank entries against a query (BM25 over title, aliases, tags, summary, body) |
| [`entities`](#entities) | list the canonical entities across entries, with counts; --show NAME lists that entity's entries |
| [`recheck`](#recheck) | read-only: is the entry stale, which cited files changed since it was verified, what proves it |
| [`verify`](#verify) | record a recheck: renew verified and stale\_after, or --failed with what broke |
| [`where`](#where) | read-only: branch, base, commits ahead, uncommitted files, and whether HANDOFF.md names the branch |
| [`maintain`](#maintain) | report upkeep; --apply archives old done/abandoned/superseded entries and rewrites links |
| [`preserve`](#preserve) | keep-every-fact check: recall of OLD's IDs, dates, numbers, paths, URLs and code in NEW (+ --also); arXiv:2607.26637 |
| [`scan`](#scan) | look for private text in a file or folder |
| [`clean`](#clean) | drop hidden characters and break tags imitating agent markup in a file or every .md under a folder |
| [`resolve`](#resolve) | print the folder of the doc set, its sidecar or the user tier |
| [`project`](#project) | register, list or sync the projects the vault knows |
| [`vault`](#vault) | create, back up and sync the private vault |
| [`contribute`](#contribute) | asked once at install: may this install open pull requests with its learnings? (yes\|no\|status) |
| [`pull`](#pull) | update this clone from the official repository (merge on a fork, fast- forward on a plain clone) |
| [`publish`](#publish) | consent-gated: push this install's plugin learnings as a draft pull request |
| [`export`](#export) | put the skills into TARGET/.agents/skills, linked or copied |
| [`pack`](#pack) | write the plugin into one zip file |
| [`promote-scan`](#promote-scan) | find topics written about on several dates, which may belong in a rule |
| [`skill-budget`](#skill-budget) | count what the installed skill descriptions cost at session start |
| [`hook`](#hook) | run, install, remove or print the session hooks |

## Options for every command

```text
usage: everlast.py [-h] [--strict]
                   {init,index,note,handoff,log,log-show,migrate-log,lint,search,entities,recheck,verify,where,maintain,preserve,scan,clean,resolve,project,vault,contribute,pull,publish,export,pack,promote-scan,skill-budget,hook} ...

everlast.py - deterministic helper for the Everlast Protocol (knowledge that outlives sessions, models and tools).

Pure standard library. Every command fails soft (prints a note, exits 0) unless --strict is given,
so it is safe inside hooks. Descended from aidocs.py (the ai-docs-* skills, absorbed 2026-09-13).
Provenance: preserve follows arXiv 2607.26637 (https://arxiv.org/abs/2607.26637), keep-every-fact on rewrites.

Two tiers, one layout ("a docs root"):
  INDEX.md      generated; one line per entry; the only file an always-on pointer names
  HANDOFF.md    continuity: state, decisions, dead ends, next single action (<= 50 lines)
  log.md        append-only: ## [date] op | title
  decisions/    YYYY-MM-DD-slug.md  (why we chose X)
  solutions/    YYYY-MM-DD-slug.md  (problem, dead ends, fix, verified by)
  plans/        YYYY-MM-DD-slug.md  (living plans)
  notes/        YYYY-MM-DD-slug.md  (anything else worth a page)

  project tier   <repo>/ai-docs/            (mode "repo": committed with the project)
                 <vault>/projects/<slug>/ai-docs/ junctioned to <repo>/ai-docs/ and excluded from git (mode "excluded")
                 <vault>/projects/<slug>/private/ the private sidecar every project has (never in the project repo)
  user tier      <vault>/user/              (about the person, their machines, cross-project lessons; PROFILE.md, ENVIRONMENTS.md)

The vault is a private git repository (EVERLAST_VAULT, everlast.config.json, or ~/everlast-vault).

Commands
  init     <repo> [--root DIR]                 scaffold a docs root (idempotent); adopts existing .md files
  pull     [--dry-run]                 update this clone from the official repository; SessionStart says when it is behind
  contribute [yes|no|status]          asked once at install: may this install open pull requests with its learnings?
  publish  [--if-changed] [--dry-run]  consent-gated draft pull request on the official repository (four log kinds only)
  note     <repo> --kind K --title T [--tags a,b] [--aliases a,b] [--summary "when to read it"] [--stale-after DATE|never]
                  [--body-file F | --stdin] [--supersedes PATH] [--private | --user]
  handoff  <repo> (--body-file F | --stdin) [--private | --user]   replace HANDOFF.md
  index    <repo> [--private | --user]         rebuild INDEX.md (an entry past its stale_after shows "(recheck due)")
  lint     <repo> [--stale-days N] [--all]     budgets, headings, dead paths and links, stale, typed Related, stamps, privacy
                                               (top-file link check adapted from github/awesome-copilot (MIT), harvest ac-docs-sync-audit:
                                               https://github.com/github/awesome-copilot/tree/main/skills/docs-sync-audit)
  search   "<query>" [<repo>] [--private] [--user] [--all] [-n 5] [--json]   BM25 over title, aliases, tags, summary, body
  recheck  <entry> [<repo>] [--private | --user]   read-only: stale?, cited files changed in git since verified, Verified by
  where    [<repo>] [-n 10]                    read-only: the code's state for a resume (branch, base, commits ahead,
                                               uncommitted files) and whether HANDOFF.md names this branch
                                               (technique adapted from github/awesome-copilot (MIT), harvest ac-where-was-i:
                                               https://github.com/github/awesome-copilot/tree/main/extensions/where-was-i)
  verify   <entry> [<repo>] [--failed "what broke"] [--note N] [--private | --user]   record a recheck (verified, stale_after, log)
  maintain [<repo>] [--private | --user] [--apply] [--allow-drop]   report recheck-due, archive, duplicate, contradiction, lint items;
                                               --apply only archives done/abandoned/superseded entries and rewrites links
  preserve <old.md> <new.md> [--also F ...] [--min 1.0] [--json]   keep-every-fact check after a rewrite: recall of IDs, dates,
                                               numbers with units, paths, URLs and code spans; exit 1 below --min (arXiv:2607.26637)
  log      <repo> --op OP --title T [--private | --user]
  scan     <repo|path> [--json]                privacy scan of a repo-safe root (people, credentials, redact list)
  resolve  <repo> [--private | --user]         print the docs root a write would go to
  project  register <repo> --mode repo|excluded [--sync push|pr|off] [--slug S] [--no-link] [--root DIR]
  project  status <repo> | list
  project  sync <repo> [--if-changed] [--detach] [--pr] [--dry-run]   mode repo: commit the doc root, push when sure, pull request when not
  vault    init [--path P] | status | sync [--if-changed] [--detach] [--message M] | where
  vault    remote [<url> | --create [name]] [--dry-run]   back the vault up: a private repository you name, or one gh creates (--private)
  export   <target> [--copy]                   put the skills under <target>/.agents/skills (junction or copy)
  pack     [--out DIR]                         everlast-protocol-<ver>.zip and everlast-protocol.plugin (Cowork)
  hook     run | install | uninstall | print   Claude Code hooks (plugin hooks.json normally does this)
  promote-scan <repo> [--min-dates 3] [--json] skill candidates from evidence (unchanged from aidocs)
  skill-budget [--context N] [--roots R ...]

EVERLAST_TODAY=YYYY-MM-DD pins "today" (tests and the benchmark; never set it in normal use).

positional arguments:
  {init,index,note,handoff,log,log-show,migrate-log,lint,search,entities,recheck,verify,where,maintain,preserve,scan,clean,resolve,project,vault,contribute,pull,publish,export,pack,promote-scan,skill-budget,hook}
    init                create the doc set in a repository, or its private sidecar or the user
                        tier
    index               rebuild INDEX.md from the entries
    note                write one entry: a solution, a decision, a plan or a note
    handoff             replace HANDOFF.md with the text you give
    log                 record one dated event as a file in log/
    log-show            print the events, oldest first
    migrate-log         move an old log.md into the log/ folder
    lint                check links, front matter, sizes and stale entries
    search              rank entries against a query (BM25 over title, aliases, tags, summary,
                        body)
    entities            list the canonical entities across entries, with counts; --show NAME lists
                        that entity's entries
    recheck             read-only: is the entry stale, which cited files changed since it was
                        verified, what proves it
    verify              record a recheck: renew verified and stale_after, or --failed with what
                        broke
    where               read-only: branch, base, commits ahead, uncommitted files, and whether
                        HANDOFF.md names the branch
    maintain            report upkeep; --apply archives old done/abandoned/superseded entries and
                        rewrites links
    preserve            keep-every-fact check: recall of OLD's IDs, dates, numbers, paths, URLs
                        and code in NEW (+ --also); arXiv:2607.26637
    scan                look for private text in a file or folder
    clean               drop hidden characters and break tags imitating agent markup in a file or
                        every .md under a folder
    resolve             print the folder of the doc set, its sidecar or the user tier
    project             register, list or sync the projects the vault knows
    vault               create, back up and sync the private vault
    contribute          asked once at install: may this install open pull requests with its
                        learnings? (yes|no|status)
    pull                update this clone from the official repository (merge on a fork, fast-
                        forward on a plain clone)
    publish             consent-gated: push this install's plugin learnings as a draft pull
                        request
    export              put the skills into TARGET/.agents/skills, linked or copied
    pack                write the plugin into one zip file
    promote-scan        find topics written about on several dates, which may belong in a rule
    skill-budget        count what the installed skill descriptions cost at session start
    hook                run, install, remove or print the session hooks

options:
  -h, --help            show this help message and exit
  --strict
```

## init

Create the doc set in a repository, or its private sidecar or the user tier

<details><summary>Usage and options</summary>

```text
usage: everlast.py init [-h] [--root ROOT] [--private | --user] repo

positional arguments:
  repo

options:
  -h, --help   show this help message and exit
  --root ROOT
  --private    the project's private sidecar in the vault
  --user       the user tier in the vault
```

</details>

## index

Rebuild INDEX.md from the entries

<details><summary>Usage and options</summary>

```text
usage: everlast.py index [-h] [--root ROOT] [--private | --user] repo

positional arguments:
  repo

options:
  -h, --help   show this help message and exit
  --root ROOT
  --private    the project's private sidecar in the vault
  --user       the user tier in the vault
```

</details>

## note

Write one entry: a solution, a decision, a plan or a note

<details><summary>Usage and options</summary>

```text
usage: everlast.py note [-h] [--root ROOT] [--private | --user] --kind KIND --title TITLE
                        [--tags TAGS] [--summary SUMMARY] [--body-file BODY_FILE] [--stdin]
                        [--aliases ALIASES] [--alias ALIAS] [--entities ENTITIES]
                        [--evidence EVIDENCE] [--stale-after STALE_AFTER]
                        [--supersedes SUPERSEDES] [--force] [--agent AGENT] [--model MODEL]
                        [--allow-missing] [--allow-private]
                        repo

positional arguments:
  repo

options:
  -h, --help            show this help message and exit
  --root ROOT
  --private             the project's private sidecar in the vault
  --user                the user tier in the vault
  --kind KIND
  --title TITLE
  --tags TAGS
  --summary SUMMARY     one line: when to read this entry (shown in INDEX.md)
  --body-file BODY_FILE
  --stdin
  --aliases ALIASES     other names, comma-separated: synonyms, the tool's own words (search reads
                        them)
  --alias ALIAS         one alias taken verbatim, commas included (the exact error text);
                        repeatable
  --entities ENTITIES   canonical names this entry is about (a tool, service, file, library),
                        comma-separated; `search --entity` and `entities` read them
  --evidence EVIDENCE   one source backing a merged or derived entry (a path, a link, an entry, a
                        log line); repeatable; each adds to proof_count
  --stale-after STALE_AFTER
                        YYYY-MM-DD when a recheck falls due, or never; default today + the kind's
                        window
  --supersedes SUPERSEDES
  --force
  --agent AGENT         provenance: the tool that wrote this (default EVERLAST_AGENT)
  --model MODEL         provenance: the model (default EVERLAST_MODEL)
  --allow-missing
  --allow-private       write despite privacy hits (reviewed)
```

</details>

## handoff

Replace HANDOFF.md with the text you give

<details><summary>Usage and options</summary>

```text
usage: everlast.py handoff [-h] [--root ROOT] [--private | --user] [--body-file BODY_FILE]
                           [--stdin] [--allow-private]
                           repo

positional arguments:
  repo

options:
  -h, --help            show this help message and exit
  --root ROOT
  --private             the project's private sidecar in the vault
  --user                the user tier in the vault
  --body-file BODY_FILE
  --stdin
  --allow-private
```

</details>

## log

Record one dated event as a file in log/

<details><summary>Usage and options</summary>

```text
usage: everlast.py log [-h] [--root ROOT] [--private | --user] --op OP --title TITLE [--body BODY]
                       repo

positional arguments:
  repo

options:
  -h, --help     show this help message and exit
  --root ROOT
  --private      the project's private sidecar in the vault
  --user         the user tier in the vault
  --op OP
  --title TITLE
  --body BODY    a few lines of detail under the title
```

</details>

## log-show

Print the events, oldest first

<details><summary>Usage and options</summary>

```text
usage: everlast.py log-show [-h] [--root ROOT] [--private | --user] [--tail TAIL] repo

positional arguments:
  repo

options:
  -h, --help   show this help message and exit
  --root ROOT
  --private    the project's private sidecar in the vault
  --user       the user tier in the vault
  --tail TAIL  only the last N events
```

</details>

## migrate-log

Move an old log.md into the log/ folder

<details><summary>Usage and options</summary>

```text
usage: everlast.py migrate-log [-h] [--root ROOT] [--private | --user] repo

positional arguments:
  repo

options:
  -h, --help   show this help message and exit
  --root ROOT
  --private    the project's private sidecar in the vault
  --user       the user tier in the vault
```

</details>

## lint

Check links, front matter, sizes and stale entries

<details><summary>Usage and options</summary>

```text
usage: everlast.py lint [-h] [--root ROOT] [--private | --user] [--stale-days STALE_DAYS] [--all]
                        repo

positional arguments:
  repo

options:
  -h, --help            show this help message and exit
  --root ROOT
  --private             the project's private sidecar in the vault
  --user                the user tier in the vault
  --stale-days STALE_DAYS
                        one window for every kind (default: each kind's stale_after window)
  --all                 also lint the private sidecar
```

</details>

## search

Rank entries against a query (BM25 over title, aliases, tags, summary, body)

<details><summary>Usage and options</summary>

```text
usage: everlast.py search [-h] [--root ROOT] [--private] [--user] [--all] [--since SINCE]
                          [--until UNTIL] [--entity ENTITY] [-n N] [--json]
                          query [repo]

positional arguments:
  query            words to rank by; "" with a filter lists what passes, newest first
  repo

options:
  -h, --help       show this help message and exit
  --root ROOT
  --private        also the project's private sidecar
  --user           also the user tier
  --all            every registered project, its sidecar, and the user tier
  --since SINCE    YYYY-MM-DD: only entries written or verified on or after it
  --until UNTIL    YYYY-MM-DD: on or before it
  --entity ENTITY  only entries whose entities: field names it (case-insensitive)
  -n N             hits to print (default 5)
  --json
```

</details>

## entities

List the canonical entities across entries, with counts; --show NAME lists that entity's entries

<details><summary>Usage and options</summary>

```text
usage: everlast.py entities [-h] [--root ROOT] [--private] [--user] [--all] [--show NAME] [--json]
                            [repo]

positional arguments:
  repo

options:
  -h, --help   show this help message and exit
  --root ROOT
  --private
  --user
  --all
  --show NAME
  --json
```

</details>

## recheck

Read-only: is the entry stale, which cited files changed since it was verified, what proves it

<details><summary>Usage and options</summary>

```text
usage: everlast.py recheck [-h] [--root ROOT] [--private | --user] entry [repo]

positional arguments:
  entry        a path, a file name, or part of the title
  repo

options:
  -h, --help   show this help message and exit
  --root ROOT
  --private
  --user
```

</details>

## verify

Record a recheck: renew verified and stale\_after, or --failed with what broke

<details><summary>Usage and options</summary>

```text
usage: everlast.py verify [-h] [--root ROOT] [--private | --user] [--failed WHAT_BROKE]
                          [--note NOTE] [--allow-private]
                          entry [repo]

positional arguments:
  entry                a path, a file name, or part of the title
  repo

options:
  -h, --help           show this help message and exit
  --root ROOT
  --private
  --user
  --failed WHAT_BROKE  the recheck failed: record what broke and mark the entry due now
  --note NOTE          what was re-run, or more detail
  --allow-private
```

</details>

## where

Read-only: branch, base, commits ahead, uncommitted files, and whether HANDOFF.md names the branch

<details><summary>Usage and options</summary>

```text
usage: everlast.py where [-h] [-n N] [repo]

positional arguments:
  repo

options:
  -h, --help  show this help message and exit
  -n N        commits and files to list
```

</details>

## maintain

Report upkeep; --apply archives old done/abandoned/superseded entries and rewrites links

<details><summary>Usage and options</summary>

```text
usage: everlast.py maintain [-h] [--root ROOT] [--private | --user] [--apply] [--allow-drop]
                            [repo]

positional arguments:
  repo

options:
  -h, --help    show this help message and exit
  --root ROOT
  --private
  --user
  --apply       do the deterministic part: archive and relink (never merges, deletes or edits
                content)
  --allow-drop  apply even when the preserve check finds a fact the pass would lose
```

</details>

## preserve

Keep-every-fact check: recall of OLD's IDs, dates, numbers, paths, URLs and code in NEW (+ --also); arXiv:2607.26637

<details><summary>Usage and options</summary>

```text
usage: everlast.py preserve [-h] [--also ALSO] [--min MIN] [--json] old new

positional arguments:
  old
  new

options:
  -h, --help   show this help message and exit
  --also ALSO  archive or split file the content may have moved to (repeatable)
  --min MIN    lowest recall that passes (default 1.0)
  --json
```

</details>

## scan

Look for private text in a file or folder

<details><summary>Usage and options</summary>

```text
usage: everlast.py scan [-h] [--json] path

positional arguments:
  path

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## clean

Drop hidden characters and break tags imitating agent markup in a file or every .md under a folder

<details><summary>Usage and options</summary>

```text
usage: everlast.py clean [-h] [--dry-run] path

positional arguments:
  path

options:
  -h, --help  show this help message and exit
  --dry-run
```

</details>

## resolve

Print the folder of the doc set, its sidecar or the user tier

<details><summary>Usage and options</summary>

```text
usage: everlast.py resolve [-h] [--root ROOT] [--private | --user] repo

positional arguments:
  repo

options:
  -h, --help   show this help message and exit
  --root ROOT
  --private    the project's private sidecar in the vault
  --user       the user tier in the vault
```

</details>

## project

Register, list or sync the projects the vault knows

<details><summary>Usage and options</summary>

```text
usage: everlast.py project [-h] {register,status,list,sync} ...

positional arguments:
  {register,status,list,sync}
    register            add a repository to the vault's list
    status              show how one repository is set up
    list                list the registered projects
    sync                mode repo: commit the doc root only, push the branch when sure, open a
                        pull request when not

options:
  -h, --help            show this help message and exit
```

</details>

## vault

Create, back up and sync the private vault

<details><summary>Usage and options</summary>

```text
usage: everlast.py vault [-h] {init,status,sync,where,remote} ...

positional arguments:
  {init,status,sync,where,remote}
    init                create the vault
    status              show the vault's projects, and whether it is ahead, behind or changed
    sync                commit the vault, pull and push
    where               print the path of the vault
    remote              back the vault up: <url> of a private repository, or --create [name] (gh
                        repo create --private)

options:
  -h, --help            show this help message and exit
```

</details>

## contribute

Asked once at install: may this install open pull requests with its learnings? (yes\|no\|status)

<details><summary>Usage and options</summary>

```text
usage: everlast.py contribute [-h] [{yes,no,status}]

positional arguments:
  {yes,no,status}

options:
  -h, --help       show this help message and exit
```

</details>

## pull

Update this clone from the official repository (merge on a fork, fast- forward on a plain clone)

<details><summary>Usage and options</summary>

```text
usage: everlast.py pull [-h] [--dry-run]

options:
  -h, --help  show this help message and exit
  --dry-run
```

</details>

## publish

Consent-gated: push this install's plugin learnings as a draft pull request

<details><summary>Usage and options</summary>

```text
usage: everlast.py publish [-h] [--if-changed] [--dry-run]

options:
  -h, --help    show this help message and exit
  --if-changed
  --dry-run
```

</details>

## export

Put the skills into TARGET/.agents/skills, linked or copied

<details><summary>Usage and options</summary>

```text
usage: everlast.py export [-h] [--copy] target

positional arguments:
  target

options:
  -h, --help  show this help message and exit
  --copy
```

</details>

## pack

Write the plugin into one zip file

<details><summary>Usage and options</summary>

```text
usage: everlast.py pack [-h] [--out OUT]

options:
  -h, --help  show this help message and exit
  --out OUT
```

</details>

## promote-scan

Find topics written about on several dates, which may belong in a rule

<details><summary>Usage and options</summary>

```text
usage: everlast.py promote-scan [-h] [--root ROOT] [--min-dates MIN_DATES] [--context CONTEXT]
                                [--json]
                                repo

positional arguments:
  repo

options:
  -h, --help            show this help message and exit
  --root ROOT
  --min-dates MIN_DATES
  --context CONTEXT
  --json
```

</details>

## skill-budget

Count what the installed skill descriptions cost at session start

<details><summary>Usage and options</summary>

```text
usage: everlast.py skill-budget [-h] [--context CONTEXT] [--roots [ROOTS ...]] [--verbose]

options:
  -h, --help           show this help message and exit
  --context CONTEXT
  --roots [ROOTS ...]
  --verbose
```

</details>

## hook

Run, install, remove or print the session hooks

<details><summary>Usage and options</summary>

```text
usage: everlast.py hook [-h] [--settings SETTINGS] [--event EVENT] {run,install,uninstall,print}

positional arguments:
  {run,install,uninstall,print}

options:
  -h, --help            show this help message and exit
  --settings SETTINGS
  --event EVENT
```

</details>

## project register

Add a repository to the vault's list

<details><summary>Usage and options</summary>

```text
usage: everlast.py project register [-h] --mode {repo,excluded} [--slug SLUG] [--no-link]
                                    [--root ROOT] [--sync {push,pr,off}]
                                    repo

positional arguments:
  repo

options:
  -h, --help            show this help message and exit
  --mode {repo,excluded}
  --slug SLUG
  --no-link
  --root ROOT
  --sync {push,pr,off}  mode repo: push the docs at session end (push, default; pull request when
                        unsure), always pr, or off
```

</details>

## project status

Show how one repository is set up

<details><summary>Usage and options</summary>

```text
usage: everlast.py project status [-h] repo

positional arguments:
  repo

options:
  -h, --help  show this help message and exit
```

</details>

## project list

List the registered projects

<details><summary>Usage and options</summary>

```text
usage: everlast.py project list [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## project sync

Mode repo: commit the doc root only, push the branch when sure, open a pull request when not

<details><summary>Usage and options</summary>

```text
usage: everlast.py project sync [-h] [--if-changed] [--detach] [--pr] [--dry-run] repo

positional arguments:
  repo

options:
  -h, --help    show this help message and exit
  --if-changed
  --detach
  --pr          always the pull request route
  --dry-run
```

</details>

## vault init

Create the vault

<details><summary>Usage and options</summary>

```text
usage: everlast.py vault init [-h] [--path PATH] [--owner OWNER]

options:
  -h, --help     show this help message and exit
  --path PATH
  --owner OWNER
```

</details>

## vault status

Show the vault's projects, and whether it is ahead, behind or changed

<details><summary>Usage and options</summary>

```text
usage: everlast.py vault status [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## vault sync

Commit the vault, pull and push

<details><summary>Usage and options</summary>

```text
usage: everlast.py vault sync [-h] [--if-changed] [--detach] [--message MESSAGE]

options:
  -h, --help         show this help message and exit
  --if-changed
  --detach
  --message MESSAGE
```

</details>

## vault where

Print the path of the vault

<details><summary>Usage and options</summary>

```text
usage: everlast.py vault where [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## vault remote

Back the vault up: &lt;url> of a private repository, or --create \[name\] (gh repo create --private)

<details><summary>Usage and options</summary>

```text
usage: everlast.py vault remote [-h] [--create [CREATE]] [--dry-run] [url]

positional arguments:
  url

options:
  -h, --help         show this help message and exit
  --create [CREATE]  create a private GitHub repository with gh (default name everlast-vault)
  --dry-run
```

</details>
