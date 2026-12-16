# Offbox skills

The agent skill for [Offbox](https://offbox.sh). It tells a coding agent to run a repository's tests, builds and dev server on its Offbox cloud machine, one per git worktree, while the agent and your editor stay local.

## Install

With the skills CLI, for any agent it supports:

```sh
npx skills add offbox-sh/skills
```

As a Claude Code plugin:

```
/plugin marketplace add offbox-sh/skills
/plugin install offbox@offbox
```

With `offbox` itself:

```sh
offbox skill install
```

All three install the same file. The skill is short on purpose: it sends the agent to `offbox --help`, where the rules live and stay current with the version you have installed.

## You also need offbox

The skill drives the `offbox` command, so install it and sign in first:

```sh
curl -fsSL https://app.offbox.sh/install.sh | sh
offbox login
```

Then follow [Put a repo on Offbox](https://offbox.sh/docs/setup), or the [Quickstart](https://offbox.sh/docs/quickstart).

## Where this file comes from

`skills/offbox/SKILL.md` is written by `offbox skill install` from the latest release. A workflow here runs it daily and commits the result, so do not edit the file in this repository: changes would be overwritten.
