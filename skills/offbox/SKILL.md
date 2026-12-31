---
name: offbox
description: Runs a repository's installs, tests, builds and dev servers on its Offbox cloud machines, one per git worktree, with their ports on localhost. Use before installing dependencies, running tests, building or starting a dev server; to screenshot or check the running app; when several worktrees should run at once; to try several fixes on copies of a machine, compare with an earlier version, or save a machine's state for other worktrees; or when the user mentions Offbox or asks to put a repository on it.
---

Commands for this repository run on its Offbox machines, not on this
computer. `offbox --help` has the full rules for coding agents: read it once.
For how a feature works (services, `offbox.yaml`, sharing), find its page in
https://offbox.sh/llms.txt and read only that one.
The repository's own `.claude/skills/offbox-repo/SKILL.md`, when there is one,
says how it runs, signs in and is tested: read it first.
Every error names the command that fixes it; trust it over what you remember.

## Run

    offbox exec -- <command>     installs, tests, builds: on the worktree's workbench
    offbox dev --detach          start the dev server (`offbox dev web --detach`: one service)
    offbox wait --timeout 9m     until it serves (then on http://localhost:<port>) or has crashed
    offbox logs -n 200           its output (`--service <name>` for one service)
    offbox browser <<'JS'        a Playwright snippet in a headless browser on the machine;
                                 `await pageInfo()` prints the page. See `offbox browser --help`.

- `exec --dev` runs next to the dev server (its database, its files);
  `exec --deps` gives a test the dev server's ports on the workbench.
- Longer than you can block, or several at once: `offbox exec --detach --
  <command>` prints a job's name and returns; `offbox wait <job> --timeout 9m`
  prints new output and exits with its status, 75 while it runs, or 76 at the
  first line that matches `--until '<regexp>'`. `offbox cancel <job>` ends it.
- `offbox dev web` is enough when the organisation shares the api: web's
  machine reaches the shared one (`offbox service ls`). It serves everyone:
  never publish or remove one (`offbox service publish`, `rm`) unless asked.
- Outside the worktree, name it: `offbox -C <worktree> exec -- <command>`,
  `offbox -C <worktree> browser`.
- Never install, build, test or serve on this computer. Never put offbox or a
  server in the background with `&`, nohup or tmux: `exec` and `wait` block
  until done.
- `git fetch` before a review: the machine has origin's base branch as this
  computer last fetched it (`offbox exec -- git diff origin/<base>...`).
- `git push` and `gh` work on the machine once the organisation linked the
  Offbox GitHub App to the repository.

## Copy a machine

- **Several fixes from one state, or a risky migration**: `offbox fork -n 2`
  copies the worktree's machine, uncommitted changes and database included,
  and prints the new names. Use one with `offbox exec -w <name> -- <command>`
  and `offbox dev -w <name>`. Nothing is synced to or from it: read the fix
  that worked with `offbox exec -w <name> -- git diff`.
- **Before and after a change**: `offbox dev --at main` serves a commit at
  http://<name>.localhost:<port>, beside the worktree's own server.
- **A state other worktrees will want** (a seeded database; not what setup
  installs, which is reused anyway): `offbox snapshot <name>` saves the disk,
  and `offbox dev --snapshot <name> --detach` starts another worktree's new
  machine from it. Suggest it and wait for a yes: the whole organisation can
  start from it, ignored files such as `.env` included.
- `offbox rm <name>` the forks and `--at` machines you made: they are billed.

## First time

1. No `offbox` command: `curl -fsSL https://app.offbox.sh/install.sh | sh`
   (Windows: `irm https://app.offbox.sh/install.ps1 | iex`).
2. `offbox usage` says not logged in: start the login in the background,
   `offbox login > /tmp/offbox-login.log 2>&1`, which waits up to 5 minutes
   for the user. Send them the link and code from that file in one message;
   it is done when the file says `Logged in`. Never approve it yourself or
   ask for a token.
3. No `offbox.yaml`: `offbox exec` works all the same, on a machine with
   Node.js, Bun, Python (uv), Go and Docker and nothing installed. Before the
   first install, test or build, ask the user once whether to run this
   repository on Offbox, unless they already said so: it sends the code to a
   cloud machine. If yes, install with `offbox exec -- <install command>`
   first, then run the rest the same way. If no, work as usual and do not
   ask again.
4. The dev server, an env file git ignores, a database, or a setup every
   worktree should start with needs the file: offer to write it, by following
   https://offbox.sh/docs/setup.md, then give them the localhost URL.
5. It has the file, but no `.claude/skills/offbox-repo/SKILL.md`: you may offer
   once to write it, by following https://offbox.sh/docs/repo-skill.md.

## Ask the user first

- **BYOC** (machines in the user's own AWS account): run `offbox byoc init`
  and `terraform plan` in the directory it writes, show the plan, and run
  `terraform apply` only once they agree.
- **A teammate's workspace, or another worktree's machine**: when offbox
  refuses one, ask, and pass `--yes` only once they agree.
- **Plan limits** (free: 3 running, 5 kept): run `offbox ls` and suggest
  `offbox prune` or `offbox rm <name>`; never remove machines yourself.
- **A bigger machine**: when work runs out of memory or lacks CPU, suggest
  `offbox resize <small|standard|large|xlarge>` (`--dev`, `--workbench`: one
  of the two), or `--disk <GB>` when the disk is full: a bigger size costs
  more an hour, a disk never shrinks. The machine keeps running. When only a
  restart can do it, the command says so: ask before you add `--restart`.
- **Secrets**: never run `offbox allow`; it sends the user's secrets, so ask
  the user to.

## Staying current

When offbox says a newer offbox is out, run `offbox update`: it installs the
release Offbox signed, the daemon follows it, and offbox rewrites this skill
to match. If it asks for sudo, you cannot type the password: ask the user to
run `sudo offbox update` (in Claude Code, `! sudo offbox update`).

offbox writes this file and replaces it when it updates.
