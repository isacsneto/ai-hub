# AI-Hub

Run several AI accounts side by side (Claude Code, Claude Desktop, Codex, the ChatGPT/Codex app, Grok Build (formerly Cursor), and web accounts in their own browser profiles). Each account stays isolated, and you share only what you choose.

- **Always separate:** logins, MCP servers, connectors and history. Each one stays inside its profile's folder.
- **Shared when you pick it:** skills, agents, commands, instruction files, plugins and a short list of approved settings. These live once in a library and go into the profiles you choose.

## Install the app

1. Download `AI-Hub-<version>-arm64-mac.zip` from [Releases](https://github.com/isacsneto/ai-hub/releases/latest), unzip it, and move **AI-Hub.app** to `/Applications`.
2. The app isn't signed with an Apple Developer ID, so the first time, right-click it and choose **Open**. (Or run `xattr -dr com.apple.quarantine /Applications/AI-Hub.app`.)
3. Optional: **AI-Hub menu → Install Command Line Tool** puts `aihub` in `~/.local/bin`. It runs the CLI bundled inside the app, so it updates along with the app.

### Updates

The app checks this repo's latest GitHub release when it starts and every 6 hours. You can also use **Check for updates** in the sidebar or the menu. When a newer version is out, a banner offers **Install and restart**. Before installing, the app checks that:
- the zip's SHA-256 matches the release's `SHA256SUMS.txt`,
- the app inside has the same bundle id,
- its version matches the release,
- its code signature verifies.

The previous version is kept in `~/.aihub/backups/app/`. Apple Silicon only, for now.

To publish a new version, run `scripts/release.sh 0.2.0`. It sets the version, commits, tags and pushes; the **Release** workflow then builds the app and publishes the GitHub release.

## Quick start (from source)

```sh
npm install
npm run build
npm link -w @aihub/cli            # puts `aihub` on your PATH

aihub import                      # dry run: finds the accounts already on this Mac
aihub import --apply              # register them where they are (--only / --skip)
aihub list
aihub doctor
aihub run claude-work             # launch a profile; extra args go to the tool
```

Desktop app from source: `npm run desktop` (it also lives in the menu bar as "◎ AI"). Package it yourself with `npm run package`, which writes `apps/desktop/release/`.

## Profiles

| Tool | What isolates it | New profile |
|---|---|---|
| `claude-code` | `CLAUDE_CONFIG_DIR` | `aihub profile add claude-code claude-work` |
| `claude-desktop` | `--user-data-dir`, plus `CLAUDE_CONFIG_DIR` for its Code tab | `aihub profile add claude-desktop desk-work --code-profile claude-work` |
| `codex` | `CODEX_HOME` | `aihub profile add codex codex-work` |
| `codex-desktop` | the ChatGPT/Codex app with that profile's `CODEX_HOME` | `aihub profile add codex-desktop gpt-app-work --codex-profile codex-work` |
| `cursor` | `--user-data-dir` (`--isolated-home` also separates `~/.cursor`, where MCP lives) | `aihub profile add cursor cursor-work --isolated-home` |
| `browser` | its own Chromium `--user-data-dir` | `aihub profile add browser chatgpt-work --browser chrome --url https://chatgpt.com` |

**Desktop AI updates.** Claude and ChatGPT/Codex can restart themselves to update without the profile folder, which means the default account. While the AI-Hub app is running (menu bar; **Open at Login** keeps it there), it notices this and fixes it. About 12 seconds after the update, it reopens the profile and closes the default window the update opened. A default window that was already open stays. When the app comes back in the right folder by itself, or an update installs without reopening anything, nothing happens. To turn it off, set `preferences.reopenAfterUpdate: false` in `hub.yaml`.

In the app, **New profile…** creates an account: Claude (Claude Code, plus the Claude desktop app on the same login if you want it), Codex/ChatGPT, Grok Build (formerly Cursor), or a web account in its own browser profile. Profiles that share a login (a terminal tool and the desktop app running on its folder) are shown as one account. Each terminal program has **Open in Terminal** and **Copy terminal command**; the copied `aihub run <profile-id>` command always selects that exact profile. App profiles have **Open app** and **Add to Dock**, which builds a launcher with the profile's badge and puts it in the Dock (it follows renames and goes away when the profile is removed). With several copies of an app open (say your personal Claude and a work one), **Open app** and the Dock launcher bring that profile's own window forward, or start it if it isn't running; macOS on its own would bring up whichever copy was opened first. **Edit → Remove…** stops tracking a profile: its folder and login stay, and it can also take out what was shared into it (plugins stay installed), or move a folder AI-Hub created to the Trash (only when no other profile uses that folder and nothing is running on it). The CLI equivalents are `aihub profile remove <id> [--unshare | --trash]`.

New profiles live in `~/.aihub/profiles/<id>`. Existing ones are adopted where they are. The hub never moves a folder, because Claude Code ties each login to the folder path.

## Sharing

```sh
aihub library add skill ./my-skill            # or: aihub library promote claude-default skill pr-review
aihub library add instruction ./coding-style.md
aihub share skill pr-review claude-work codex-work
aihub share instruction coding-style claude-work codex-work
aihub plugin add github@claude-plugins-official
aihub share plugin github@claude-plugins-official claude-work --allow-mcp
aihub setting set model opus && aihub share setting model claude-work
aihub apply --dry-run                         # what would change, everywhere
aihub undo                                    # reverse the last change made in tool folders
```

How each item gets into a profile:

| | Claude Code | Codex |
|---|---|---|
| skills | symlink | symlink (verified in Phase 0) |
| agents / commands | symlink | commands → copied into `prompts/` |
| instructions | `@import` lines in a managed block in `CLAUDE.md` | copied into a managed block in `AGENTS.md` |
| plugins | installed separately in each profile (`claude plugin install`) | not managed |
| settings | approved keys in `settings.json` | not supported |

Safety rules:
- **It only removes what it put there.** The hub records every item it places in `~/.aihub/state/` and never touches anything without such a record. A copy you edited, or text you changed inside the hub's block in `CLAUDE.md`/`AGENTS.md`, is left alone unless you pass `--force`.
- **Every change can be undone.** Changes happen in one transaction: replaced or removed things are moved into `~/.aihub/journal/`, a failed run rolls back, and `aihub undo` reverses the last run. The journal is written as changes happen, so a run cut short can be undone too. Undo leaves alone any file you edited after the hub wrote it, and says so. If something can't be put back (a permissions problem, say), it stays in the journal and the next `aihub undo` retries it; `aihub undo --skip` gives up on it.
- **Linked files stay linked.** If `CLAUDE.md` or `settings.json` is a symlink (into dotfiles, say), the hub won't replace it with a file; it reports a conflict instead. A managed block with damaged markers is also left for you to fix.
- **One change at a time.** The app and the CLI share a lock in `~/.aihub`, so two changes never interleave.
- **Plugins that bring MCP servers wait for approval.** The hub reads the plugin's marketplace files on disk; nothing is downloaded. Plugins with MCP servers, or with files it can't read offline, need `--allow-mcp` for each profile.
- **Folders owned by other tools are read-only.** Profiles managed by another tool (cpm, claude-account-guard) are only read until `aihub takeover`, which can be reversed with `--undo`.
- **Whole-folder links (cpm's `share = ["skills"]`) aren't silently replaced.** Switching to per-item links needs `--detach`.

## Launchers, icons, shell

```sh
aihub profile set claude-work --badge W --color "#3B7DD8"
aihub icon claude-work                    # preview PNG
aihub launcher build                      # ~/Applications/AI-Hub/<Label>.app with the badged icon (in the app: Add to Dock on each profile)
eval "$(aihub shell-init zsh)"            # in ~/.zshrc: a command per profile and per-folder switching
aihub link claude-work                    # this folder (and below) uses claude-work
```

CLI profiles open in your terminal (`preferences.terminal` in `hub.yaml`: Terminal, iTerm or Ghostty). Launchers for app profiles contain the exact `open …` command, so they work without Node.

## Backup

```sh
aihub export ~/aihub-backup.tgz           # hub.yaml + library (with history) + install records
aihub restore ~/aihub-backup.tgz --force  # current hub is moved to ~/.aihub/backups first
aihub library log / restore <rev>         # every library change is a git commit
```

Exports never include profile folders, logins or the journal.

## What has been verified

`packages/core/src/adapters/tested.ts` records what was tested, and on which version. When a terminal tool is newer than that (Claude Code, Codex, and the Codex inside the ChatGPT/Codex app), `aihub doctor` and the Health page re-check it on your Mac, once per version: they run it against empty temporary folders in a clean environment and confirm it stays inside them (no login, no MCP servers). No model calls, no real profile touched. Desktop apps and browsers isolate with Chromium's `--user-data-dir`, so they only warn on a new major version. For the full set of checks, run this from a normal Terminal:

```sh
scripts/phase0-remaining.sh
```

**Grok Build (Cursor) and MCP servers.** Cursor became Grok Build in version 3.32; an updated copy is still `Cursor.app` with the same folders, and a new download is `Grok Build.app`. AI-Hub finds either. It reads its MCP servers from `~/.cursor/mcp.json` in your home folder, not from its data folder, so every Cursor profile without its own home shares them. With one Cursor profile nothing is shared. When you add a second Cursor account, tick **Keep its MCP servers separate too** (or `--isolated-home`): it runs with its own home folder and its own `~/.cursor`. The Profiles page names any Cursor profiles that still share MCP servers.

This tool isolates accounts and their data, not files. Every profile runs as your macOS user.

## Layout

```
packages/core    adapters (one per tool), library, sharing engine, transactions, icons, launchers, doctor
packages/cli     the `aihub` command
apps/desktop     Electron app: Profiles, Sharing grid, Library, Health; menu bar launcher
scripts/         Phase 0 isolation checks
```

Development: `npm test` (vitest, against temporary home folders) and `npm run build`. Set `AIHUB_HOME=/some/dir` to use a hub other than `~/.aihub`. To check the desktop app without a visible window: `AIHUB_SMOKE=/tmp/shots npx electron apps/desktop` saves a screenshot of each page.

## License

[MIT](LICENSE)
