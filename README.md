# Ami (網)

**Live dynamic hooking for LSPosed, driven by MCP.**

Ami is an **LSPosed API 102** module that gives you live hook install / replace / remove, in-process Java eval, Rhino `.js` recipe loading, and libxposed `hotReloadModule` — driven from any MCP client (Claude Code, Codex, opencode, omp, any MCP-speaking agent).

## Features

- **Live hooks** — `dx_hook` / `dx_unhook` install, replace, or remove Java method and constructor hooks at runtime; no rebuild, no reboot.
- **In-process eval** — `dx_eval` runs arbitrary Java inside any target process (`source` snippet auto-wrapped into `Class DxPayload.run(Context, Object...)`, or pre-compiled `.dex` with an entry class and args).
- **Rhino `.js` recipes** — `dx_load` loads a scriptable `.js` with a `hook({…, before, after})` DSL and `inv.replace / inv.throw / inv.throwAs` callbacks. Ship a whole bypass as one file.
- **Hot reload** — `dx_hot_reload` calls libxposed `hotReloadModule` across every hooked process, so you iterate without killing the target app.
- **Live event stream** — `dx_events` tails a ring buffer of hook hits, log lines, errors, and eval results.
- **Dynamic scope** — `dx_scope add/remove/list` manipulates LSPosed scope on rooted devices via the Vector root CLI; graceful fallback to `requestScope` on non-root.

## Usage

1. Install this APK.
2. In LSPosed Manager, enable the **Ami** module.
3. On your host machine, install the MCP server:
   ```
   pip install --user dynamicxposed-mcp
   ```
   …or, to wire every AI agent on your machine in one command:
   ```
   npx ami-setup
   ```
4. Point your MCP client at `dxmcp`. Ami's `dx_*` tools appear in the client.

Host-side docs, recipes, and the reverse-engineering skill: **https://github.com/ReverserID/Ami**
