# GPTFree Account Manager

GPTFree Account Manager is a Magpie plugin for organizing account records and reviewing usage statistics on your computer. It keeps a separate, encrypted registry. **Changes to the registry never affect the source account pool or the accounts themselves.**

## Install in Magpie

Open **Plugins > Discover** in Magpie, paste the repository URL below, and install the plugin:

```text
https://github.com/CYoJkoY/Yoko-Magpie-GPTAccountPool
```

Open the GPTFree account management page in Magpie to get started. The plugin interface is currently in Chinese.

If the page does not open after an update, wait a few seconds and click **Reconnect**. The service retries the configured port for up to five seconds while the previous instance shuts down. If Magpie still reports a port conflict, stop any standalone copy you started or set the plugin's `port` option to an unused local port, then reload the plugin. Changing the port does not move your records.

## Run locally

With Node.js 20 or later installed, run this command from the repository root:

```text
npm start
```

Open `http://127.0.0.1:37991/ui` in your browser. The server listens only on the loopback address. Set `PORT` before starting the standalone server to use a different port.

## Manage account records

- **Add records.** Enter one email address per line or import addresses and groups from a local GPTFree v1 account pool you are authorized to manage.
- **Find records.** Search by masked email address, account number, tag, or note. Filter by group, tag, health, quota freshness, and image-availability state. Sort by health score, image quota, last check, last use, or failed image calls.
- **Organize records.** Edit tags and notes, add or remove tags in bulk without replacing other account details, move records between groups, or pause and resume them in bulk. To remove a record, pause it first and confirm removal.
- **Review usage.** See remaining image credits, how many records have recent checked quotas, records needing review, and separate text- and image-call success rates. Per-account views distinguish usable, exhausted, blocked, stale, failed, unchecked, and paused states.
- **Refresh safely.** The optional 30-second background check reads this computer's local files only. It pauses while the page is hidden, a dialog is open, records are selected, or an action is in progress. When nothing has changed, it checks a snapshot identifier rather than downloading the account list again.
- **Review changes.** The local audit log retains up to 200 recent actions. It records the action type and number of affected records without storing email addresses, tags, or notes. Duplicate email entries skipped during import are counted.

The registry holds up to 1,000 records. You can enter up to 500 addresses at a time. Local sync runs only when you request it. It reads `pool.enc.json` with the matching `master.key` and imports only email addresses and group assignments for new records. It never writes to the source files. Both import methods check every address before saving. If any address is invalid, the entire batch is rejected.

The plugin does not sign in to accounts, refresh quotas remotely, send model requests, switch accounts automatically, or bypass verification.

## Local storage and security

By default, the plugin stores its data in `.magpie-gptfree` under your home directory. To change the location, set `MAGPIE_GPTFREE_HOME` before starting the plugin.

| File | Purpose |
| --- | --- |
| `manager.enc.json` | Email addresses, groups, tags, and notes encrypted with AES-256-GCM. |
| `manager.key` | The local key required to decrypt the registry. |
| `account-audit.jsonl` | A plaintext log of recent actions. |
| `pool-stats.json` | Optional statistics that the plugin reads but does not modify or encrypt. |

**Back up both the registry and its matching key.** Without the key, you cannot recover the registry. Restrict access to the data directory and backups. Never put passwords, verification codes, or tokens in tags, notes, the repository, or public backups.

The local API masks email addresses, checks request origins, and limits request body size. The server keeps page session keys in memory only.

### If a file cannot be read

- **Registry (8 MiB) or source pool (32 MiB):** Check the file size and matching key. If the registry cannot be read, the dashboard clears the previous list and disables edits until you refresh successfully. A failed sync leaves the registry unchanged.
- **Statistics (8 MiB):** The dashboard still shows your records. If only some entries are invalid, it shows the remaining statistics. Repair the file and refresh to update the figures.
- **Audit log (256 KiB):** If a save succeeds but logging fails, the dashboard warns you. Do not repeat the action. Check directory permissions and archive an oversized log before the next edit.

## Development and verification

```text
npm run check
npm test
npm run bench
npm pack --dry-run
```

To include the optional browser test, make `playwright` and its Chromium browser available to Node and set `TEST_DASHBOARD=1` before running `npm test`. Set `BROWSER_CHANNEL=msedge` to use an installed Edge browser instead. The test opens the entry page in a scripts-only frame and exercises the editor against a temporary registry.

`npm run bench` creates temporary datasets of 100 and 1,000 synthetic accounts. It reports median (p50) and 95th-percentile (p95) latency for snapshots, API reads, and bulk updates.

Performance measurements depend on the machine, runtime, and storage. The unchanged-snapshot HTTP check avoids returning an unchanged account list; it is not a speedup for cold starts, changed data, or disk-writing actions. Re-run the benchmark on your own system before comparing performance.

## License

GPTFree Account Manager is available under the [MIT License](LICENSE).
