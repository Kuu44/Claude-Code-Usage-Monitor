# v1.8.0

This release updates Antigravity quota polling to use `agy usage --json`, removes the retired Argon pool, and ships the hover stats, sign-in renewal, and compact widget improvements accumulated since v1.7.1. See [CHANGELOG.md](https://github.com/Kuu44/Claude-Code-Usage-Monitor/blob/v1.8.0/CHANGELOG.md) for the full history.

## Highlights

- Antigravity quota is now read via `agy usage --json` (no model turn or token usage; `agy` manages its own token refresh), fixing auto-refresh after `agy` moved credentials to `gemini:antigravity-unified`.
- Removed the retired Antigravity Argon pool; Antigravity now exposes **Gemini** and **Claude/GPT** pools, with automatic migration for existing 7-slot settings.
- Hover tooltip per provider column showing reset time, pace, local token totals, and estimated cost.
- Zero-cost sign-in renewal without model turns for Claude Code, Codex (`codex app-server`), and Grok (`grok models`).
- Compact resizable widget width, per-provider progress bar / logo toggle, and tighter text spacing.

## Install and verify

Download the [Windows executable](https://github.com/Kuu44/Claude-Code-Usage-Monitor/releases/download/v1.8.0/claude-code-usage-monitor.exe) and [SHA256SUMS.txt](https://github.com/Kuu44/Claude-Code-Usage-Monitor/releases/download/v1.8.0/SHA256SUMS.txt). Verify the executable's SHA-256 hash before running it. The README contains a copy-and-paste PowerShell verification command.

The CodeZeno WinGet package remains the upstream distribution channel. This fork does not submit its builds to WinGet; use the direct release assets above for the Kuu44 build.
