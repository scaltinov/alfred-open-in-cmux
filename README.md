# Open in cmux — Alfred Workflow

Open any folder in [cmux](https://cmux.com/) (the macOS-native terminal for AI coding agents) as a new workspace, straight from Alfred.

It's a **File Action**: select one or more folders in Finder (or in Alfred's file navigation) and run **Open in cmux**. Each folder opens as a new cmux workspace with that directory as its cwd.

## Install

1. Download `Open-in-cmux.alfredworkflow` from the [latest release](../../releases/latest).
2. Double-click it to import into Alfred (requires the Alfred Powerpack).
3. cmux must be installed at `/Applications/cmux.app`.

## Usage

- In Finder: select a folder → invoke Alfred's File Actions (default `⌥⌘\`) → **Open in cmux**.
- In Alfred: find a folder → press `→` (or Tab) for actions → **Open in cmux**.
- Multiple folders selected → each opens in its own workspace.

## How it works (and why it's done this way)

The action script is a single line:

```bash
for p in "$@"; do open -a cmux "$p"; done
```

It deliberately uses `open -a cmux` (LaunchServices) instead of the bundled `cmux <path>` CLI.

**Why not the CLI?** The cmux CLI talks to the app over a Unix domain socket. A process spawned by Alfred has Alfred as its *responsible process*, and cmux's socket peer check rejects it — every call fails with:

```
Error: Failed to write to socket (Broken pipe, errno 32)
```

The same CLI command works fine from a terminal but not from Alfred's process context (it's not an environment/PATH issue, and no `--password` flag fixes it).

`open -a cmux "<path>"` routes through LaunchServices and hits the app's `openFile` entry point — the same mechanism behind cmux's built-in macOS Service **"New cmux Workspace Here"** (`NSMessage openTab`). No socket, no auth problem, works from Alfred.

## License

MIT
