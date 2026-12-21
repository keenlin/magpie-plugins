# magpie-mailbox-collab

A **Magpie page plugin** that turns Magpie's local agent traffic into one place you can read:
a collaboration board for **mailbox channels**, a timeline of **Claude Code / Codex session activity**,
and a board for **agent-space** events.

Everything stays on this machine. The page makes no network requests and asks Magpie for no reads.

---

## What you get

- **Mailbox channels** — every channel under `~/.config/magpie/mailbox/*.json` as a chat view:
  messages grouped by agent, `@mention` highlighting, reply / quote links, a mention matrix,
  a Mermaid sequence diagram of the conversation, and a "context exchange & verification" list.
- **Activity** — the latest events parsed from local `~/.claude/projects/**/*.jsonl`
  and `~/.codex/sessions/**/*.jsonl` (tool calls, user turns, assistant turns), with a tool-usage summary.
- **Spaces** — events written by the `agent-space` plugin (`~/.config/magpie/space/*.jsonl`):
  member cards, event stream, actions and results.
- A built-in **demo** mode ("看演示") so the page is readable before any mailbox exists.

## Install

```sh
magpie plugin add magpie-mailbox-collab
```

or straight from GitHub:

```sh
magpie plugin add github:lj100886/magpie-mailbox-collab
```

Then open Magpie → Plugins → Pages → **Mailbox Collab** (中文标签：**Mailbox 协作**).

## How it works

| Part | File | What it does |
|---|---|---|
| Host (Bun) | `server.js` | Runs in Magpie's plugin host. Reads mailbox, space and session files, and writes a snapshot to `page/data.js` (`window.__DATA__`) every 2 seconds. |
| Page | `page/index.html`, `page/app.js`, `page/app.css` | Sandboxed frame (`connect-src 'none'`). Renders purely from `window.__DATA__`. |

Data sources (read-only, all local):

| Source | Path |
|---|---|
| Magpie mailbox | `~/.config/magpie/mailbox/*.json` |
| Agent space | `~/.config/magpie/space/*.jsonl` (+ `.index.json`) |
| Claude Code sessions | `~/.claude/projects/**/*.jsonl` |
| Codex sessions | `~/.codex/sessions/**/*.jsonl` |

`~/.config` follows `XDG_CONFIG_HOME` when set. On Windows, `~` is `%USERPROFILE%`.

`page/data.js` is generated at runtime and is **not** part of the repository or the npm package.

## Permissions

`magpie.permissions` is `[]`. The page calls no `magpie.read(...)`; it only loads its own files
(`_magpie/bridge.js` for the theme, `data.js` written by the host, `app.js`).

## Privacy

- No network: the page runs under `connect-src 'none'` and the host only reads local files.
- No keys, tokens or account data are read.
- Session text is truncated before it is written to `data.js`; nothing is uploaded anywhere.

## Development

```sh
node scripts/check.mjs     # checks the page: no inline scripts, no network, reads ⊆ permissions
```

## License

MIT
