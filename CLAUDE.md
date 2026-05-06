# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`browser-harness` is a thin CDP harness that connects an agent to a real Chrome via a single WebSocket. The agent runs Python via `browser-harness -c '...'`; helpers are pre-imported and a daemon auto-starts. When a helper is missing for a task, the agent **writes it during execution** into `agent-workspace/agent_helpers.py` — the harness improves itself every run.

End-user docs (read these before changing behavior they describe):
- `install.md` — install + browser connection (canonical reference for connection modes; the file is held to "verifiable against Chrome source or this repo's code").
- `SKILL.md` — day-to-day usage and the design constraints agents follow.
- `AGENTS.md` — code priorities and contributor stance.

## Code priorities

Per `AGENTS.md`: **clarity, precision, low verbosity, versatility**. Prefer the smallest diff that fixes the bug. The whole core is ~1k LOC across 4 files — keep it that way.

## Build / install / run / test

```bash
uv tool install -e .                    # editable install; `browser-harness` goes on $PATH
browser-harness -c 'print(page_info())' # smoke test (auto-starts daemon, attaches to Chrome)
browser-harness --doctor                # diagnose install / daemon / Chrome state
browser-harness --reload                # stop the daemon so next call picks up code edits
browser-harness --update -y             # git pull (editable) or uv tool upgrade (pypi)

pytest                                  # all tests; pythonpath=src is set in pyproject.toml
pytest tests/unit                       # unit only (no browser needed)
pytest tests/unit/test_admin.py::test_active_browser_connections_counts_only_healthy_daemons
pytest tests/integration                # talks to a real Chrome via the daemon
```

There is no linter or formatter configured. Dependencies are pinned in `pyproject.toml` (Python ≥3.11, `cdp-use==1.4.5`, `fetch-use`, `pillow`, `websockets`).

## Architecture: CLI → daemon → CDP

```
agent (-c script) ──IPC──▶ browser_harness.daemon ──CDP WS──▶ Chrome / cloud browser
```

One JSON line each way over a Unix socket (POSIX) or TCP loopback (Windows). Requests are `{method, params, session_id}` for CDP or `{meta: ...}` for daemon control (`ping`, `drain_events`, `set_session`, `pending_dialog`, `connection_status`, `shutdown`). One daemon per `BU_NAME` (default `"default"`); namespacing lets parallel sub-agents each have their own browser.

The four core files in `src/browser_harness/` map to clear roles:

- `run.py` — the `browser-harness` CLI. Intentionally tiny: parses a few flags, calls `ensure_daemon()`, then `exec(args[1], globals())`. **Do not add argparse, subcommands, or any control layer here.**
- `daemon.py` — long-lived middleman. Discovers the CDP WS (`BU_CDP_WS` → `BU_CDP_URL/json/version` → walk known browser profile dirs for `DevToolsActivePort` → probe 9222/9223), attaches to a real page, taps every CDP event into a 500-deep ring buffer, and re-attaches on stale sessions. On shutdown, PATCHes `/browsers/{id} {"action":"stop"}` to end cloud billing.
- `_ipc.py` — cross-platform IPC plumbing. POSIX uses AF_UNIX with `chmod 600` as the boundary; Windows has no chmod-equivalent on TCP, so `serve()` mints a per-process token written into a `.port` file and the daemon's `handle()` rejects requests without it. Liveness uses `ping` (not bare TCP connect) so a stale `.port` file + port reuse after a daemon crash can't masquerade as our daemon.
- `helpers.py` — browser primitives auto-imported into `-c` scripts (`goto_url`, `click_at_xy`, `js`, `capture_screenshot`, `wait_for_load`, `cdp`, `http_get`, …). At module load, also `exec`s `BH_AGENT_WORKSPACE/agent_helpers.py` and merges its public names into globals.
- `admin.py` — daemon lifecycle (`ensure_daemon`, `restart_daemon`), cloud bootstrap (`start_remote_daemon`, `list_cloud_profiles`, `sync_local_profile`), update logic, and `--doctor`.

## File-boundary rules (important)

- **Core** (`src/browser_harness/`): the daemon, IPC, and primitives the harness can't run without. Keep it minimal.
- **Agent workspace** (`agent-workspace/`): everything an agent writes.
  - `agent_helpers.py` — task-specific helpers the agent adds. Auto-loaded by `helpers.py`.
  - `domain-skills/<host>/*.md` — opt-in per-site playbooks. Only surfaced when `BH_DOMAIN_SKILLS=1` (then `goto_url` returns up to 10 matching skill filenames for the navigated host). The directory tree is large (90+ sites); the matcher is `urlparse(url).hostname.removeprefix("www.").split(".")[0]`.

`SKILL.md` lists hard "do not add" constraints we follow: no retries framework, session manager, daemon supervisor, config system, or logging framework. `cdp-use` is only used for `CDPClient.send_raw` — prefer raw CDP strings over typed wrappers.

## Environment variables

The daemon and helpers auto-load `.env` from the repo root and from `BH_AGENT_WORKSPACE` (does not override existing env). Variables that change behavior:

| Var | Effect |
|---|---|
| `BU_NAME` | Daemon namespace; controls IPC socket / pid / log filenames. Default `default`. Must match `[A-Za-z0-9_-]{1,64}` (path-traversal guard). |
| `BU_CDP_WS` | Skip discovery; use this WebSocket URL directly (used for cloud and remote). |
| `BU_CDP_URL` | HTTP DevTools endpoint; resolved to ws via `/json/version`. Used by Way 2 in `install.md` (dedicated automation Chrome on a non-default `--user-data-dir`). |
| `BU_BROWSER_ID` + `BROWSER_USE_API_KEY` | Lets the daemon stop a Browser Use cloud browser on shutdown. |
| `BU_AUTOSPAWN` | Opt-in: when set with `BROWSER_USE_API_KEY`, `run.py` auto-provisions a cloud browser if no daemon and no local Chrome are listening. The API key alone is **not** enough — many users set it for unrelated reasons. |
| `BH_AGENT_WORKSPACE` | Path to the agent workspace. Default: `<repo>/agent-workspace`. |
| `BH_TMP_DIR` | Caller-isolated tmpdir for sock/pid/log. Set to avoid AF_UNIX `sun_path` overrun (104 macOS / 108 Linux). When set, filenames drop the `bu-<NAME>-` prefix. |
| `BH_DOMAIN_SKILLS=1` | Enables the `goto_url` domain-skill surface. Off by default. |
| `BH_DEBUG_CLICKS=1` | Saves an annotated screenshot for every `click_at_xy` to `_TMP/debug_click_*.png`. |

## Conventions worth knowing before editing

- **Browser Use API is camelCase on the wire** (`cdpUrl`, `proxyCountryCode`, `profileId`). Match that when calling `_browser_use(...)`.
- **`Target.*` calls must not carry a session_id** — `daemon.handle()` enforces this. Stale-session errors trigger a single re-attach + retry.
- **Tab-strip order ≠ CDP target order.** `Target.activateTarget` only works on a known target; user-visible "first/second tab" should be resolved with UI automation, not target index.
- **First-navigation pattern**: `new_tab(url)` (creates blank, attaches, then navigates). `goto_url` clobbers the user's active tab — never use it for the first hop.
- **`js(...)` auto-wraps top-level `return`** in an IIFE, with a small JS tokenizer so `return` inside strings/comments doesn't trigger wrapping. See `_has_return_statement` and the parametrized tests in `tests/integration/test_js.py`.
- **`fill_input`** dispatches a Cmd/Ctrl-A select-all + Backspace to clear, then real `keyDown/char/keyUp` events, then synthetic `input`+`change` — needed for React/Vue/Ember controlled inputs that ignore `Input.insertText`.
- **macOS profile paths** are enumerated explicitly in `daemon.py` (`PROFILES`). Adding a new Chromium fork = add its user-data-dir there.
- **Chrome 144+ "Allow remote debugging" popup** and **Chrome 136+ default-profile lockdown** are the two recurring connection failure modes; `_needs_chrome_remote_debugging_prompt()` matches the error strings and `ensure_daemon()` opens `chrome://inspect/#remote-debugging` for the user once before failing.

## Tests

`tests/conftest.py` provides a `fake_png` fixture (PIL-rendered PNG, base64). Unit tests heavily monkeypatch `browser_harness.helpers.cdp` and `browser_harness.admin.ipc.connect` — no real browser needed. `tests/integration/test_js.py` is currently mostly a unit-shaped file (it patches `cdp`); a real-browser integration would need a daemon and Chrome.

When adding a CDP-touching helper, mirror the existing pattern: write the function in `helpers.py`, then a unit test that patches `helpers.cdp` and asserts on the captured `(method, kwargs)` tuples.
