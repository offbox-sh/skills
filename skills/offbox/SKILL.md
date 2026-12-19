---
name: offbox
description: Run commands, tests and dev servers for this repository on its Offbox cloud machine. Use for anything that builds, tests or serves the app.
---

This repository runs on an Offbox machine, one per git worktree. Run
`offbox --help` once and follow its rules for coding agents. In short:

- `offbox exec -- <command>` runs a command there (tests, builds, installs).
- `offbox dev --detach` starts the dev server; `offbox wait --timeout 9m` waits for it.
  Its ports are then on http://localhost:<port> for the user.
- `offbox logs -n 200` shows its output. Never nohup or tmux a server.
- `offbox browser` runs a Playwright snippet from stdin in a headless browser on
  the machine (page, context, browser; `await pageInfo()` prints what is on the
  page): use it for screenshots and to check pages. See `offbox browser --help`.
- From a folder outside the worktree, name the worktree
  (`offbox -C <worktree> exec -- <command>`) or, for the browser, the machine
  (`offbox browser -w <name>`).
- Never install dependencies, build, test or serve on this computer.
- `git fetch` before a review: the machine has origin's base branch as this
  computer last fetched it (`offbox exec -- git diff origin/<base>...`).
- One worktree is one machine; plans cap them (free: 3 running, 5 kept).
  At a limit, run `offbox ls` and suggest `offbox prune` or `offbox rm <name>`
  to the user; do not remove machines yourself.
- `git push` and `gh` work on the machine once the organisation linked the
  Offbox GitHub App to the repository.
- Asked to run machines in the user's own AWS account (BYOC): run
  `offbox byoc init` and `terraform plan` in the directory it writes, show the
  user the plan, and run `terraform apply` only once they agree; never create
  IAM roles or EC2 hosts in their account without that.
- A teammate's workspace is theirs: when offbox refuses one and names its
  owner, ask the user, and pass `--yes` only once they agree.
- When offbox says a newer offbox is out, run `offbox update`: it installs
  the release Offbox signed, and the daemon moves to it by itself.
- Every error names the command that fixes it, except `offbox allow`: never run
  it yourself; it sends the user's secrets, so ask the user to.
