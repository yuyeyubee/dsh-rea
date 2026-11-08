# dsh-rea

> 把 [REA](https://github.com/morluto/rea)（Reverse Engineer Anything）的 MCP server 包装成一个**可开关**的 DeepSeek Harness 插件：在「设置 → 插件管理」里一键启用或停用，不必再手改 `~/.dsh/cordis.patch.yml`。

[![DSH](https://img.shields.io/badge/DeepSeek%20Harness-plugin-5c4ee5)](https://github.com/deepseek-ai/deepseek-harness)
[![REA](https://img.shields.io/badge/REA-MCP%20server-6f42c1)](https://github.com/morluto/rea)
![Unofficial](https://img.shields.io/badge/status-unofficial-lightgrey)

**中文** | [English](README.en.md)

这是一个 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）的**本地 bundle 包装器**：仓库里只有 `package.json` 和 `cordis.patch.yml`，通过一行 `insert` 把 `@deepseek-ai/dsh-mcp-client` 挂进 DSH 的 loader 树，指向你本机已安装的 REA。

它**不包含 REA 本体**，也不由 REA 官方维护。REA 的安装、升级、分析引擎（Hopper / Ghidra / IDA / JADX 等）都由你按 [REA 官方文档](https://github.com/morluto/rea) 自行准备。

---

## 它是什么 / 不是什么

| | 说明 |
| --- | --- |
| **是** | 一个可被 DSH 插件管理器开关的本地 bundle；注册 `serverName: rea` 的 stdio MCP server。 |
| **不是** | 不是 REA 本体，不下载、不安装、不更新 `rea-agents`；不是官方项目。 |
| **不适合** | 不想在 GUI 里开关、更愿意用官方 `rea setup --client dsh` 的场景（见下方对比）。 |

## 与官方接入方式的区别

REA 6.5.0 起官方支持 DeepSeek Harness：`rea setup --client dsh` 会把同样结构的 `insert` 写进**home patch** `~/.dsh/cordis.patch.yml`，对所有 profile 生效。本包装器走 profile 级 bundle，二者写入的 `id` 都是 `rea-mcp`：

| | 本包装器（profile bundle） | 官方 `rea setup --client dsh` |
| --- | --- | --- |
| 写入位置 | profile 的 bundle 配置 / `cordis.patch.yml` | `~/.dsh/cordis.patch.yml`（home patch） |
| 生效范围 | 当前 profile | 所有 profile |
| 启用 / 停用 | 插件管理里一键开关 | 手动编辑 YAML |
| `rea doctor --client dsh` | 不覆盖（它只检查 home patch） | 支持校验 |
| 配置来源 | 手动填写 REA 脚本绝对路径 | 自动探测已安装的 REA |

两种方式**不要同时启用**，否则同一个 `rea-mcp` 会被注册两次，工具列表里出现重复项。二选一即可。

## 前提条件

- 已安装 **DeepSeek Harness**（Desktop / Web），并且能打开插件管理。
- 已安装 **Node.js**，版本满足 REA 的要求。以 `rea-agents@6.8.0` 为例：`^22.23.4 || ^24.22.1 || >=26.12.1`（用 `node --version` 检查；升级 REA 后请以[官方说明](https://github.com/morluto/rea)为准）。
- 已把 **REA 本体**安装在稳定的绝对路径下（本仓库不负责安装）。
- 部分分析能力依赖外部引擎（Hopper、Ghidra、IDA、JADX、Apktool 等），按 REA 文档另行准备；纯静态 JavaScript / Electron 分析不需要 native 引擎。

## 安装

以下命令以 macOS / Linux 为例。

### 1. 安装 REA 本体

选一个固定目录安装（后续配置会引用这里的路径，不要随意移动）：

```sh
mkdir -p "$HOME/.dsh/plugins/rea"
npm install --prefix "$HOME/.dsh/plugins/rea" rea-agents@6.8.0
"$HOME/.dsh/plugins/rea/node_modules/.bin/rea" --version
```

### 2. 获取包装器

```sh
git clone https://github.com/yuyeyubee/dsh-rea.git ~/.dsh/local-bundles/dsh-rea
```

### 3. 填写 REA 脚本的绝对路径

编辑 `cordis.patch.yml`，把 `command` 的占位符替换为实际路径：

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

获取路径：

```sh
printf '%s\n' "$HOME/.dsh/plugins/rea/node_modules/rea-agents/scripts/rea.mjs"
```

注意：

- 必须写**绝对路径**，YAML 里的 `$HOME`、`~` 不会被 shell 展开。
- 路径含空格或特殊字符时，用 YAML 引号包裹，例如 `command: "/path/with space/rea.mjs"`。
- 默认写法依赖脚本的 shebang（`#!/usr/bin/env node`）和可执行位，因此 DSH 进程的 `PATH` 里必须有 `node`。更稳妥的替代写法是用 node 启动：

  ```yaml
        command: /absolute/path/to/node
        args:
          - /Users/you/.dsh/plugins/rea/node_modules/rea-agents/scripts/rea.mjs
          - mcp
  ```

### 4. 安装并启用 bundle

1. 在 DSH 中安装本地 bundle：让 Agent 调用 `plugin_manager` 的 `install_bundle`，目标是 `cordis.patch.yml` 所在目录的绝对路径；或在插件管理页面选择该目录安装。
2. 在「设置 → 插件管理」中找到 **rea** 并启用。
3. 重启 DSH（或按插件管理器提示刷新），让 MCP server 启动。

## 验证

1. 打开任意会话，让 Agent 列出可用工具，应能看到 `mcp__rea__*` 系列工具。
2. 试着发一句：「用 REA 分析这个 Electron 应用的主进程入口」或「列出 REA 可以做的分析类型」。
3. 如果工具没出现，按下面的排查表逐项检查。

## 停用 / 卸载

- **临时停用**：在插件管理里关闭 rea。关闭时插件管理器会在当前 profile 的 `cordis.patch.yml` 写入 `- id: rea-mcp` + `disabled: true` 覆盖项，不改动本仓库。
- **彻底移除**：关闭后从 profile 的 bundle 列表中移除 `dsh-rea`，再从本地删除克隆目录；REA 本体不受影响，可继续用 CLI 或其他客户端。

## 排查

| 现象 | 检查 |
| --- | --- |
| 插件管理里没有 rea | bundle 是否已安装到当前 profile；`package.json` 的 `dsh.bundle.patch` 是否指向 `cordis.patch.yml`。 |
| 启用后没有 `mcp__rea__*` 工具 | 是否重启过 DSH；`command` 路径是否存在且有可执行位；`node --version` 是否满足要求；查看 DSH 的 MCP 错误日志。 |
| 报 `ENOENT` / `spawn ... ENOENT` | `command` 路径写错，或 shebang 所需的 `node` 不在 `PATH` 中；改用「node + args」写法。 |
| 报 `EACCES` / permission denied | 脚本缺少可执行位：`chmod +x .../scripts/rea.mjs`，或改用 node 启动。 |
| 工具出现两份 | 同时启用了官方 `rea setup --client dsh` 和本包装器，二选一；并检查 `~/.dsh/cordis.patch.yml`。 |
| 部分分析能力不可用 | 缺少对应引擎或依赖，按 [REA 文档](https://github.com/morluto/rea) 安装 Hopper / Ghidra / JADX 等。 |
| 配置改了不生效 | YAML 缩进 / 引号写错，插件加载失败；查看 DSH 启动日志。 |

## 仓库结构

```
dsh-rea/
├── package.json        # bundle 清单：dsh.bundle.patch -> cordis.patch.yml
├── cordis.patch.yml    # 唯一的配置：插入 @deepseek-ai/dsh-mcp-client 行
└── README.md           # 中文说明（英文见 README.en.md）
```

## 相关链接

- REA 项目：[morluto/rea](https://github.com/morluto/rea) · [rea.tools](https://rea.tools/)
- REA 的 DeepSeek Harness 官方接入说明：[client-configuration.md#deepseek-harness](https://github.com/morluto/rea/blob/main/docs/getting-started/client-configuration.md#deepseek-harness)
- DSH MCP client：[@deepseek-ai/dsh-mcp-client](https://github.com/deepseek-ai/deepseek-harness/tree/main/packages/mcp/mcp-client)
- 同作者的另一个插件：[dsh-global-prompt](https://github.com/yuyeyubee/dsh-global-prompt)

## 许可

本仓库未单独声明许可证；REA 本体遵循其自身的 MIT 许可证。本仓库中的配置文件可以自由参考和修改。
