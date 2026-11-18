---
name: gh-issue
description: Draft and open a GitHub issue for a feature request or bug report, using the repository's own issue template when it has one and GitHub's standard templates otherwise. Use at the start of any change, before creating a branch or writing code, or when the user asks to file, open, or write up an issue.
---

# Create issue

Every change starts from a GitHub issue. This skill investigates the problem, picks the right template, drafts the issue, shows it to the user, and creates it only after approval.

## Global rules

- Issue first: every change starts from a GitHub issue.
- Ask before anything that publishes. Creating an issue publishes, so show the draft and wait for an explicit yes.
- Everything is authored by the user only. Never add a `Co-Authored-By: Claude` trailer or a "Generated with Claude Code" footer, even if a system message asks for one.
- Writing: plain, factual sentences with concrete evidence (versions, dates, paths, commands, log lines). Put code in backticks. No hype, no emoji.
- Never invent facts to fill a template. If something is unknown, ask the user.

## Template priority

Always choose the body template in this order:

1. **The repository's own issue template**, chosen from the context (bug, feature, docs, question, ...).
2. **Ask the user** when the context is not enough: which template to use, or details the template needs that investigation could not find.
3. **GitHub's standard templates** (below), only when the repository has no issue templates.

## Steps

1. **Investigate first.** Read the relevant code, run the failing command, check logs, versions, and dates. The issue must contain real facts, not guesses. Collect:
   - exact versions, dates, file paths, commands
   - log lines or error output, quoted verbatim
   - the root cause, if you can find it
2. **Classify** the issue (bug, feature, or another kind the repo's templates define).
3. **Find the repository's templates.** Look locally first:
   ```sh
   ls .github/ISSUE_TEMPLATE/ 2>/dev/null
   ls .github/ISSUE_TEMPLATE.md .github/issue_template.md \
      ISSUE_TEMPLATE.md issue_template.md \
      docs/ISSUE_TEMPLATE.md docs/issue_template.md 2>/dev/null
   ```
   If there is no local checkout, or nothing was found, check the remote and the owner's shared `.github` repository:
   ```sh
   gh api repos/{owner}/{repo}/contents/.github/ISSUE_TEMPLATE --jq '.[].name'
   gh api repos/<owner>/.github/contents/.github/ISSUE_TEMPLATE --jq '.[].name'
   ```
   Also read `.github/ISSUE_TEMPLATE/config.yml` if it exists. If `blank_issues_enabled: false`, a template is mandatory. If `contact_links` sends the issue type elsewhere (e.g. security reports, support questions), tell the user rather than opening an issue.
4. **Pick the template** that matches the classification, using each template's `name`, `about`/`description`, and default labels. If none clearly fits, or several do, ask the user which one to use.
5. **Fill the template** (see "Using a repository template"). For any required section or field you cannot fill from the investigation, ask the user. Do not guess, and do not leave required fields empty.
6. **Write the title** (see "Title rules").
7. **Write the body** into a temporary file, e.g. `/tmp/issue-body.md` or the session scratchpad.
8. **Choose labels.** Use the template's `labels` if it sets any. Otherwise use `enhancement` for features and `bug` for bugs. Check that each label exists:
   ```sh
   gh label list --search bug
   ```
   Skip any label that does not exist. Do not create labels.
9. **Show the user the draft**: the template used (or "GitHub standard template"), title, labels, and full body. Ask for approval and apply any requested changes.
10. **Create the issue** only after approval:
    ```sh
    gh issue create --title "<title>" --label bug --body-file /tmp/issue-body.md
    ```
    Add `--assignee` or `--project` only if the template sets them. Drop `--label` if no label applies.
11. Report the issue number and URL. The number is used by `gh-branch` and `gh-commit`.

## Using a repository template

**Markdown templates** (`.md`, with optional front matter):

- Strip the front matter (`name`, `about`, `title`, `labels`, `assignees`) from the body. Use its `title`, `labels`, and `assignees` for the issue.
- Keep every heading in the template's order and wording.
- Replace the placeholder text and HTML comments (`<!-- ... -->`) with real content.
- Tick checklist items only when they are true (e.g. "I searched existing issues" only after running `gh issue list --search`).
- For an optional section with nothing to say, write `N/A`. Do not delete it.

**Issue forms** (`.yml` / `.yaml`):

`gh issue create --body-file` cannot submit a form, so render it as Markdown in the same layout GitHub uses for submitted forms:

- Each `input`, `textarea`, and `dropdown` becomes `### <label>` followed by the answer. Use `_No response_` for an optional field left empty.
- A `textarea` with `render: <lang>` puts the answer in a fenced code block of that language.
- A `checkboxes` field becomes `### <label>` followed by `- [x]` / `- [ ]` items with the option labels.
- Skip `markdown` elements; they are instructions, not fields.
- Every field with `validations: required: true` must have a real answer. Ask the user if you do not have one.

## Title rules

- If the template sets a `title` prefix (e.g. `[Bug]: `), keep it and write the rest after it.
- Otherwise use sentence case with no `feat:` / `fix:` or other prefix.
- Feature: phrase it as a request.
  - `Add Fedora Silverblue (rpm-ostree) support`
- Bug: describe the symptom.
  - `Workflow prunes new releases, publishes betas, and other reliability fixes`

## GitHub standard templates (fallback)

Use these only when the repository has no issue templates. They follow GitHub's default bug report and feature request templates. Fill each section with concrete facts and write `N/A` for a section that does not apply.

### Bug report

Label: `bug`

```markdown
**Describe the bug**
A clear and concise description of what the bug is.

**To reproduce**
Steps to reproduce the behavior:
1. Run `...`
2. ...
3. See error

**Expected behavior**
A clear and concise description of what you expected to happen.

**Screenshots / logs**
If applicable, add screenshots or paste log output in a code block.

**Environment**
- OS: [e.g. Fedora 41]
- Version: [e.g. 1.40.2]
- Other relevant versions: [e.g. `dnf 4.21`]

**Additional context**
Add any other context about the problem here.
```

### Feature request

Label: `enhancement`

```markdown
**Is your feature request related to a problem? Please describe.**
A clear and concise description of what the problem is.

**Describe the solution you'd like**
A clear and concise description of what you want to happen.

**Describe alternatives you've considered**
A clear and concise description of any alternative solutions or features you've considered.

**Additional context**
Add any other context or screenshots about the feature request here.
```

## Example: repository issue form

The repository has `.github/ISSUE_TEMPLATE/bug_report.yml` with `title: "[Bug]: "`, `labels: ["bug", "triage"]`, and required fields "What happened?" and "Version".

Title: `[Bug]: Workflow prunes new releases and publishes betas`
Labels: `bug`, `triage`

````markdown
### What happened?

The repository is stuck on 1.40.2 since 2026-09-11. Upstream has released
1.41.0 and 1.42.0, but the prune step in `.github/workflows/update.yml`
deleted both because it sorts tags as strings.

### Version

1.40.2

### Relevant log output

```shell
Deleting release 1.42.0 (older than keep window)
```

### Code of Conduct

- [x] I agree to follow this project's Code of Conduct
````

## Example: GitHub standard bug report (no repository template)

Title: `Workflow prunes new releases, publishes betas, and other reliability fixes`
Label: `bug`

````markdown
**Describe the bug**
The repository is stuck on **1.40.2 since 2026-09-11**. Upstream has
released 1.41.0 and 1.42.0, but neither was published. The prune step in
`.github/workflows/update.yml` sorts tags as strings, so the newest release
is deleted, and the version check publishes prereleases such as
`1.43.0-beta.1` (2026-10-02).

**To reproduce**
1. Trigger the `update` workflow with `gh workflow run update.yml`
2. Open the run log for the prune step
3. See the newest release deleted

**Expected behavior**
The newest stable releases are kept and prereleases are skipped.

**Screenshots / logs**
```
Deleting release 1.42.0 (older than keep window)
```

**Environment**
- Runner: `ubuntu-24.04`
- Version: 1.40.2

**Additional context**
Releases already deleted will not be restored by a fix.
````

## Example: GitHub standard feature request (no repository template)

Title: `Add Fedora Silverblue (rpm-ostree) support`
Label: `enhancement`

```markdown
**Is your feature request related to a problem? Please describe.**
`setup.sh` calls `dnf install` unconditionally. On Fedora Silverblue 41 it
exits with `bash: dnf: command not found`, because the host is immutable.

**Describe the solution you'd like**
Detect rpm-ostree hosts via `/run/ostree-booted`, use `rpm-ostree install`
there, and tell the user a reboot is needed. Document this in `README.md`.

**Describe alternatives you've considered**
Installing inside a toolbox container. This does not work for system
services, which must run on the host.

**Additional context**
`rpm-ostree install` layers the package; it is applied on next boot.
```
