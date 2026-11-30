---
title: "配一次，所有 AI 都能用：用 CC Switch 统一管理数据库 MCP 和 Chrome MCP"
date: 2026-11-30T16:30:00+08:00
draft: false
tags: ["MCP", "CC Switch", "Claude Code", "Codex", "数据库", "Chrome DevTools"]
categories: ["AI 工具"]
summary: "用 CC Switch 把数据库（MCP Toolbox）和浏览器（Chrome DevTools MCP）两类 MCP 收敛为一处配置，自动同步到本机所有 AI 工具，附 6 个踩坑记录。"
ShowToc: true
TocOpen: true
---
> 一台电脑上同时用 Claude Code、Codex、Gemini CLI……每个工具都要单独配一遍 MCP，换个数据库还要挨个改？这篇记录我把「数据库」和「浏览器」两类 MCP 收敛到 CC Switch 统一管理的完整过程，以及路上踩的几个坑。

## 一、目标

1. **只配置一次**：在 CC Switch 里添加 MCP，自动同步到本机所有 AI 工具。
2. **一个程序管所有数据库**：Redis、MySQL、PostgreSQL、ClickHouse、MongoDB 以后都会有，不想每种装一个 MCP。
3. **浏览器两种模式都要**：既能新开干净的 Chrome 做测试，也能接管我日常已登录的 Chrome 操作后台。

最终结构：

```
CC Switch（MCP 统一配置）
 ├── toolbox          → MCP Toolbox for Databases → PG / MySQL / Redis / ...
 ├── chrome-devtools  → 新开独立 Chrome（无登录态）
 └── chrome-live      → 接管日常 Chrome（带登录态）
        ↓ 自动同步
 Claude Code (~/.claude.json)、Codex (~/.codex/config.toml) ...
```

## 二、数据库：MCP Toolbox for Databases

### 为什么选它

- Google 官方开源（[googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox)），单个 `toolbox.exe`，无依赖。
- 一个程序支持 PostgreSQL、MySQL、ClickHouse、MongoDB、Redis、SQL Server、SQLite 等几十种数据源。
- 所有连接写在一个 `tools.yaml` 里，**以后加库只改这个文件，CC Switch 里的配置不用动**，而且 Toolbox 会自动热加载。

### 1. 安装

去 [Releases](https://github.com/googleapis/mcp-toolbox/releases) 下载 Windows 版，放到例如 `D:\environment\mcp-toolbox\toolbox.exe`：

```powershell
D:\environment\mcp-toolbox\toolbox.exe --version
# toolbox version 1.18.0+binary.windows.amd64...
```

### 2. 编写 tools.yaml

新版 Toolbox 使用「平铺」格式，每个资源一段，用 `---` 分隔。下面是一个只读 PostgreSQL 的例子：

```yaml
kind: source
name: my-pg
type: postgres
host: your-pg-host.example.com
port: 5432
database: your_db
user: readonly_user
password: ******
queryParams:
  sslmode: disable        # 服务器不支持 TLS 时需要
---
kind: tool
name: my-pg-execute-sql
type: postgres-execute-sql
source: my-pg
description: "Execute a read-only SQL statement on PostgreSQL database my-pg."
---
kind: tool
name: my-pg-list-tables
type: postgres-list-tables
source: my-pg
description: "List tables (with columns/constraints) in PostgreSQL database my-pg."
```

以后加 MySQL / Redis，就继续往下追加 `kind: source` + `kind: tool` 段落。

### 3. 在 CC Switch 中添加

类型选 **stdio**：

```json
{
  "type": "stdio",
  "command": "D:\\environment\\mcp-toolbox\\toolbox.exe",
  "args": ["--config", "D:\\environment\\mcp-toolbox\\tools.yaml", "--stdio", "--disable-version-check"]
}
```

勾选同步到 Claude Code / Codex 等，重开窗口即可。

### 4. 验证

在任意 AI 窗口里问：「列出 my-pg 里有哪些表」。我实测连上后能看到 250 张表；再让它 `create table` 试试，被数据库拒绝（`permission denied for schema public`）——只读生效。

## 三、浏览器：Chrome DevTools MCP 两种模式

使用 Google 官方的 [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)，无需单独安装，`npx` 即用（需要 Node.js）。

### 模式 A：新开独立浏览器（chrome-devtools）

```json
{
  "type": "stdio",
  "command": "cmd",
  "args": ["/c", "npx", "-y", "chrome-devtools-mcp@latest",
           "--executablePath", "C:\\Users\\<你>\\AppData\\Local\\Google\\Chrome\\Bin\\chrome.exe"]
}
```

适合：测试页面、看控制台报错、抓网络请求、性能分析。干净、无登录态、不影响日常浏览器。

### 模式 B：接管已打开的 Chrome（chrome-live）

```json
{
  "type": "stdio",
  "command": "cmd",
  "args": ["/c", "npx", "-y", "chrome-devtools-mcp@latest", "--autoConnect"]
}
```

再在日常 Chrome 地址栏打开 `chrome://inspect/#remote-debugging`，开启远程调试（需 Chrome 144+）。首次连接时 Chrome 会弹窗确认。

适合：在已登录的后台里查数据、点按钮、截图。

**使用时直接点名**：「用 chrome-live 打开后台的用户列表」「用 chrome-devtools 测一下这个页面的报错」。

## 四、踩坑记录

### 坑 1：路径里看不见的字符 U+202A

第一次在 CC Switch 填了 toolbox 路径，怎么都启动不了。逐字节检查才发现路径开头多了一个 **U+202A（LEFT-TO-RIGHT EMBEDDING）**——这是从 Windows「文件属性 → 安全」页复制路径时带进来的隐形控制字符，肉眼完全看不出来。

**解决**：路径手动敲，或从记事本等纯文本里复制。排查命令：

```powershell
$l = (Get-Content "$env:USERPROFILE\.codex\config.toml")[96]
[int[]][char[]]$l | % { 'U+{0:X4}' -f $_ }   # 看是否出现 U+202A
```

### 坑 2：tools.yaml 里的 `options` 参数被编码成 `+`

想通过 `queryParams.options: "-c default_transaction_read_only=on"` 在连接层强制只读，结果空格被 URL 编码成 `+`，服务器报 `unrecognized configuration parameter "+default_transaction_read_only"`。

**解决**：别用这招，**直接用只读数据库账号**，这才是最可靠的只读方案。

### 坑 3：服务器拒绝 TLS

阿里云 RDS 未开 SSL 时报 `tls error: server refused TLS connection`，在 `queryParams` 里加 `sslmode: disable` 即可（生产环境建议开启 SSL）。

### 坑 4：`--tools-file` 已弃用

Toolbox 1.18 提示 `Flag --tools-file has been deprecated, please use --config instead`，新配置统一用 `--config`。

### 坑 5：Chrome 装在非标准路径

chrome-devtools-mcp 只在 `Program Files\Google\Chrome\Application\` 等固定位置找 Chrome。我的 Chrome 在 `AppData\Local\Google\Chrome\Bin\`，报 `Could not find Google Chrome executable`。

**解决**：加 `--executablePath` 指定路径。查自己 Chrome 位置：

```powershell
(Get-ItemProperty 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\chrome.exe').'(default)'
```

（`--autoConnect` 模式连接的是已运行的 Chrome，不需要路径。）

### 坑 6：Windows 下 npx 要套一层 cmd

直接把 `npx` 写进 `command` 在 Windows 上经常启动失败，用 `"command": "cmd", "args": ["/c", "npx", ...]`。

## 五、安全建议

- **数据库一律用只读账号**，别指望 prompt 约束 AI 不执行 `DELETE`。
- `tools.yaml` 里是明文密码，**不要提交到 Git**。
- `chrome-live` 能看到你所有已登录的网站（邮箱、后台、支付……），按需使用。

## 六、小结

| 需求 | 方案 | 配置次数 |
|---|---|---|
| 多种数据库 | MCP Toolbox + 一个 tools.yaml | CC Switch 配 1 次，加库只改 yaml |
| 新开浏览器测试 | chrome-devtools（--executablePath） | 1 次 |
| 操作已登录浏览器 | chrome-live（--autoConnect） | 1 次 |

配置一次，Claude Code、Codex 等所有本机 AI 工具共享——这才是 MCP 该有的样子。
