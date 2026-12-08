# Contributing

Thanks for looking. claudex runs `claude`, `codex` and `git` as subprocesses and keeps your prompts and replies in `.claudex/`, so the bar for a change is that it doesn't run or write anything the user didn't ask for.

## Running the tests

You need Python 3.11 or newer.

```
pip install -e . pytest
pytest
```

The tests fake the subprocess calls and run in a temp directory, so they don't call the real Claude or Codex CLIs and don't touch your repo or your own `.claudex/`. CI runs the same command on Python 3.11, 3.12 and 3.13.

## What fits

- A limit or error message from Claude Code or Codex that claudex doesn't recognize, with the text it printed.
- A switch that carried over too little or too much context. Say what the handoff held and what was missing.
- A clearer prompt, summary or error message.

## What doesn't

- Anything that sends your prompts, replies or repo contents somewhere new.
- New dependencies. There are three (`typer`, `rich`, `pydantic`); open an issue before adding more.
- Passing flags to `claude` or `codex` that loosen their safety defaults.

## Style

Match what is there. Comments say why, in a line or two. A change to behaviour comes with a test. Keep user-facing text plain.

## Security

If you find a way to make claudex run, write or leak something it shouldn't, please report it privately. [SECURITY.md](SECURITY.md) says how.
