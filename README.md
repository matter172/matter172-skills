# git-workflow

A Claude Code plugin with four skills for an issue-first git workflow:

| Skill             | Use it to                                                         |
|-------------------|-------------------------------------------------------------------|
| `gh-issue`        | Open a GitHub issue from the repo's template, or GitHub's default. |
| `gh-branch`       | Create a local `<type>/<issue>-<slug>` branch from `main`.        |
| `gh-commit`       | Write atomic `type(scope): summary` commits with an issue footer. |
| `gh-pull-request` | Push the branch and open a PR against `main`.                     |

The skills ask before anything that publishes (creating an issue, pushing,
opening or merging a PR). They keep the user as the only author, so they
add no AI trailers or footers.

## Requirements

- `git`
- [`gh`](https://cli.github.com/), authenticated with `gh auth login`

## Install

### As a plugin

From inside Claude Code:

```
/plugin marketplace add <path-or-git-url-of-this-repo>
/plugin install git-workflow@git-workflow
```

For a local clone, use its path, e.g. `/plugin marketplace add ~/Projects/claude-skills`.

### As personal skills

Copy the skills into your user skills directory:

```sh
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

## Usage

A typical change goes through all four skills in order:

1. `gh-issue`: draft the issue, approve it, and it is created with `gh issue create`.
2. `gh-branch`: e.g. `feat/3-silverblue-support`.
3. `gh-commit`: one commit per logical change. `Refs #3` on each, `Closes #3` on the last.
4. `gh-pull-request`: review the draft, approve it, and the branch is pushed and the PR opened.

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
