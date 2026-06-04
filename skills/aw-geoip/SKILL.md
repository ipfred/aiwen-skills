---
name: aw-geoip
version: 1.2.0
description: "AIWEN/IPPlus360 IP 地理位置与智能分析 Skill。通过 aw-cli 查询 IP 定位、场景、WHOIS、ASN、宿主、风险画像、真人识别、行业分类等。每次调用计费，仅查询用户实际需要的数据。"
metadata:
  requires:
    bins: ["aw-cli"]
  cliHelp: "aw-cli --help"
---

# AW-GeoIP — IP 地理位置与智能分析

通过 `aw-cli` CLI 查询 IP 地址相关信息。**每次 CLI 调用均为计费请求，仅查询用户实际需要的数据，不要盲目调用所有接口。**

## 何时使用

### 触发条件

当用户请求涉及以下任一情况时，**必须**加载本 skill：

- 查询 IP 地理位置（城市、区县、街道级定位）
- 查询当前网络IP 及其位置
- 查询 IP 场景类型（家庭宽带、数据中心、企业专线 等）
- 查询 IP WHOIS 注册信息、AS 号、宿主信息
- 查询 IP 风险画像（VPN、代理、Tor、风险评分）
- 真人/机器人流量判断
- IP 行业分类
- 批量 IP 查询
- 用户明确提到 "aw-cli"、"IP定位"、"IP地理"、"IP查询"、"IP风险"、"IP场景"、"真人识别"

### 不适用场景

- 用户只是在聊天中提到 IP 相关话题但不涉及实际查询
- 用户问的是其他 IP 工具（如 MaxMind、ipinfo），且没有说"用 aw-cli 查"
- 纯理论讨论 IP 协议，不需要执行查询

### 仅预览模式

如果用户只想预览请求参数而不实际调用 API（"这个查询会发什么请求"、"帮我用 --dry-run 看看"），直接在命令后加 `--dry-run`，不会消耗 API 配额。

## 前置条件

### 第一步：检查环境

收到任何 IP 查询请求后，**必须先**执行以下检查，不要假设环境已就绪：

```bash
# 检查是否已安装 aw-cli
aw-cli --version
```

### 第二步：根据检查结果引导用户

**如果 `aw-cli` 未安装，先尝试安装命令安装，然后提示用户手动配置key**

如果安装失败，提示用户选择以下任一方式安装：

```bash
# 用户手动交互式安装和配置 API Key
npx aiwen-geoip-cli@latest install

# 方式二：npm 全局安装 Agent自动执行用这种
npm install -g aiwen-geoip-cli
```

或从 [GitHub Releases](https://github.com/ipfred/aiwen-cli/releases/latest) 下载对应平台二进制文件手动安装。

安装完成后继续下一步。

**如果 `aw-cli` 已安装但未配置 API Key：**

检查方式——如果 `aw-cli config show` 输出的 `api_key` 为空，或执行命令返回 exit code 3（config error），说明未配置 API Key。

按以下步骤引导用户：

1. 告知用户需要 IPPlus360 / AIWEN 的 API Key：

   > 使用 IP 查询功能需要 API Key，请按以下步骤操作：
   >
   > 1. 打开 [IPPlus360 控制台](https://www.ipplus360.com/) 注册/登录
   > 2. 在控制台中创建 API Key
   > 3. 把 API Key 发给我，我帮你配置

2. 用户提供 Key 后，执行：

   ```bash
   aw-cli config set api_key "<用户提供的API_KEY>"
   ```

3. 验证配置是否生效：

   ```bash
   aw-cli loc 8.8.8.8 --dry-run
   ```

   确认返回 `ok: true` 后，开始正常查询。

**如果 `aw-cli` 已安装且 API Key 已配置：**

环境就绪，直接进入工作流程。

## 计费提醒

- 每次调用 `aw-cli`（除 `--dry-run`、`--version`、`config` 命令外）均触发一次计费 API 请求。
- **只查用户问的。** 用户问"这个 IP 在哪"，只调 `loc`——不要顺手再查 `scene`、`risk`、`whois`。
- **多维度查询是合理的。** 用户明确问"查一下这个 IP 的风险和场景"，可以同时调 `risk` 和 `scene`。
- 不确定用户需要哪个维度时，**先问再查**，不要盲目调用所有接口。
- 使用 `--dry-run` 预览请求参数，不消耗配额。

## 意图 → 命令映射

| 用户意图 | 命令 |
|---|---|
| 这个 IP 在哪？国家、城市、省份、坐标 | `aw-cli loc <ip>` |
| 我自己的出口 IP 和当前网络位置 | `aw-cli current` |
| 是家庭宽带、数据中心、CDN 还是 Anycast？ | `aw-cli scene <ip>` |
| 这个 IP 归谁所有 whois信息？注册信息、网段、联系人 | `aw-cli whois <ip>` |
| 这个 IP 属于哪个 AS？AS 号映射 | `aw-cli asn <ip>` |
| ISP / 组织 / AS 名称 | `aw-cli host <ip>` |
| 这个 IP 是否有风险？VPN、代理、Tor、风险评分 | `aw-cli risk <ip>` |
| 是真人流量还是机器人？ | `aw-cli identity <ip>` |
| 这个 IP 属于什么行业？ | `aw-cli industry <ip>` |
| 从文件批量查询 | `aw-cli batch <file> --action <action>` |

**模糊查询**：用户说"查一下 1.2.3.4"或"看看这个 IP"，默认使用 `aw-cli loc <ip>`（地理定位是最常见的需求）。用户提到"安全"、"风险"时，使用 `aw-cli risk <ip>`。

## 命令参考

### 地理定位

```bash
aw-cli loc <ip>                        # 城市级（默认）
aw-cli loc <ip> --accuracy district    # 区县级
aw-cli loc <ip> --accuracy street      # 街道级（仅 IPv4）
aw-cli loc <ip> --lang en              # 英文返回
```

### 当前 IP

```bash
aw-cli current                         # 检测出口 IP 并定位
aw-cli current --accuracy district
```

### IP 场景

```bash
aw-cli scene <ip>
```

### 仅 IPv4 命令

以下命令**仅支持 IPv4**。IPv6 地址传入会返回 exit code 2。

```bash
aw-cli whois <ip>      # WHOIS 注册信息
aw-cli asn <ip>        # AS 号映射
aw-cli host <ip>       # ISP、组织、AS 名称
aw-cli risk <ip>       # VPN/代理/Tor 检测、风险评分
aw-cli identity <ip>   # 真人/机器人判断
aw-cli industry <ip>   # 行业分类
```

### 批量查询

```bash
aw-cli batch ips.txt --action loc --format ndjson
aw-cli batch ips.csv --ip-column ip --action risk --output results.csv --format csv
```

## Response Fields

### Geolocation (`loc`)

| Field | Description |
|---|---|
| `continent` | 大洲 |
| `country` | 国家 |
| `province` | 省份 |
| `city` | 城市 |
| `district` | 区县(区县级) |
| `street` | 街道(街道级) |
| `lng` | 经度 |
| `lat` | 纬度 |
| `radius` | 定位半径 |
| `owner` | 所属机构 |
| `isp` | 运营商 |
| `asnumber` | 自治域编码 |
| `accuracy` | 精度：国家，省，城市，区县，街道 |

### Usage Scene (`scene`)

| Field | Description |
|---|---|
| `scene` | IP应用场景，家庭宽带、数据中心、企业专线、Anycast等|

### WHOIS (`whois`) — IPv4 only

| Field | Description |
|---|---|
| `netname` | 网络名 |
| `areacode` | 国家代码 |
| `status` | 分配状态 |
| `owner` | 所属机构 |
| `techinfo` | 技术联系人信息 |
| `admininfo` | 管理员信息 |

### AS Mapping (`asn`) — IPv4 only

| Field | Description |
|---|---|
| `asn` | 自治域编码 |
| `asname` | AS名称 |
| `allocated` | 分配时间 |
| `isp` | 运营商 |
| `type` | AS使用场景 |
| `industry` | AS所属行业 |

### Host Info (`host`) — IPv4 only

| Field | Description |
|---|---|
| `asnumber` | 自治域编码 |
| `asname` | AS名称 |
| `isp` | 运营商 |
| `owner` | 所属机构 |

### Risk Portrait (`risk`) — IPv4 only

| Field | Description |
|---|---|
| `tag` | 风险标签：Proxy / VPN / Sec_Dial / IDC / Tor / Scan / Brute_Force |
| `updatetime` | 风险捕获时间，格式 `2023-06-19 11:42:45` |
| `level` | 风险等级：高 / 中 / 低 / 无 |
| `score` | 风险分数，范围 0-100 |

### Identity (`identity`) — IPv4 only

| Field | Description |
|---|---|
| `real_person_rate` | 真人概率 |
| `mb_rate` | 秒拨概率 |
| `asnumber` | 自治域编码 |
| `isp` | 运营商 |

### Industry (`industry`) — IPv4 only

| Field | Description |
|---|---|
| `industry` | 所属行业 |

## 常用标志

| 标志 | 用途 |
|---|---|
| `--format json/table/csv/ndjson` | 输出格式（默认 json） |
| `--dry-run` | 预览请求参数，不消耗配额 |
| `--jq .data.country` | 用 jq 表达式过滤 JSON 输出 |
| `--timeout 30s` | 请求超时（默认 10s） |
| `--lang en/cn` | 返回语言 |

## 错误处理

失败响应格式：

```json
{ "ok": false, "error": { "type": "validation", "message": "action risk only supports IPv4" } }
```

| 退出码 | 类型 | 含义 | 处理方式 |
|---|---|---|---|
| 0 | success | 成功 | — |
| 1 | internal | 内部错误 | 重试一次，仍失败检查 aw-cli 版本 |
| 2 | validation | IP 格式错误 / IPv6 传入 IPv4-only 命令 / 无效精度或格式 | 检查 IP 格式，确认命令是否支持 IPv6 |
| 3 | config | 缺少 API Key / 配置文件解析失败 / 无效配置值 | 执行前置条件中的 API Key 配置流程 |
| 4 | api_error | 上游返回 4xx 或非 JSON 响应 | 检查 API Key 是否有效，稍后重试 |
| 5 | network | 超时 / DNS 失败 / 连接拒绝 / 上游 5xx | 检查网络，或用 `--timeout 30s` 增加超时 |

常见错误消息：

- `AIWEN_API_KEY is required` — 未配置 API Key（exit 3）
- `action <name> only supports IPv4` — IPv6 地址传入 IPv4-only 命令（exit 2）
- `invalid IP address: <ip>` — IP 格式无效（exit 2）
- `upstream API returned an error` — 上游 4xx（exit 4）
- Network timeout / DNS failure / connection refused — 网络异常（exit 5）

排查步骤：
1. **缺少 API Key**：`aw-cli config set api_key YOUR_KEY` 或设置环境变量 `AIWEN_API_KEY`
2. **IPv6 传入 IPv4-only 命令**：`whois`、`asn`、`host`、`risk`、`identity`、`industry` 仅支持 IPv4
3. **网络超时**：`--timeout 30s` 或 `aw-cli config set timeout 30s`
4. **配置文件**：默认路径 `~/.aw-cli/config.json`，可通过 `--config` 覆盖

## 规则总结

1. **按需查询，不过度获取。** 每个 CLI 调用都计费，只查用户真正需要的数据。
2. **不猜测结果。** 始终调用 CLI，不编造输出。
3. **多维度查询是合理的。** 用户明确需要多个维度时可以调用多个命令。
4. **仅 IPv4 命令**（`whois`、`asn`、`host`、`risk`、`identity`、`industry`）在 IPv6 上会报错——调用前提醒用户。
5. **批量查询用 `batch`。** 多个 IP 不要循环调用，用 `batch` 命令。
6. **不确定就问。** 意图不明确时，先问用户需要哪个维度。
