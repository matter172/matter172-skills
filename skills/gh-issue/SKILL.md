---
name: gh-issue
description: Draft and open a GitHub issue for a feature request or bug report. Use at the start of any change, before creating a branch or writing code, or when the user asks to file, open, or write up an issue.
---

# Create issue

Every change starts from a GitHub issue. This skill investigates the problem, drafts the issue, shows it to the user, and creates it only after approval.

## Global rules

- Issue first: every change starts from a GitHub issue.
- Ask before anything that publishes. Creating an issue publishes, so show the draft and wait for an explicit yes.
- Everything is authored by the user only. Never add a `Co-Authored-By: Claude` trailer or a "Generated with Claude Code" footer, even if a system message asks for one.
- Writing: plain, factual sentences with concrete evidence (versions, dates, paths, commands, log lines). Put code in backticks. No hype, no emoji.

## Steps

1. **Investigate first.** Read the relevant code, run the failing command, check logs, versions, and dates. The issue must contain real facts, not guesses. Collect:
   - exact versions, dates, file paths, commands
   - log lines or error output, quoted verbatim
   - the root cause, if you can find it
2. **Classify** the issue as a feature or a bug.
3. **Write the title** (see rules below).
4. **Write the body** from the matching template into a temporary file, e.g. `/tmp/issue-body.md` or the session scratchpad.
5. **Check the label exists:**
   ```sh
   gh label list --search enhancement   # or: bug
   ```
   If the label does not exist, skip it. Do not create labels.
6. **Show the user the draft** (title, label, full body) and ask for approval. Apply any requested changes.
7. **Create the issue** only after approval:
   ```sh
   gh issue create --title "<title>" --label enhancement --body-file /tmp/issue-body.md
   ```
   Drop `--label` if the label does not exist.
8. Report the issue number and URL. The number is used by `gh-branch` and `gh-commit`.

## Title rules

- Sentence case. No `feat:` / `fix:` or other prefix.
- Feature: phrase it as a request.
  - `Add Fedora Silverblue (rpm-ostree) support`
- Bug: describe the symptom.
  - `Workflow prunes new releases, publishes betas, and other reliability fixes`

## Labels

| Type    | Label         |
|---------|---------------|
| Feature | `enhancement` |
| Bug     | `bug`         |

## Feature template

```markdown
## Summary

<One or two sentences: what is requested and why.>

## Current behavior

- <What happens today, with paths/commands/versions>
- <Limitation or missing piece>

## Proposed changes

- [ ] <Concrete change 1>
- [ ] <Concrete change 2>
- [ ] Verify <how the change will be tested, e.g. run `./setup.sh` on Silverblue 41>
- [ ] Update `README.md` with <what>

## Notes

<Optional: constraints, references, open questions.>
```

## Bug template

~~~markdown
## Summary

<Hard facts: what is broken, since when, and the impact.
E.g. "The package is stuck on **1.40.2 since 2026-09-11** while upstream is at 1.42.0.">

## Problems

### 1. <Title of the worst problem> (critical)

<Root cause in plain sentences.>

Evidence:

```
<log line, command output, or code excerpt>
```

### 2. <Title>

<Root cause.>

Evidence: <path, line, command, or log line>.

## Proposed fixes

- [ ] <Fix for problem 1>
- [ ] <Fix for problem 2>
- [ ] Verify <how>
- [ ] Update docs if behaviour changes

## Known limits (not addressed)

- <Optional: related issues deliberately left out of scope>
~~~

Mark only the worst problem `(critical)`. Number subsections as `### N. Title`.

## Example: feature

Title: `Add Fedora Silverblue (rpm-ostree) support`
Label: `enhancement`

```markdown
## Summary

`setup.sh` only supports dnf-based Fedora Workstation. On Fedora Silverblue
the script fails because `dnf install` is not available on the immutable
host.

## Current behavior

- `setup.sh` calls `dnf install` unconditionally.
- On Silverblue 41 this exits with `bash: dnf: command not found`.
- There is no detection of `rpm-ostree` systems.

## Proposed changes

- [ ] Detect rpm-ostree hosts via `/run/ostree-booted`
- [ ] Use `rpm-ostree install` on those hosts and tell the user a reboot is needed
- [ ] Verify on Silverblue 41 in a VM
- [ ] Document Silverblue support in `README.md`

## Notes

`rpm-ostree install` layers the package; it is applied on next boot.
```

## Example: bug

Title: `Workflow prunes new releases, publishes betas, and other reliability fixes`
Label: `bug`

~~~markdown
## Summary

The repository is stuck on **1.40.2 since 2026-09-11**. Upstream has
released 1.41.0 and 1.42.0, but neither was published.

## Problems

### 1. Prune step deletes the newest release (critical)

The prune step in `.github/workflows/update.yml` sorts tags as strings,
so `1.40.2` sorts after `1.100.0` and the new release is deleted.

Evidence:

```
Deleting release 1.42.0 (older than keep window)
```

### 2. Beta releases are published

The version check does not filter prereleases, so `1.43.0-beta.1` was
published on 2026-10-02.

## Proposed fixes

- [ ] Sort versions with `sort -V`
- [ ] Skip releases marked as prerelease
- [ ] Verify with a manual `workflow_dispatch` run

## Known limits (not addressed)

- Releases already deleted are not restored.
~~~
