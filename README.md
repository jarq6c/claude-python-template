# claude-python-template

[![CI](https://github.com/jarq6c/claude-python-template/actions/workflows/ci.yml/badge.svg)](https://github.com/jarq6c/claude-python-template/actions/workflows/ci.yml)
[![Docs](https://github.com/jarq6c/claude-python-template/actions/workflows/docs.yml/badge.svg)](https://jarq6c.github.io/claude-python-template/)

A template for Python projects developed with [Claude Code](https://code.claude.com/docs).
It sets up a review-gated workflow: Claude proposes each change, the developer
reviews it on GitHub, and nothing moves forward without approval.

The template ships with a small working example, `example_package`, which
computes the Nash-Sutcliffe efficiency of simulated streamflow. It shows one
requirement carried from `SPEC.md` through code, tests, CI, and published
documentation: <https://jarq6c.github.io/claude-python-template/>.

[GUIDE.md](GUIDE.md) has the reference material: what each file is for, the
Claude Code settings, troubleshooting, protecting `main`, and practices to
adopt as your project grows.

## Getting started

This template is intended for Linux. The development environment is locked
for `linux-64` only.

Install [pixi](https://pixi.sh), then open a new terminal and check that it
is found:

```bash
pixi --version
```

If the command is not found, see [Troubleshooting](GUIDE.md#troubleshooting). Then,
from the repository:

```bash
pixi install
```

```bash
pixi run check
```

`pixi run check` runs the format check, lint, type check, and tests. Other tasks:

| Task | Runs |
|---|---|
| `pixi run format` | isort, then black, on `src` and `tests` |
| `pixi run docs` | Builds the documentation site into `site/`, failing on warnings |
| `pixi run build` | Builds the package and checks it with `twine` |

## How the workflow works

1. **Specify.** Write the requirements in `SPEC.md`. Claude never invents
   requirements; work the spec doesn't cover needs your explicit instructions.
2. **Design.** Claude proposes each change as a GitHub issue or draft pull
   request, then stops for your approval.
3. **Implement.** Claude makes only the approved change, on a new branch named
   `claude/<short-description>`.
4. **Review.** Claude opens one small pull request at a time, lists the
   decisions you need to review, and reports every check as passed, failed,
   skipped, not available, or not run. You resolve review threads; Claude
   replies with the commit that addressed each one.

Between sessions, Claude keeps notes in `HANDOFF.md`, a local file that is
never committed. It records the current state, the next action, blockers, and
open questions. A new session in Claude Code on the web starts from a fresh
copy of the repository, so it does not have the notes from earlier sessions
(resuming the same session keeps them). There, the issues and pull requests
are the lasting record: start by naming the open issue or pull request.

## Using this template

1. Click **Use this template** on GitHub to create a new repository, then
   clone it.
2. Set up the environment and run the checks, as described in
   [Getting started](#getting-started).
3. To publish documentation, set **Settings → Pages → Source** to
   **GitHub Actions**.
4. Protect `main` by importing the ruleset, as described in
   [Protecting `main`](GUIDE.md#protecting-main).
5. Under **Settings → Advanced Security** (called **Code security** on some
   accounts), turn on **Dependabot alerts**, **Dependabot security updates**,
   and **Private vulnerability reporting**. `SECURITY.md` points reporters to
   the last one.
6. Rename the example package for your project. You can ask Claude to do
   this in your first session (see [Your first session](#your-first-session)),
   or do it yourself:
   1. Rename the package folder, using your package's name in place of
      `your_package`:

      ```bash
      git mv src/example_package src/your_package
      ```

   2. Replace every remaining mention, including those in `pyproject.toml`,
      the tests, `docs/`, `mkdocs.yml`, and `SPEC.md`. This lists them:

      ```bash
      git grep -n example_package -- ':!pixi.lock'
      ```

   3. Replace the links to this template's repository, such as the badges
      and URLs in `README.md`, `mkdocs.yml`, and `[project.urls]` in
      `pyproject.toml`. This lists them:

      ```bash
      git grep -n jarq6c
      ```

      Also set `authors` in `pyproject.toml`.
   4. Update `pixi.lock` for the new name, then run the checks. Commit
      `pixi.lock` with the rename. Skipping this step makes CI fail, because
      CI only installs from an up-to-date lock file.

      ```bash
      pixi install
      ```

      ```bash
      pixi run check
      ```

   5. Rewrite the top of this README to describe your project. Keep the
      sections you still find useful.
7. Replace the example requirements in `SPEC.md` with your project's, and set
   its `Status` line as appropriate to `alpha`, `beta`, `candidate`, or
   `release`.
8. Adjust `STYLE.md` if your project uses different conventions.

## Your first session

**Connect Claude to GitHub.** Claude proposes work as GitHub issues and pull
requests, so it needs access to your repository:

- In Claude Code on your computer, install the
  [GitHub CLI](https://cli.github.com) and sign in:

  ```bash
  gh auth login
  ```

- In Claude Code on the web, connect GitHub in the Claude app when you start
  a session.

**What to expect.**

- Claude asks before every shell command and every file edit. Read each
  command before approving it. See [Claude Code settings](GUIDE.md#claude-code-settings)
  for how to stop prompts for commands you trust.
- If `HANDOFF.md` exists, Claude tells you when it was last modified. There is
  none in a new repository.
- Claude does not start work right away. It first proposes the change as a
  GitHub issue and stops. Comment on the issue to approve it or ask for
  changes, then tell Claude. After the work, it opens a pull request and stops
  again for your review.

**A first prompt.** Renaming the example package is a good first task: every
new project needs it, and it walks through the whole workflow, from issue to
merged pull request. For example:

> Rename `example_package` to `flow_metrics`, following the rename steps in
> README.md.

After that, start on your own project:

> Help me write the first requirement in SPEC.md. The package should …

## License

Apache License 2.0. See `LICENSE`.
