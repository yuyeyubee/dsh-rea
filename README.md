# dsh-rea

将 [REA](https://github.com/morluto/rea) MCP server 接入 DeepSeek Harness (DSH) 的配置包装器，可在插件管理中启用或停用。此仓库不包含 REA 本体，也不由 REA 官方维护。

## 前提

- 已安装 DSH 和 Git。
- 安装 Node.js 和 npm。当前示例使用 `rea-agents` 6.8.0，其要求 Node.js `^22.23.4`、`^24.22.1` 或 `>=26.12.1`。请通过 `node --version` 检查，并参阅 [REA 官方说明](https://github.com/morluto/rea)了解最新要求及其他依赖。

## 安装 REA

以下命令适用于 macOS / Linux，在独立目录安装 REA 本体：

```sh
mkdir -p "$HOME/.dsh/plugins/rea"
npm install --prefix "$HOME/.dsh/plugins/rea" rea-agents@6.8.0
"$HOME/.dsh/plugins/rea/node_modules/.bin/rea" --version
```

REA 的不同分析功能可能需要额外工具，安装与配置请参阅 [REA 项目](https://github.com/morluto/rea)。

## 安装包装器

1. 克隆仓库到本地：

   ```sh
   git clone https://github.com/yuyeyubee/dsh-rea.git
   ```

2. 编辑仓库中的 `cordis.patch.yml`，把 `command` 的占位符替换为 REA 脚本的**实际绝对路径**。使用上面的安装命令时，可以用以下命令查看路径：

   ```sh
   printf '%s\n' "$HOME/.dsh/plugins/rea/node_modules/rea-agents/scripts/rea.mjs"
   ```

   将输出的完整路径写入 `command`；不要直接写 `$HOME` 或 `~`，配置中的路径不会由 shell 展开。如果路径含有特殊字符，请用 YAML 引号包裹。

3. 在 DSH 的「设置 → 插件管理」中安装此本地 bundle，选择克隆的目录并启用。若你的 DSH 版本通过包管理配置本地 bundle，则将该目录作为本地依赖加入当前 profile，再在插件管理中启用。具体安装入口以 DSH 版本为准。
4. 启用后检查 REA MCP 工具是否可用；如未出现，检查 Node.js 版本、脚本路径及 DSH 中的 MCP 错误信息。必要时重启 DSH。

`command` 是可执行脚本路径，运行环境需要能在 `PATH` 中找到兼容的 Node.js。REA 不会随此包装器自动安装或更新。
