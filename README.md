# matter172-skills

A Claude Code plugin with a collection of skills. Each group of skills is
listed below.

## Skills

### Git workflow

Four skills for an issue-first git workflow:

| Skill             | Use it to                                                         |
|-------------------|-------------------------------------------------------------------|
| `gh-issue`        | Open a GitHub issue from the repo's template, or GitHub's default. |
| `gh-branch`       | Create a `<type>/<issue>-<slug>` branch linked to the issue.      |
| `gh-commit`       | Write and push atomic `type(scope): summary` commits.             |
| `gh-pull-request` | Open a PR from the issue branch against `main`.                   |

The skills ask before anything that publishes (creating an issue or a
branch, opening or merging a PR). They keep the user as the only author, so they
add no AI trailers or footers.

## Requirements

- `git`
- [`gh`](https://cli.github.com/), authenticated with `gh auth login`

## Install

### As a plugin

From inside Claude Code:

```
/plugin marketplace add matter172/matter172-skills
/plugin install matter172-skills@matter172-skills
```

For a local clone, use its path, e.g. `/plugin marketplace add ~/Projects/matter172-skills`.

### As personal skills

Copy the skills into your user skills directory:

```sh
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

## Usage

### Git workflow

A typical change goes through all four skills in order:

1. `gh-issue`: draft the issue, approve it, and it is created with `gh issue create`.
2. `gh-branch`: approve the name, e.g. `feat/3-silverblue-support`, and it is created on GitHub, linked to the issue, and checked out.
3. `gh-commit`: one commit per logical change. `Refs #3` on each, `Closes #3` on the last. Each commit is pushed to the branch.
4. `gh-pull-request`: review the draft, approve it, and the PR is opened.

Merge with `gh pr merge --merge` so the atomic commits are kept.

## Layout

```
.claude-plugin/
  plugin.json
  marketplace.json
skills/
  gh-issue/SKILL.md
  gh-branch/SKILL.md
  gh-commit/SKILL.md
  gh-pull-request/SKILL.md
```
