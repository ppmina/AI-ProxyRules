# ProxyRules

发布适用于 Surge 等 `DOMAIN-SET` 匹配引擎的代理分流域名列表，涵盖 AI 服务（聚合与单提供方）及独立分流服务（如 Netflix）。

构建产物发布至 `release` 分支（供 `raw.githubusercontent.com` 和 `jsDelivr` 直接引用），并同步上传至 GitHub Releases 作为可下载附件。

## DOMAIN-SET 说明

- 每行一个域名，纯文本格式，匹配时不触发本地 DNS 解析
- 以 `.` 开头的行会匹配该域名本身及其所有子域名
- 构建阶段会去重并按域族折叠合并（如 `.openai.com`、`.anthropic.com`、`.claude.ai`、`.cursor.sh`、`.gemini.google.com` 等）
- `ai.txt` 仅聚合 AI 提供方域名，独立服务（如 `netflix.txt`）单独发布、不合入 `ai.txt`

## 在线地址（URL）

> 发布分支为 `release`，可通过 `raw.githubusercontent.com` 或 `jsDelivr` 直接引用。

### AI 聚合与单提供方

| 文件 | 说明 | Raw / jsDelivr 地址 |
| :--- | :--- | :--- |
| `ai.txt` | AI 聚合列表（`anthropic` + `cursor` + `gemini` + `openai`） | `https://raw.githubusercontent.com/ppmina/ProxyRules/release/ai.txt`<br>`https://cdn.jsdelivr.net/gh/ppmina/ProxyRules@release/ai.txt` |
| `anthropic.txt` | Anthropic / Claude | `https://raw.githubusercontent.com/ppmina/ProxyRules/release/anthropic.txt`<br>`https://cdn.jsdelivr.net/gh/ppmina/ProxyRules@release/anthropic.txt` |
| `cursor.txt` | Cursor | `https://raw.githubusercontent.com/ppmina/ProxyRules/release/cursor.txt`<br>`https://cdn.jsdelivr.net/gh/ppmina/ProxyRules@release/cursor.txt` |
| `gemini.txt` | Google Gemini / AI Studio / Antigravity / NotebookLM / Labs | `https://raw.githubusercontent.com/ppmina/ProxyRules/release/gemini.txt`<br>`https://cdn.jsdelivr.net/gh/ppmina/ProxyRules@release/gemini.txt` |
| `openai.txt` | OpenAI / ChatGPT | `https://raw.githubusercontent.com/ppmina/ProxyRules/release/openai.txt`<br>`https://cdn.jsdelivr.net/gh/ppmina/ProxyRules@release/openai.txt` |

### 独立服务

| 文件 | 说明 | Raw / jsDelivr 地址 |
| :--- | :--- | :--- |
| `netflix.txt` | Netflix（源自 `v2fly/domain-list-community`，不含无关云厂商域） | `https://raw.githubusercontent.com/ppmina/ProxyRules/release/netflix.txt`<br>`https://cdn.jsdelivr.net/gh/ppmina/ProxyRules@release/netflix.txt` |

## Surge 配置示例

```ini
[Rule]
DOMAIN-SET,https://raw.githubusercontent.com/ppmina/ProxyRules/release/ai.txt,AI,extended-matching
DOMAIN-SET,https://raw.githubusercontent.com/ppmina/ProxyRules/release/netflix.txt,Netflix,extended-matching
```

## GitHub Releases

- 每次发布均创建带时间戳标签的 GitHub Release（`publish-YYYYMMDDHHMMSS`），附带全部构建生成的 `.txt` 文件
- 发布完成后会自动刷新 `jsDelivr` CDN 缓存
