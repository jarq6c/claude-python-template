# GUIDE.md

Reference material for this template: what each file is for, the Claude Code
settings, how to protect `main`, troubleshooting, and practices to adopt as
your project grows. [README.md](README.md) has the setup steps and the
workflow, and links here for the details.

## What's included

| Path | Purpose |
|---|---|
| `CLAUDE.md` | How Claude works: the development workflow, review gates, Git branching, pull request contents, and what needs approval. Claude Code loads it in every session. |
| `STYLE.md` | Style, standards, and coding conventions for Python code, tests, tooling, and documentation. |
| `LIFECYCLE.md` | The development stages, from requirements analysis to maintenance, and what starts and ends each one. |
| `GUIDE.md` | This reference: files, settings, troubleshooting, protecting `main`, and going further. |
| `SPEC.md` | The project's requirements, with IDs such as `REQ-001-NSE`, public interfaces, and checkable acceptance criteria. |
| `.claude/settings.json` | Claude Code permission rules and hooks (see below). |
| `pyproject.toml` | Package metadata, the pixi environments and tasks, and tool settings. |
| `pixi.lock` | Exact versions of every package in the development environment. |
| `src/example_package/` | The example package. |
| `tests/` | Tests for the example package, mapped to the acceptance criteria in `SPEC.md`. |
| `mkdocs.yml`, `docs/` | The documentation site, built with Zensical. API pages come from docstrings, and LaTeX math in pages and docstrings is rendered with KaTeX. |
| `.github/workflows/` | `ci.yml` runs the checks and builds the docs on every pull request. `docs.yml` publishes the docs to GitHub Pages from `main`. |
| `.github/rulesets/protect-main.json` | A branch ruleset for `main` that you import once (see [Protecting `main`](#protecting-main)). |
| `.github/CODEOWNERS` | A commented-out template for assigning reviewers to files (see [Going further](#going-further)). |
| `SECURITY.md` | How to report a vulnerability privately. |
| `.flake8`, `.gitattributes`, `.gitignore` | Linter settings, lock file handling, and ignored files, including the local `HANDOFF.md`. |

## Claude Code settings

**Permissions.** By default, Claude asks before every shell command and every
file edit. Reading and searching files does not prompt. `.claude/settings.json`
pre-approves nothing. Its only rules are a short `deny` list that blocks force
pushes, `git reset --hard`, recursive deletes, `pip`, `uv`, and reading `.env`
files. The deny rules match command text, so they are a backstop, not a
guarantee: the prompt is the main protection.

**Changing the defaults for yourself.** To stop prompts for commands you
trust, add your own rules to `.claude/settings.local.json`. This file is
ignored by Git, so your choices stay on your machine. Choosing **Yes, don't
ask again** at a prompt saves a rule there for you, or you can create the file
yourself:

```json
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(pixi run check)"
    ]
  }
}
```

Allow exact commands rather than broad patterns: `Bash(pixi run *)`, for
example, would approve any command that pixi can run. Your local rules add to
the project's rules, and the project's `deny` rules still apply.

**Secret files.** Only `.env` and `.env.*` at the repository root are blocked
from reading. If your project keeps other secrets, such as `.env` files in
subfolders, private keys, or `~/.pypirc`, add matching `Read` rules to `deny`,
for example `"Read(./**/.env)"` or `"Read(./**/*.pem)"`.

**Hooks.**
- At the start of each session, the contents of `HANDOFF.md` are loaded into
  Claude's context, after a line giving the time the file was last modified.
  Claude reports that time to you and compares it with the file's own
  `Last updated` line. A later change you did not make is a warning sign: see
  [Dependencies and prompt injection](#going-further).
- After each file Claude edits or writes, `pixi run format` runs, so code
  always matches `STYLE.md` and pull requests never contain formatting-only
  changes.

## Troubleshooting

| Problem | Fix |
|---|---|
| `pixi: command not found` after installing pixi | Open a new terminal. If it is still not found, add `~/.pixi/bin` to `PATH` in your shell profile, such as `~/.bashrc`. |
| CI fails with `lock file not up-to-date with the workspace` | `pyproject.toml` changed without updating `pixi.lock`, often after a rename. Run `pixi install`, commit `pixi.lock`, and push. |
| The documentation site returns 404 | Set **Settings → Pages → Source** to **GitHub Actions**, then wait for the Docs workflow on `main` to finish. |
| A hook error or timeout after Claude's first edit | The format hook may be installing the environment, which can take longer than the hook's 60-second limit. Run `pixi install` before starting Claude. |
| Claude cannot open issues or pull requests | Connect Claude to GitHub (see [Your first session](README.md#your-first-session)). |
| `HANDOFF.md` is missing in a Claude Code on the web session | Each new session starts from a fresh copy of the repository. Tell Claude which issue or pull request to pick up. |

## Protecting `main`

Repositories created from a template do not copy its branch rules, so set
them up once in each new repository:

1. Get a copy of the ruleset file on your computer. The import asks you to
   upload a file, so it must be saved locally first. If you cloned the
   repository, it is already there at `.github/rulesets/protect-main.json`.
   If not, open that file in your repository on GitHub and choose
   **Download raw file** (the download icon above the file's contents).
2. Open **Settings → Rules → Rulesets**.
3. Choose **New ruleset → Import a ruleset**, and select
   `protect-main.json` from where you saved it.
4. Review the rules and choose **Create**.

The ruleset applies to the default branch. It:

- requires every change to arrive through a pull request;
- requires the `check` job in `ci.yml` to pass before merging;
- requires 0 approvals, so a solo developer can merge their own pull
  requests without bypassing the rules;
- blocks deleting the branch and force pushing to it.

The `check` status appears after CI has run once. If the import cannot find
it, run CI on a pull request first, then add it under **Require status
checks to pass**.

**Working with a team.** Raise **Required approvals** to 1 or more, so every
change gets a second reader. Then consider **Dismiss stale pull request
approvals when new commits are pushed**, so an approval covers the final
code, and **Require review from Code Owners** (see below).

## Going further

The template leaves these practices off by default, because each adds setup
or extra pull requests. Consider them as your project grows.

**Assign code owners.** `.github/CODEOWNERS` lists who reviews which files.
Every line ships commented out. Uncomment the lines you want and replace
`@your-username` with your GitHub username or team. GitHub then requests a
review from the owners whenever a pull request changes their files. The most
useful entries cover the files that control what runs automatically:
`.claude/`, `.github/`, `pyproject.toml`, and `pixi.lock`. To make that
review required, turn on **Require review from Code Owners** in the ruleset.
Leave it off if you work alone: you cannot approve your own pull requests, so
it would block every merge.

**Pin GitHub Actions to commit SHAs.** The workflows refer to actions by
version tag, such as `actions/checkout@v7.0.1`. A tag can be moved to
different code after you start using it; a full commit SHA cannot. To pin,
replace each tag with its commit SHA and keep the tag in a comment, for
example `actions/checkout@<sha> # v7.0.1`. Then add a
`.github/dependabot.yml` that updates the `github-actions` ecosystem, so
Dependabot opens pull requests when new versions come out:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    groups:
      actions:
        patterns: ["*"]
```

**Keep dependencies current.** `pixi.lock` keeps every package at the
version it was locked at, including any with known security problems. About
once a month, update it in its own pull request:

```bash
pixi update
```

```bash
pixi run check
```

Review the changes to `pixi.lock` in the pull request, and merge once CI
passes.

**Dependencies and prompt injection.** Code in a Python package runs when
the package is installed or imported, and `pixi run check` imports your
dependencies on every run. A compromised package, or one you add to try out,
can do two things that affect Claude. It can print text that tries to steer
Claude, which reaches Claude as command output. Or it can quietly edit files
that Git ignores and that Claude trusts, such as `HANDOFF.md`,
`.claude/settings.local.json`, or `~/.claude/settings.json`. Changes to
those files never appear in a pull request. To lower the risk:

- Try new packages away from your project: in a scratch pixi project in
  another folder, a cloud session, or a container.
- Prefer packages from conda-forge over `pypi-dependencies`. Installing a
  PyPI package from source runs its build code.
- When a pull request adds or updates a dependency, read the `pixi.lock`
  changes, not just `pyproject.toml`.
- Now and then, list the ignored files with `git status --ignored`, and read
  `.claude/settings.local.json` and `~/.claude/settings.json` for rules or
  hooks you did not add.
- Stay in the default permission mode, where Claude asks first, while you
  work on dependencies. Before approving, read any command that touches
  `.claude/`, `CLAUDE.md`, `HANDOFF.md`, the network, or `git push`.

**Check secret scanning.** Under **Settings → Advanced Security**, make sure
**Secret scanning** and **Push protection** are on. Push protection rejects
a push that contains a known kind of secret, such as an API key, before it
reaches GitHub.
