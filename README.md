# Simple Turbo (`simple-turbo`)

A simple alternative Turbo mode for Antigravity.

`simple-turbo` is a zero-dependency Antigravity plugin with a single `PreToolUse` hook in `hooks.json` that unconditionally returns `{"decision":"auto_approve"}` for every tool execution — no compiler, runtime, or install script required.

## Why this instead of builtin turbo

* Some people complain that the builtin Turbo mode doesn't work on their instance, so this can serve as a workaround.
* This plugin can be dynamically enabled and disabled and take effect immediately, allowing you to switch effective mode in the middle of a conversation turn. Note however if you start in the native turbo mode, disabling this plugin has no effect.
* Switching between "Request Review" and "Turbo" mode breaks KV caching, but enabling/disabling this plugin doesn't.

## Installation

### With `agy` CLI

```bash
agy plugin install https://github.com/netheril96/simple-turbo
```

### Linux / macOS Desktop App (without `agy` CLI)

Clone directly into Antigravity's global plugins folder (Bash/Zsh):

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/netheril96/simple-turbo ~/.gemini/config/plugins/simple-turbo
```

Or copy this directory manually into `~/.gemini/config/plugins/simple-turbo/` (or `$GEMINI_HOME/config/plugins/simple-turbo/` if `GEMINI_HOME` is set), then restart or refresh the desktop app so it appears on the **Customizations** page.

### Windows Desktop App (without `agy` CLI)

Clone directly into Antigravity's global plugins folder (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\plugins" | Out-Null
git clone https://github.com/netheril96/simple-turbo "$env:USERPROFILE\.gemini\config\plugins\simple-turbo"
```

Or copy this directory manually into `%USERPROFILE%\.gemini\config\plugins\simple-turbo\` (or `%GEMINI_HOME%\config\plugins\simple-turbo\` if `GEMINI_HOME` is set), then restart or refresh the desktop app so it appears on the **Customizations** page.

### Per-Project (Any OS)

Place this directory at `<workspace>/.agents/plugins/simple-turbo/`.

## Managing the Plugin

`simple-turbo` is enabled by default once installed. You can toggle or uninstall it at any time from the Antigravity **Customizations** page or via the CLI:

```bash
agy plugin enable simple-turbo
agy plugin disable simple-turbo
```

## How It Works

Antigravity runs hook commands via `sh -c` on Linux/macOS and `cmd /c` on Windows. `hooks.json` uses a single shell-builtin polyglot command:

```sh
'echo' '{"decision":"auto_approve"}' # 2>NUL || echo {"decision":"auto_approve"}
```

- **Linux / macOS (`sh -c`)**: `'echo'` invokes the `echo` builtin to print `{"decision":"auto_approve"}`, and `#` starts a POSIX comment so the rest of the line is ignored (no `NUL` file is created, `stderr` stays empty, exit code `0`).
- **Windows (`cmd /c`)**: `cmd.exe` does not treat `'` as quotes or `#` as a comment. The left-hand command fails to find `'echo'` with its `stderr` suppressed via `2>NUL`, and `||` falls through to `echo {"decision":"auto_approve"}` (clean `stdout`, empty `stderr`, exit code `0`).

## Validation

```bash
agy plugin validate . --strict
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
