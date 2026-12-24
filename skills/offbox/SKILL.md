---
name: offbox
description: Runs a repository's installs, tests, builds and dev servers on its Offbox cloud machines, one per git worktree, with their ports on localhost. Use before installing dependencies, running tests, building or starting a dev server; to screenshot or check the running app; when several worktrees should run at once; or when the user mentions Offbox or asks to put a repository on it.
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
    offbox wait --timeout 9m     until it serves; its ports are then on http://localhost:<port>
    offbox logs -n 200           its output (`--service <name>` for one service)
    offbox browser <<'JS'        a Playwright snippet in a headless browser on the machine;
                                 `await pageInfo()` prints the page. See `offbox browser --help`.

- `exec --dev` runs next to the dev server (its database, its files);
  `exec --deps` gives a test the dev server's ports on the workbench.
- `offbox dev web` is enough when the organisation shares the api: web's
  machine reaches the shared one (`offbox service ls`). It serves everyone:
  never publish or remove one (`offbox service publish`, `rm`) unless asked.
- `offbox fork -n 2` copies the worktree's machine, uncommitted changes and
  database included, and prints the new names: to try several fixes from one
  state, or something risky. Use one with `offbox exec -w <name> -- <command>`
  and `offbox dev -w <name>`, and `offbox rm <name>` those you made when done.
- `offbox dev --at main` runs the dev server as of a commit beside the
  worktree's (before and after a change), at http://<name>.localhost:<port>;
  it prints the machine's name: `offbox rm <name>` when done.
- Outside the worktree, name it: `offbox -C <worktree> exec -- <command>`,
  `offbox browser -w <name>`.
- Never install, build, test or serve on this computer. Never put offbox or a
  server in the background with `&`, nohup or tmux: `exec` and `wait` block
  until done.
- `git fetch` before a review: the machine has origin's base branch as this
  computer last fetched it (`offbox exec -- git diff origin/<base>...`).
- `git push` and `gh` work on the machine once the organisation linked the
  Offbox GitHub App to the repository.

## First time

1. No `offbox` command: `curl -fsSL https://app.offbox.sh/install.sh | sh`
   (Windows: `irm https://app.offbox.sh/install.ps1 | iex`).
2. `offbox usage` says not logged in: start the login in the background,
   `offbox login > /tmp/offbox-login.log 2>&1`, which waits up to 5 minutes
   for the user. Send them the link and code from that file in one message;
   it is done when the file says `Logged in`. Never approve it yourself or
   ask for a token.
3. No `offbox.yaml`: the repository is not on Offbox yet. You may offer
   once to put it there; do it only if the user agrees or asked, by
   following https://offbox.sh/docs/setup.md, then give them the localhost
   URL. Otherwise work as usual.
4. It runs, but has no `.claude/skills/offbox-repo/SKILL.md`: you may offer
   once to write it, by following https://offbox.sh/docs/repo-skill.md.

## Ask the user first

- **BYOC** (machines in the user's own AWS account): run `offbox byoc init`
  and `terraform plan` in the directory it writes, show the plan, and run
  `terraform apply` only once they agree.
- **A teammate's workspace**: when offbox refuses one and names its owner,
  ask, and pass `--yes` only once they agree.
- **Plan limits** (free: 3 running, 5 kept): run `offbox ls` and suggest
  `offbox prune` or `offbox rm <name>`; never remove machines yourself.
- **A bigger machine**: when work runs out of memory or is slow for want of
  CPU, suggest `offbox resize <small|standard|large|xlarge>`, and run it once
  they agree: a bigger size costs more an hour. The machine restarts once and
  keeps its files. `--dev` or `--workbench` resizes one of the worktree's two;
  new machines take `size:` in `offbox.yaml`.
- **Secrets**: never run `offbox allow`; it sends the user's secrets, so ask
  the user to.

## Staying current

When offbox says a newer offbox is out, run `offbox update`: it installs the
release Offbox signed, the daemon follows it, and offbox rewrites this skill
to match. If it asks for sudo, you cannot type the password: ask the user to
run `sudo offbox update` (in Claude Code, `! sudo offbox update`).

offbox writes this file and replaces it when it updates.
