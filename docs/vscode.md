# Use the harness from VS Code

Point the Claude Code extension in VS Code at the harness, and open the harness dashboard from inside VS Code. Back to the [README](../README.md) · [Claude Code and agent tools](claude-code.md).

The steps below use PowerShell, the default terminal on Windows. On macOS or Linux, use the same settings file (`~/.claude/settings.json`) and the same commands in your usual shell.

## 1. Start the harness

In a terminal, in the `custom-ai-harness` folder:

```powershell
npm run all
```

Leave that window open. The dashboard is at http://localhost:3000/ui. Check it loads before you go on.

## 2. Install the extension

In VS Code, open Extensions (Ctrl+Shift+X), search for **Claude Code**, and install the one published by Anthropic.

## 3. Point the extension at the harness

The extension reads the same settings file as the `claude` command, `%USERPROFILE%\.claude\settings.json` (on macOS or Linux, `~/.claude/settings.json`). Its `env` block sets variables for every Claude Code session, including the ones the extension starts.

Open the file (create it if it is not there):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude" | Out-Null
notepad "$HOME\.claude\settings.json"
```

Put this in it. If the file already has other settings, add only the `env` block and keep the rest:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:3000",
    "ANTHROPIC_AUTH_TOKEN": "local-harness",
    "CLAUDE_CODE_AUTO_MODE_SERVER": "0"
  }
}
```

What each line does:

- `ANTHROPIC_BASE_URL` sends Claude Code's requests to the harness instead of Anthropic.
- `ANTHROPIC_AUTH_TOKEN` is a placeholder for a local harness, which ignores it. It keeps your real Anthropic credentials out of the path.
- `CLAUDE_CODE_AUTO_MODE_SERVER` set to `0` lets auto mode run its own checks, because the harness cannot pass the server-side ones through. See [Auto mode](claude-code.md#using-claude-code-through-the-harness).

Then reload VS Code: press Ctrl+Shift+P, choose **Developer: Reload Window**. Environment changes only reach the extension after a reload.

### Pick a model or routing (optional)

By default the Router chooses a model for each request. To pin a model, or use a named routing, add a header line to the same `env` block. Multiple headers are separated by a newline (`\n` in JSON):

```json
"ANTHROPIC_CUSTOM_HEADERS": "x-harness-model: anthropic/claude-sonnet-5.5"
```

```json
"ANTHROPIC_CUSTOM_HEADERS": "x-harness-profile: cheap-and-quick"
```

```json
"ANTHROPIC_CUSTOM_HEADERS": "x-harness-strategy: auto"
```

`x-harness-strategy: auto` lets Jev pick the routing for each request. This header needs Claude Code v2.1.227 or later. The [routing page](routing.md) lists the model and routing names you can use.

## 4. Check it works

Open a new Claude Code panel in VS Code and send a short message. Then open the dashboard. The routing log shows the request and which model answered it.

If the panel asks you to sign in to Claude, turn on **Claude Code: Disable Login Prompt** (the setting `claudeCode.disableLoginPrompt`) in VS Code's Settings. Requests go to the harness with the token from step 3, not to a Claude account.

## Hosted harness

If you use a harness on a server (see [Run it on a server](server-docker.md) or [Run it on Fly.io](fly.md)), change the two values:

```json
"ANTHROPIC_BASE_URL": "https://your-harness.example.com",
"ANTHROPIC_AUTH_TOKEN": "your HARNESS_PASSWORD, or your API key from the Users page"
```

The harness checks the token as a bearer password or key. Do not use `ANTHROPIC_API_KEY` for this. VS Code then asks you to approve the key once, and it overrides any Claude subscription you have signed in with.

## Open the dashboard from VS Code

Two ways, pick one:

**Simple Browser (inside VS Code).** Press Ctrl+Shift+P, choose **Simple Browser: Show**, and enter `http://localhost:3000/ui`. The dashboard opens in a tab next to your code.

**Tasks (one click, from the repo).** The repo has a `.vscode/tasks.json` with two tasks:

- **Harness: start everything** runs `npm run all` in its own terminal panel.
- **Harness: open dashboard** opens `http://localhost:3000/ui` in your default browser.

Run one with Ctrl+Shift+P, then **Tasks: Run Task**. Start everything first, then open the dashboard once it is up.

## Command guard

The repo's `.claude/settings.json` does not turn on the command guard for you. To have the extension check commands before they run, add the hook to your own `~/.claude/settings.json` as described in [Command guard](claude-code.md#command-guard-jev-checks-commands-before-they-run). The guard hook already defaults to `http://localhost:3000/v1/guard`.

## Troubleshooting

- **The panel says it cannot connect or hangs.** The harness is not running. Start it with `npm run all`, then reload the window.
- **Requests do not show on the dashboard.** The `env` block did not load. Check the file is valid JSON (no trailing commas), then run **Developer: Reload Window**.
- **Auto mode says the action "isn't eligible".** `CLAUDE_CODE_AUTO_MODE_SERVER` is missing or not `0`.
- **Sign-in prompt appears.** Turn on `claudeCode.disableLoginPrompt` as described above.
- **The Tasks entry does nothing.** Run the **Harness: start everything** task first; the browser opens before the server is ready otherwise.
