# Security

## What claudex does on your machine

claudex runs locally. It has no server and makes no network calls of its own. It runs these as subprocesses in your repo:

- `claude` (Claude Code CLI) and `codex` (Codex CLI), with your prompt and, after a switch, a handoff of your last exchange
- `git`, to read the state of your repo for the handoff

Those CLIs use their own logins and talk to their own services.

## What it writes

In `.claudex/` in the repo you run it from:

- every prompt you send and every reply, in `transcript.ndjson`
- the handoff (`handoff.md`), which can include a snapshot of your repo state
- `state.json`, which tracks which CLI is ready or cooling down
- `config.toml`, only if you create one

Because prompts and replies can contain code, paths and secrets you pasted, keep `.claudex/` out of git (it is in this repo's `.gitignore`; add it to yours). `claudex reset` deletes these files for the repo.

With `claudex install-wrappers` it also writes small wrapper scripts to `~/.claudex/bin`. They only choose which CLI to open.

## Limits

Codex starts in read-only mode, but you can change that in the config. When you do, Codex can edit files and run commands in your repo, which is Codex's behaviour and not something claudex restricts. Read what a handoff contains before you switch if the repo holds anything sensitive.

## Reporting a vulnerability

If you find a way to make claudex run something you didn't ask for, write outside `.claudex/` and `~/.claudex/`, or leak prompts, replies or repo contents somewhere they shouldn't go, report it privately. Open this repository's **Security** tab and choose **Report a vulnerability**. If that option isn't shown, open an issue that says only that you have a security report, with no details, and a private channel will be arranged. Please don't put details in a public issue.

This is a single-maintainer project with no bug bounty. You'll get an honest answer about whether and when it will be fixed.
