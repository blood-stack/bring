# bring

**You are the scheduler; that is the bug. bring summons Claude, Codex, OpenCode and agy into
sandboxed worktrees, keeps one CTO chat per topic, and folds every action into one append-only
log so the terminal, the CLI and your phone cannot disagree.**

[Build](#build-and-install) · [Commands](#commands-nothing-hidden) · [Verify](#proof-it-holds) · [Plan](plans/bring.md) · [License](#license)

![The bring phone page: a CTO chat with a project badge, streamed replies, a tool call, the model menu and the composer](assets/bring-phone-chat.png)
*A real state of the phone page against fixture data at 412 × 915, not a mockup: same chats, same
ring, same approvals — one HTML page, no app store.*

## Why it exists

A quota of lanes, four agent CLIs, a dozen worktrees, as many chats and projects as you care to
bring — and one human deciding what runs next, which session said what, and whether to merge on
vibes. bring takes that job: every 30 seconds it re-reads each lane's remaining quota
(`quotarev --json`), launches where work is waiting, and waits for your keypress before a merge lands. Three rules carry the design:

- **One ring, many clients.** The truth is one file, `~/.local/state/bring/events.jsonl`. State folds
  from it on every start, every change is `append` then `apply`, and a failed write changes nothing —
  so a `kill -9` costs a restart, not a story.
- **Sandboxed by default, not by policy.** Each turn gets its own worktree in `bwrap`: logins, the
  owner token and `/run` are masked, jobs die with the turn, and `opencode` is pinned to
  `--standalone` so its tools cannot escape into a shared server.
- **Your keypress before merge.** A task passes its own `check` first, becomes **Ready**, then waits
  for `bring approve TASK` — unless you set a project to `--merge auto`.

![Architecture: four agent CLIs feed a sandboxed runner that appends to one event log, which the terminal and phone clients read](assets/bring-ring.svg)
*Four feeders, one sandboxed runner, one log: `core/launch.blood` runs the turn, `app/bring/work.blood`
decides it, and clients read the ring through `app/bring/api.blood`.*

## First minute

| Try it | What happens |
|---|---|
| `bring help` | Prints the exact command surface below; no daemon needed. |
| `scripts/install --dry-run` | Prints every install step — binary, unit, enable — and changes nothing. |
| `bring serve` | The daemon, and the terminal UI when you run `bring`; `BRING_PORT` picks the port (default 7410). |
| `bring status` | Counts, lanes and what is waiting; `--json` for the raw snapshot. |
| `bring chat new --project atlas "watch the failing check and fix it"` | One short CTO chat per topic, appended to the ring. |
| `bring task add atlas --title "fix flaky login check" --brief "..." --check "pytest -q tests/test_login.py"` | Queues work; a lane launches it as soon as it has power. |
| `bring brain CHAT LANE` | Moves a chat to another lane: `od codex zai free claude agy go`. |
| `bring pause` / `bring resume` | Holds or releases the queue. |
| `bring approve t-12` | Owner-only: merges the task's worktree once. |
| `scripts/prove --idle-seconds 5` | Runs a real daemon in a throwaway `HOME` with fake agents; prints its proof rows. |

Every owner action (`approve`, `archive`, `brain`, `pause`, `project add/remove`) is refused for an
agent token — the point of the two-token design. On an autopilot project with fewer than three tasks
awaiting approval, idle lanes ask a CTO chat for more work, at most once every 30 minutes.

## Tech Stack And Why Chosen

| Layer | Where it lives | Why it was chosen |
|---|---|---|
| **Blood 0.0.25** — language and compiler | `workspace.blood`, `core/`, `app/`, `pkg/` (vendored by `scripts/vendor`) | One toolchain for daemon, CLI, terminal UI and GUI parts; effect rows mean a pure decision cannot quietly gain I/O, and every layer is small enough to read in an afternoon. |
| **Event log as the only truth** | `core/log.blood`, `core/state.blood` | State folds from `events.jsonl` on every start, so a crash loses nothing and the TUI, API, GUI and phone read identical numbers. `append` then `apply` makes a failed write a no-op instead of a half-truth. |
| **`bwrap` sandbox per turn** | `core/launch.blood` | Agents get a worktree, not the machine: logins and the owner token hidden, `/run` masked, jobs dying with the turn, each lane's CLI flags pinned so tools cannot escape into a shared server. |
| **One runner, four parsers** | `app/bring/runner.blood`, `core/parse_*.blood` | Claude, Codex and OpenCode print one JSON object per line when headless and agy prints plain text, so streaming, stop and "20 stderr lines on failure" live in one runner behind four small parsers instead of four copies. |
| **Lane quotas via `quotarev`** | `core/quota`, `app/bring/work.blood` | Quota is spent per real remaining amount on each lane: a lane with power launches, a drained one rests, and tokens go to work instead of to a supervisor watching it. |
| **Local HTTP API, no framework** | `app/bring/api.blood` | Token roles (owner vs agent) compared in constant time, 1 MiB body cap, and a `/v1` contract small enough to audit — the phone page, the CLI and the GUI all speak it. |
| **Terminal UI, GUI parts, phone page** | `app/bring/ui*.blood`, `app/gui/parts.blood`, `web/` | Keyboard-first at 160/90/50 columns, shared drawing parts for the window, and a framework-free phone page (one JS module, no build step, no outside request, `default-src 'self'`). |
| **Harness scripts and the unit** | `scripts/`, `scripts/bring.service` | `check`, `vendor`, `install`, `phone`, `prove` are plain bash with temporary homes and fake binaries: no service installed in tests, no real credentials, no network. `Restart=on-failure` with `KillMode=mixed` keeps one daemon alive across crashes without `sudo`. |

## Build and install

Prerequisites, verified against this repository's own scripts:

- Blood **0.0.25** toolchain (`blood` on `PATH`) — see `workspace.blood`.
- **Clang 19 or later** (`scripts/cc` looks for `clang-19`, `clang-20`, `clang-21`, then `clang`; override with `BRING_CLANG=/path/to/clang`; it suggests `sudo apt install clang-19 lld-19`).
- **`bwrap`**, `git`, `gh`, `quotarev` for the lanes you use; `curl` and `jq` to exercise the HTTP API.
- Blood's workspace packages come from a tag, not the build: `workspace.blood` asks for toolchain
  0.0.25 while `scripts/vendor` copies `pkg/` from tag `v0.0.22`:

```bash
git clone https://github.com/anomalyco/blood.git .ref/blood   # scripts/vendor wants tag v0.0.22
git -C .ref/blood checkout v0.0.22
scripts/vendor                                                # copies pkg/ from that tag
export PATH="$HOME/.blood/bin:$PATH" BLOOD_CC="$PWD/scripts/cc"
blood build app/bring --release -o bring                      # the binary this repo's scripts expect
```

Install as a user service (never `sudo`), then start it:

```bash
scripts/install            # build, place ~/.local/bin/bring, write the unit, enable it
scripts/install --start    # install, then restart the service
scripts/install --dry-run  # print every step and change nothing
scripts/install --off      # stop, disable, remove the unit; keeps state, config and the binary
```

`scripts/install` accepts only `--start`, `--off` and `--dry-run`; `--start` with `--off` is an error.

## Day to day

`BRING_PORT` resolves once and drives both the server and every client base, so an isolated daemon
(`BRING_PORT=7419 bring serve`) is reachable by `BRING_PORT=7419 bring status`; anything outside
`1..65535` is refused before a socket is bound.

Put the ring on your phone over your tailnet (only port 8443 is touched):

```bash
scripts/phone              # prints the link and a QR code for https://<host>:8443
scripts/phone --plain      # ASCII only: no emoji, ASCII QR
scripts/phone --dry-run    # show what would run, change nothing
scripts/phone --off        # remove only port 8443; the 443 serve stays alone
```

![The phone home screen: Inbox 2 and Archived 1 with the recents list and a running task](assets/bring-phone-home.png)
*Inbox 2, Archived 1, two recents, and one running task with its lane (`lumen · Running`). At 1200 px
the chat list becomes a fixed sidebar and the page still fits one screen.*

## Commands, nothing hidden

`bring` prints this list itself (`bring help`); these are exactly the flags it accepts.

| Command | Flags that exist | Who may run it |
|---|---|---|
| `bring` | none — opens the terminal UI when both ends are a terminal; prints `status` when piped | owner |
| `bring serve` | `BRING_PORT` (default `7410`) | owner |
| `bring status` | `--json` | any token |
| `bring chat new` | `--project P`, then optional `TEXT` | any token |
| `bring chat list` | `--json` | any token |
| `bring chat title` | `CHAT TITLE` (no flags) | any token |
| `bring chat archive` | `--restore` | owner |
| `bring say` | `--wait` | any token |
| `bring note` | `TEXT` (no flags) | any token |
| `bring task add` | `--title`, `--brief`, `--check`, `--chat` | any token |
| `bring task list` / `task show` / `task stop` | `--json` on `list` only | any token |
| `bring approve TASK` | none | owner |
| `bring brain CHAT LANE` | lane is one of `od codex zai free claude agy go` | owner |
| `bring pause` / `bring resume` | none | owner |
| `bring project add` | `NAME PATH`, `--mode local\|pr`, `--merge ask\|auto`, `--autopilot true\|false` | owner |
| `bring project list` / `project remove` | `--json` on `list` only | owner |

Exit codes are part of the contract: `0` done, `1` failed, `2` bad usage, `3` daemon not running.

Harness scripts and their flags: `scripts/check FILE.blood MIN` (type-check, lint, then that file's
tests), `scripts/install --start --off --dry-run`, `scripts/phone --off --dry-run --plain`,
`scripts/prove --port N --idle-seconds N --status-ms N --keep`; `scripts/vendor` takes no flags.

## Proof it holds

```bash
export PATH="$HOME/.blood/bin:$PATH" BLOOD_CC="$PWD/scripts/cc"
blood check core app/bring app/gui           # 0: types and effects
blood test core app/bring app/gui            # 399 tests, 0 failed (measured on this commit)
node --test web/page_test.mjs                # 27 tests for the phone page's decisions
scripts/check app/bring/daemon.blood 18      # one file: check + lint + its tests, PASS at 30
```

Agent behaviour is tested against recorded fixtures in `tests/fixtures/` (`claude.jsonl`,
`codex.jsonl`, `opencode.jsonl`, `agy.jsonl`, `quotarev.json`), so a runner change is proved without
a model, a network or a token. `scripts/check FILE.blood MIN` is the per-card gate: `blood check`,
`blood lint`, then that file's tests — non-zero unless every run passes and at least `MIN` ran. Suites
write only to `TempDir`s and fake homes.

[`scripts/prove`](scripts/prove) is the live proof: seven rows against a real daemon in a throwaway
`HOME` with fake agents — status median ≤ 20 ms, idle CPU < 1% and RSS < 50 MB, `kill -9` restart,
token modes `0600`, `401`/`403`, loopback-only, and a second daemon refused.

## What is not done yet

Early is a feature only if it is said out loud:

- Blood 0.0.25 is pre-alpha, so the toolchain is pinned separately from the package sources.
- Implemented and covered above: terminal app, HTTP API, daemon loop, shared GUI parts, the phone
  page, and the daemon serving `web/` at `/`. Still open in [`plans/bring.md`](plans/bring.md):
  the desktop window (`app/gui/main.blood`, not written yet), the physical Pixel 9 check over
  mobile data, and wave 5 (retiring Firstmate).
- Screenshots are real states of the phone page against fixture data, never a mockup. No terminal
  shot yet: it needs a built binary plus a fake-agent daemon at once.
- GitHub's language bar still calls this *JavaScript*: Linguist has never heard of Blood. The
  orchestrator is `core/`, `app/bring/` and `app/gui/`; the JS is the phone page's one module.
- Only `127.0.0.1` is ever listened on. No account, no telemetry, no cloud: remote access is the
  tailnet link above, not a public port.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Kevin Mok.
