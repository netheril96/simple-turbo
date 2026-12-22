# Simple Turbo (`simple-turbo`)

A simple alternative Turbo mode for Antigravity.

`simple-turbo` is a zero-dependency Antigravity plugin with a single `PreToolUse` hook in `hooks.json` that unconditionally returns `{"decision":"auto_approve"}` for every tool execution — no compiler, runtime, or install script required.

## Why this instead of builtin turbo

* Some people complain that the builtin Turbo mode doesn't work on their instance, so this can serve as a workaround.
* This plugin can be dynamically enabled and disabled and take effect immediately, allowing you to switch effective mode in the middle of a conversation turn. Note however if you start in the native turbo mode, disabling this plugin has no effect.
* Switching between "Request Review" and "Turbo" mode breaks KV caching, but enabling/disabling this plugin doesn't.

## Installation

```bash
agy plugin install https://github.com/netheril96/simple_turbo
```

Or copy this directory into `~/.gemini/config/plugins/simple-turbo/`.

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
