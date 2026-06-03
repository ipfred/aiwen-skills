# aiwen-skills

[埃文科技](https://www.ipplus360.com/) AI Agent Skills — 让你的 AI Agent 拥有 IP地址相关信息查询能力。

## Skills 一览

| Skill | 功能 | 依赖 |
|---|---|---|
| **aw-geoip** | IP 地理定位、场景识别、WHOIS、ASN、宿主信息、风险画像、真人识别、行业分类 | `aw-cli` |

### aw-geoip

IP 地理位置与智能分析 Skill。通过 CLI 工具 `aw-cli` 实现 IP 情报查询，支持：

- **IP 地理定位** — 城市/区县/街道级 IPv4/IPv6 定位
- **当前 IP 定位** — 自动检测出口 IP 及位置
- **IP 场景识别** — 家庭宽带/数据中心/企业专线 等
- **WHOIS 信息** — IP 注册信息、网段、联系人（仅 IPv4）
- **AS 映射** — AS 号与 AS 名称（仅 IPv4）
- **宿主信息** — ISP、组织、AS 名称（仅 IPv4）
- **风险画像** — VPN/代理/Tor 检测与风险评分（仅 IPv4）
- **真人识别** — 真人/机器人流量判断（仅 IPv4）
- **行业分类** — IP 行业归属（仅 IPv4）
- **批量查询** — 从文件批量查询 IP

> 每个 CLI 调用均为计费请求，Skill 会按需查询，不会盲目调用所有接口。

---

## 安装

### 方式一：npx 一键安装（推荐）

适合大多数用户，自动安装 Skills 并配置 Agent 工具链：

```bash
npx skills add ipfred/aiwen-skills -y -g
```

安装完成后，你的 AI Agent（Codex、Cursor、Windsurf、Claude Code 等）会在对话中自动识别 IP 相关问题并调用 `aw-cli`。

全局安装 vs 项目安装：

| 方式 | 命令 | Skills 位置 | 适用场景 |
|------|------|-------------|---------|
| 全局安装 | `npx skills add ipfred/aiwen-skills -y -g` | `~/<agent>/skills/` | 所有项目通用 |
| 项目安装 | `npx skills add ipfred/aiwen-skills -y` | `./<agent>/skills/` | 随项目提交、团队共享 |

### 方式二：手动下载

适合无法使用 npx 的环境：

1. 从 [Releases](https://github.com/ipfred/aiwen-skills/releases/latest) 下载最新版本
2. 解压后将 `skills/` 目录复制到你的 Agent skills 目录：

   ```bash
   # 全局安装目录示例
   cp -r skills/aw-geoip ~/.codex/skills/

   # 项目级安装目录示例
   cp -r skills/aw-geoip ./.agents/skills/
   ```

### 更新 Skills

```bash
# 更新所有全局 Skills
npx skills update -g

# 仅更新 aw-geoip
npx skills update aw-geoip -g
```

---

## 安装依赖：aw-cli

Skills 依赖 `aw-cli` 命令行工具。如果尚未安装，请按以下方式安装：

### 方式一：npx 一键安装和配置（推荐）

```bash
npx aiwen-geoip-cli@latest install
```

该命令会启动安装向导：安装/升级全局 `aiwen-geoip-cli`、配置 API Key、安装 Skills。如果你已经通过上面的方式安装了 Skills，此步骤可只用来安装 CLI 和配置 API Key。

### 方式二：npm 全局安装

```bash
npm install -g aiwen-geoip-cli
```

### 方式三：从 GitHub Release 手动安装

适合内网或无法通过 npm 下载的场景：

1. 从 [Releases](https://github.com/ipfred/aiwen-cli/releases/latest) 下载对应平台包：

2. 解压并将可执行文件加入 PATH：

   ```bash
   # Linux / macOS
   mkdir -p ~/.local/aw-cli
   tar -xzf aw-cli-<version>-linux-amd64.tar.gz -C ~/.local/aw-cli
   export PATH="$HOME/.local/aw-cli:$PATH"
   ```

   ```powershell
   # Windows PowerShell
   New-Item -ItemType Directory -Force C:\Tools\aw-cli
   Expand-Archive .\aw-cli-<version>-windows-amd64.zip -DestinationPath C:\Tools\aw-cli -Force
   # 将 C:\Tools\aw-cli 加入系统或用户 PATH
   ```

### 验证安装

```bash
aw-cli --version
aw-cli loc 8.8.8.8 --dry-run
```

### 配置 API Key

```bash
# 方式一：配置文件（推荐）
aw-cli config set api_key YOUR_API_KEY

# 方式二：环境变量
export AIWEN_API_KEY=YOUR_API_KEY

# 方式三：命令行临时覆盖
aw-cli loc 8.8.8.8 --api-key YOUR_API_KEY
```

> API Key 可在 [埃文科技-产品与服务](https://mall.ipplus360.com/pros/IPVFourGeoAPI) 注册购买。

## 常用命令速查

```bash
# IP 地理定位
aw-cli loc 8.8.8.8

# 区县级定位
aw-cli loc 8.8.8.8 --accuracy district

# 当前出口 IP 定位
aw-cli current

# IP 场景识别
aw-cli scene 8.8.8.8

# WHOIS 信息（仅 IPv4）
aw-cli whois 1.1.1.1

# 风险画像（仅 IPv4）
aw-cli risk 1.1.1.1

# 真人识别（仅 IPv4）
aw-cli identity 1.1.1.1

# 批量查询
aw-cli batch ips.txt --action loc

# 预览请求（不消耗配额）
aw-cli loc 8.8.8.8 --dry-run
```


## 支持的 Agent 平台

- OpenAI Codex
- Cursor
- Windsurf
- Claude Code
- 其他支持 `skills` 规范的 AI Agent

## 相关链接

- [埃文科技](https://www.ipplus360.com/) API Key 注册
- [aiwen-skills 仓库](https://github.com/ipfred/aiwen-skills) — Skill 定义
- [aw-cli 仓库](https://github.com/ipfred/aiwen-cli) — CLI 工具源码

## License

MIT License