<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/hero-light.svg" />
    <img src=".github/assets/hero-light.svg" alt="magpie-workbuddy-turing logo and tagline" width="600" />
  </picture>

  <p><strong>Native macOS Turing Shield (<code>X-Device-Token</code>) support for WorkBuddy CN in Magpie — zero proprietary binaries bundled, strict <code>workbuddy-ai</code> isolation.</strong></p>

  <p>
    <a href="https://github.com/wscffaa/magpie-workbuddy-turing/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/wscffaa/magpie-workbuddy-turing/ci.yml?style=flat-square&label=CI" alt="CI status" /></a>
    <a href="https://github.com/wscffaa/magpie-workbuddy-turing/releases"><img src="https://img.shields.io/github/v/release/wscffaa/magpie-workbuddy-turing?style=flat-square&color=2563eb" alt="Latest release" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/wscffaa/magpie-workbuddy-turing?style=flat-square&color=0f766e" alt="License" /></a>
    <img src="https://img.shields.io/badge/macOS-arm64%20%7C%20x86__64-111827?style=flat-square" alt="macOS supported" />
    <a href="https://linux.do"><img src="https://img.shields.io/badge/Community-LINUX%20DO-0f172a?style=flat-square" alt="LINUX DO Community" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Magpie-plugin-6d28d9?style=flat-square" alt="Magpie plugin" />
    <img src="https://img.shields.io/badge/OpenCode-compatible-0284c7?style=flat-square" alt="OpenCode compatible" />
    <img src="https://img.shields.io/badge/WorkBuddy%20CN-X--Device--Token-059669?style=flat-square" alt="WorkBuddy CN" />
    <img src="https://img.shields.io/badge/WorkBuddy%20AI-exempt%20%26%20safe-475569?style=flat-square" alt="WorkBuddy AI exempt" />
    <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?style=flat-square" alt="Node.js 20+" />
  </p>

  <p>
    <a href="#quick-start">Quick Start</a> ·
    <a href="#root-cause-diagnosis">Root Causes</a> ·
    <a href="#how-it-works">How It Works</a> ·
    <a href="#faq">FAQ</a> ·
    <a href="SAFETY.md">Safety</a> ·
    <a href="SECURITY.md">Security</a> ·
    <a href="THIRD_PARTY_NOTICES.md">Notices</a> ·
    <a href="CONTRIBUTING.md">Contributing</a>
    <br />
    <strong>English</strong> | <a href="README.zh.md">中文</a>
  </p>
</div>

---

> [!IMPORTANT]
> **Upstream attribution:** Built as a minimal fork of [`@magpie-community/opencode-workbuddy-auth@0.2.92`](https://github.com/magpie-community/plugins) (MIT) with **only 4 outbound hook sites** in `index.mjs`. No Tencent binaries, credentials, or precompiled `.node` artifacts are distributed here — `scripts/setup-shim.sh` symlinks your own locally installed `/Applications/WorkBuddy.app`.

<table>
  <tr>
    <td width="58%">
      <img src=".github/assets/showcase-magpie-ui.png" alt="Magpie plugin mount status and macOS live Turing Shield self-test" width="100%" />
    </td>
    <td width="42%">
      <h3>One-command macOS local bridge</h3>
      <p>Compiles a small CoreFoundation <code>CFRunLoopRunInMode</code> N-API pump locally on your Mac and links your own <code>WorkBuddy.app</code> SDK without redistributing proprietary binaries.</p>
      <p><strong>19-hour DSH high-load run on macOS arm64 (4 CN accounts):</strong> <strong>1.02B tokens</strong> (98.5% KV Cache hit), <strong>3,314 / 3,334 <code>HTTP 200</code></strong> (99.4%, <strong>0</strong> <code>401</code>/<code>12153</code> sign-in drops), seamless rollover from 500 base credits into Extra credits, and overnight auto check-in (+100 credits/account) verified.</p>
    </td>
  </tr>
</table>

## Root-Cause Diagnosis

Recent domestic WorkBuddy (`workbuddy`) sign-in drops (`401` / `12153: refresh token revoked` — check-in succeeds or idle accounts get signed out together during chat) trace back to **three distinct mechanisms**:

1. **Missing native `X-Device-Token` & macOS `CFRunLoop` deadlock:** Domestic WorkBuddy `5.13.x` attaches a `v3:...` device token minted by its bundled `turing_sdk.node` on `chat`, `billing`, `/v3/config`, and `speech` calls. Calling `turing_sdk.node` directly from plain Node.js or Bun hangs for 15 seconds on macOS because Tencent's Turing Shield posts `NSURLSession`/GCD callbacks onto the main `CFRunLoop`, which `libuv` never pumps outside Electron.
2. **Single-use refresh token replay across clients:** WorkBuddy refresh tokens are single-use. Running the **same domestic account** simultaneously in two places (e.g., Magpie + official `WorkBuddy.app`, Magpie + DeepSeek Harness, or stock `5.13.2` plugin + an auxiliary `5.9.3` check-in plugin sharing `plugin-auth.json`) causes concurrent refreshes and immediate `12153` revocation.
3. **High-frequency billing sweeps & single-account RPM bursts:** Polling multi-account `/billing/meter` every 3 minutes from one IP or hammering a single account above ~20 RPM via `pace-drain` accelerates session rate-limiting.

<details>
<summary><strong>3 approaches tested and ruled out</strong></summary>

- **Personal `ck_` / `pt_` API keys:** Only available on paid/enterprise tiers; free personal accounts cannot create them at `www.workbuddy.cn/profile/keys`.
- **Keeping `WorkBuddy.app` open on the same account to "keep it alive":** Triggers single-use refresh-token replay and signs **both** sides out faster.
- **Windows-only `X-Device-Token` wrappers:** Do not pump `CFRunLoopGetMain()` and therefore time out on macOS.

</details>

## Why this plugin

| Feature | Behavior |
|---|---|
| **Real `X-Device-Token` on CN** | Minted via a minimal CoreFoundation `CFRunLoopRunInMode` N-API pump (`shim/cfpump.c`) inside a short-lived Node child process |
| **4 surgical hooks** | Attached only on `workbuddy` (`meterAsked`, `/v3/config`, `speech`, `chat`), stripping mutually exclusive `X-Machine-ID` / `X-Session-ID` |
| **Strict `workbuddy-ai` exemption** | International `workbuddy-ai` and API-key sessions are never touched; non-`domestic` SDK variants fail closed |
| **Fast & resilient caching** | 4-minute active cache (5-minute hard expiry), single-flight deduplication, 15s watchdog, and `MAGPIE_WORKBUDDY_DEVICE_TOKEN=0` kill-switch |
| **Upstream `0.2.92` parity** | Includes bounded recursive `$ref` union folding (`foldRoom` / `folding` / `foldFields`) so deep `$defs` tool schemas finish in ~2 ms |
| **Zero binary redistribution** | Repo ships pure JS + `cfpump.c` source only; compiles natively for `arm64` or `x86_64` on your Mac |

## How It Works

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/arch-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/arch-light.svg" />
    <img src=".github/assets/arch-light.svg" alt="Architecture diagram showing Magpie plugin spawning isolated Node worker with CFRunLoop shim to WorkBuddy.app native SDK" width="100%" />
  </picture>
</div>

## Quick Start

**Prerequisites:** macOS (`arm64` or `x86_64`), domestic `WorkBuddy.app` installed at `/Applications/WorkBuddy.app`, Node.js `>= 20`, and Xcode Command Line Tools (`xcode-select --install`).

### Option 1 — One-command clone & install (recommended)

```bash
git clone https://github.com/wscffaa/magpie-workbuddy-turing.git
cd magpie-workbuddy-turing
bash install.sh
```

`install.sh` compiles the local `CFRunLoop` shim into `~/.local/share/magpie-workbuddy-turing-shim`, symlinks your local `WorkBuddy.app` SDK, mounts the plugin into Magpie, and runs `npm run test:live`.

### Option 2 — Install via Magpie CLI

```bash
magpie plugin add github:wscffaa/magpie-workbuddy-turing
git clone --depth 1 https://github.com/wscffaa/magpie-workbuddy-turing.git /tmp/wb-turing-shim
bash /tmp/wb-turing-shim/scripts/setup-shim.sh && rm -rf /tmp/wb-turing-shim
```

Then disable the stock plugin so both do not compete for the same provider ID:

```bash
magpie plugin off @magpie-community/opencode-workbuddy-auth
```

## Copy-to-Agent

Paste this prompt into Claude Code, Codex, Antigravity, or Cursor to install and verify safely:

```text
Install wscffaa/magpie-workbuddy-turing into Magpie on this Mac:
1. Check /Applications/WorkBuddy.app, node (>=20), clang, and magpie CLI exist.
2. Clone https://github.com/wscffaa/magpie-workbuddy-turing into ~/.local/share/magpie-workbuddy-turing and run `bash install.sh`.
3. Disable the stock @magpie-community/opencode-workbuddy-auth plugin in Magpie.
4. Report the JSON output of `npm run test:live` without reading or printing any account tokens.
```

## Anti-`12153` & Stability Tips

> [!WARNING]
> WorkBuddy issues single-use refresh tokens. Do **not** keep the same domestic account logged into both Magpie and another client (e.g., official `WorkBuddy.app`, DeepSeek Harness, or `magpie-workbuddy-plus` CN tasks) at the same time — parallel token refreshes revoke the session with `12153`.

- **Billing refresh interval:** set Magpie's tray usage interval to `30` minutes (`trayUsageEvery=30`).
- **Multi-account pool settings:** `routing=rotate`, `maxSessions=3`, `maxRPM=4~6` with smooth queuing (`noQueue=false`), and group `stays=auto` to preserve ~97% KV Cache savings.
- **Isolate expired cold accounts:** remove already-expired accounts from active rotation via `magpie provider pool workbuddy --accounts <healthy_accounts>` so requests do not bounce on local `401`s.

## FAQ

<details>
<summary><strong>Environment variables, rollback & troubleshooting</strong></summary>

| Variable | Default | Purpose |
|---|---|---|
| `MAGPIE_WORKBUDDY_DEVICE_TOKEN` | enabled | Set `0` / `false` / `off` to temporarily disable `X-Device-Token` attachment |
| `WORKBUDDY_APP_PATH` | `/Applications/WorkBuddy.app` | Custom path to domestic `WorkBuddy.app` |
| `WORKBUDDY_TURING_SHIM_DIR` | `~/.local/share/magpie-workbuddy-turing-shim` | Target directory for `scripts/setup-shim.sh` |
| `WORKBUDDY_TURING_SDK_DIR` | auto-detect | Explicit SDK directory override (falls back to `~/.dsh/turing-sdk-macos-shim` automatically) |
| `WORKBUDDY_NODE_BIN` | auto-detect | Explicit Node.js binary path for the child worker |
| `WORKBUDDY_APP_VERSION` | `5.13.2` | Product version reported to `sdk.configure()` |

- **Does this affect `workbuddy-ai` (international)?** No. `site.ai === true` and API-key sessions bypass `attachTuringToken` completely, and unit tests verify zero header mutation.
- **Uninstall shim cleanly:** `bash scripts/uninstall-shim.sh` (leaves `WorkBuddy.app` untouched).
- **Verify unit tests:** `npm test` (zero hardware required).
- **Verify live token minting:** `npm run test:live` (prints `tokenPrefix`, `tokenLen`, `coldMs`, `warmMs` only — never logs full token).

</details>

## Community & Acknowledgments

- Upstream provider architecture and auth state engine from [`@magpie-community/opencode-workbuddy-auth`](https://github.com/magpie-community/plugins) (MIT).
- Thanks to the [LINUX DO](https://linux.do) community for troubleshooting discussions, reproducible `12153` reports, and ecosystem feedback.

<details>
<summary>Star History</summary>

[![Star History Chart](https://api.star-history.com/svg?repos=wscffaa/magpie-workbuddy-turing&type=Date)](https://star-history.com/#wscffaa/magpie-workbuddy-turing&Date)

</details>

## License

MIT — see [LICENSE](LICENSE), [SAFETY.md](SAFETY.md), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
