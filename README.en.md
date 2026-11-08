# dsh-rea

> Wrap the [REA](https://github.com/morluto/rea) (Reverse Engineer Anything) MCP server as a **toggleable** DeepSeek Harness plugin: enable or disable it from Settings → Plugins instead of editing `~/.dsh/cordis.patch.yml` by hand.

[![DSH](https://img.shields.io/badge/DeepSeek%20Harness-plugin-5c4ee5)](https://github.com/deepseek-ai/deepseek-harness)
[![REA](https://img.shields.io/badge/REA-MCP%20server-6f42c1)](https://github.com/morluto/rea)
![Unofficial](https://img.shields.io/badge/status-unofficial-lightgrey)

[中文](README.md) | **English**

A **local bundle wrapper** for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH). The repository contains only `package.json` and `cordis.patch.yml`: one `insert` row mounts `@deepseek-ai/dsh-mcp-client` into DSH's loader tree and points it at the REA installation already on your machine.

It does **not** bundle REA itself and is **not maintained by the REA project**. REA, its update cadence, and its analysis engines (Hopper / Ghidra / IDA / JADX, …) are yours to install per the [official REA documentation](https://github.com/morluto/rea).

---

## What it is / is not

| | Description |
| --- | --- |
| **Is** | A local bundle the DSH plugin manager can toggle; it registers a stdio MCP server named `rea`. |
| **Is not** | REA itself. It never downloads, installs, or updates `rea-agents`, and it is not an official project. |
| **Not for** | People who prefer GUI toggles over YAML — or who would rather use the official `rea setup --client dsh`. |

## Compared with the official setup

Since REA 6.5.0, DeepSeek Harness is officially supported: `rea setup --client dsh` writes the same `insert` structure into the **home patch** `~/.dsh/cordis.patch.yml`, applying to every profile. This wrapper instead ships a profile-level bundle. Both use the entry id `rea-mcp`:

| | This wrapper (profile bundle) | Official `rea setup --client dsh` |
| --- | --- | --- |
| Written to | profile bundle config / `cordis.patch.yml` | `~/.dsh/cordis.patch.yml` (home patch) |
| Scope | current profile | all profiles |
| Enable / disable | one toggle in the plugin manager | edit YAML manually |
| `rea doctor --client dsh` | not covered (it only checks the home patch) | verified |
| Configuration | you supply the absolute REA script path | auto-detects the installed REA |

Do **not** enable both at the same time — `rea-mcp` would be registered twice and the tool list would show duplicates. Pick one.

## Requirements

- **DeepSeek Harness** (Desktop or Web) with access to the plugin manager.
- **Node.js** compatible with REA. For `rea-agents@6.8.0`: `^22.23.4 || ^24.22.1 || >=26.12.1` (check with `node --version`; re-check the [official docs](https://github.com/morluto/rea) after upgrading REA).
- **REA installed** at a stable absolute path (this repository does not install it).
- Some analysis capabilities need external engines (Hopper, Ghidra, IDA, JADX, Apktool, …), set up per the REA docs. Static JavaScript / Electron analysis needs no native engine.

## Installation

The commands below target macOS / Linux.

### 1. Install REA

Pick a persistent directory — later configuration points here, so do not move it:

```sh
mkdir -p "$HOME/.dsh/plugins/rea"
npm install --prefix "$HOME/.dsh/plugins/rea" rea-agents@6.8.0
"$HOME/.dsh/plugins/rea/node_modules/.bin/rea" --version
```

### 2. Get the wrapper

```sh
git clone https://github.com/yuyeyubee/dsh-rea.git ~/.dsh/local-bundles/dsh-rea
```

### 3. Put the absolute REA script path in the config

Edit `cordis.patch.yml` and replace the `command` placeholder with the real path:

```yaml
# REA MCP server, inserted as a bundle row so the plugin manager can switch it.
- insert:
    - id: rea-mcp
      name: "@deepseek-ai/dsh-mcp-client"
      config:
        serverName: rea
        transport: stdio
        command: /Users/you/.dsh/plugins/rea/node_modules/rea-agents/scripts/rea.mjs
        args:
          - mcp
```

Print the path with:

```sh
printf '%s\n' "$HOME/.dsh/plugins/rea/node_modules/rea-agents/scripts/rea.mjs"
```

Notes:

- Use an **absolute path**. `$HOME` and `~` are not expanded inside YAML.
- Quote the value if the path contains spaces or special characters, e.g. `command: "/path/with space/rea.mjs"`.
- This form relies on the script's shebang (`#!/usr/bin/env node`) and executable bit, so `node` must be on the DSH process's `PATH`. A more robust alternative launches node explicitly:

  ```yaml
        command: /absolute/path/to/node
        args:
          - /Users/you/.dsh/plugins/rea/node_modules/rea-agents/scripts/rea.mjs
          - mcp
  ```

### 4. Install and enable the bundle

1. In DSH, install the local bundle: ask the agent to call `plugin_manager`'s `install_bundle` with the absolute path of the directory containing `cordis.patch.yml`; or pick that directory in the plugin-management UI.
2. Find **rea** under Settings → Plugins and enable it.
3. Restart DSH (or refresh as the plugin manager suggests) so the MCP server starts.

## Verify

1. Open a session and ask the agent to list its tools; you should see `mcp__rea__*` tools.
2. Try: "Use REA to analyze this Electron app's main-process entry" or "list the analysis types REA supports".
3. If no tools appear, work through the troubleshooting table below.

## Disable / uninstall

- **Temporarily disable**: turn rea off in the plugin manager. Disabling writes a `- id: rea-mcp` + `disabled: true` override into the current profile's `cordis.patch.yml`; this repository is untouched.
- **Remove completely**: disable it, remove `dsh-rea` from the profile's bundle list, then delete the clone. REA itself is unaffected and remains usable from the CLI or other clients.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| rea is missing from the plugin manager | Is the bundle installed into the current profile? Does `package.json`'s `dsh.bundle.patch` point at `cordis.patch.yml`? |
| No `mcp__rea__*` tools after enabling | Restart DSH; does the `command` path exist and is it executable? Does `node --version` satisfy REA? Check the DSH MCP error log. |
| `ENOENT` / `spawn ... ENOENT` | Wrong `command` path, or the `node` required by the shebang is not on `PATH`; switch to the explicit node + args form. |
| `EACCES` / permission denied | The script lacks the executable bit: `chmod +x .../scripts/rea.mjs`, or launch it with node. |
| Tools appear twice | Both the official `rea setup --client dsh` and this wrapper are active; keep one and re-check `~/.dsh/cordis.patch.yml`. |
| Some analysis capabilities fail | Missing engine or dependency; install Hopper / Ghidra / JADX etc. per the [REA docs](https://github.com/morluto/rea). |
| Config changes have no effect | YAML indentation/quoting error prevented the bundle from loading; check the DSH startup log. |

## Layout

```
dsh-rea/
├── package.json        # bundle manifest: dsh.bundle.patch -> cordis.patch.yml
├── cordis.patch.yml    # the only config: inserts the @deepseek-ai/dsh-mcp-client row
├── README.md           # Chinese guide
└── README.en.md        # English guide
```

## Links

- REA project: [morluto/rea](https://github.com/morluto/rea) · [rea.tools](https://rea.tools/)
- Official DeepSeek Harness integration notes: [client-configuration.md#deepseek-harness](https://github.com/morluto/rea/blob/main/docs/getting-started/client-configuration.md#deepseek-harness)
- DSH MCP client: [@deepseek-ai/dsh-mcp-client](https://github.com/deepseek-ai/deepseek-harness/tree/main/packages/mcp/mcp-client)
- The same author's other plugin: [dsh-global-prompt](https://github.com/yuyeyubee/dsh-global-prompt)

## License

This repository declares no license of its own; REA itself is MIT-licensed. The configuration files here are free to reference and modify.
