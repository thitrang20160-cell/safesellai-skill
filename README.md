# SafeSellAI 跨境侵权自查 Agent Skills（专利 / 商标 / TRO / Listing / 店铺体检）

面向 **亚马逊（Amazon）、TikTok Shop、Walmart、独立站** 卖家的开源 AI Agent 技能套装，直连 [SafeSellAI 远程 MCP 引擎](https://github.com/thitrang20160-cell/safesellai-mcp)（`https://safesellai.com/mcp`），覆盖 **2.28 亿+ 官方知识产权与涉诉数据底座**（1.73 亿+ 全球 107 国专利 · 2,216 万+ USCO 版权 · 883 万+ USPTO 商标 · 23,000+ 联邦 TRO 涉诉档案）。

*Open-source Agent Skills suite (`SKILL.md`) for Amazon, TikTok Shop, Walmart & DTC sellers — visual design patent screening & 1:1 drawing comparison, USCO image copyright checks, USPTO trademark & federal TRO litigation screening, pre-listing compliance rewrites, and store IP audits.*

**[免费试用](https://safesellai.com/freeAI/) · [正式工作台](https://safesellai.com/app/) · [MCP 接入指南](https://safesellai.com/mcp-connect.html) · [安装浏览器插件](https://safesellai.com/install)**

---

## 包含的 5 套模块化技能（`v1.2.7`）

| 技能展示名 | 目录路径 | 核心能力 |
| --- | --- | --- |
| **跨境侵权自查助手-SafeSellAI** | [`skills/safesellai-mcp-connect`](skills/safesellai-mcp-connect/SKILL.md) | 一站式入口：免 Key 免费初筛、OAuth/API Key 接入、500S 算力核验与全维度合规调度 |
| **以图查外观专利与版权-SafeSellAI** | [`skills/safesellai-patent-copyright`](skills/safesellai-patent-copyright/SKILL.md) | 以图搜美欧日等全球外观专利 + 1:1 附图深度比对、发明 Claim 1 FTO 初筛与 USCO 图片版权排查 |
| **商标与TRO侵权查询-SafeSellAI** | [`skills/safesellai-trademark-tro`](skills/safesellai-trademark-tro/SKILL.md) | 883 万+ USPTO 商标与 2.3 万+ TRO 涉诉案件排查、批量标题/品牌词扫描与白名单维护 |
| **亚马逊Listing防侵权优化-SafeSellAI** | [`skills/safesellai-listing-review`](skills/safesellai-listing-review/SKILL.md) | Amazon/Walmart/TikTok 商品链接、ASIN 或文案上架前多维合规评分、高危词改写与复查闭环 |
| **跨境店铺侵权体检与监控-SafeSellAI** | [`skills/safesellai-store-operations`](skills/safesellai-store-operations/SKILL.md) | 已绑定跨境店铺全店侵权体检、定期巡检、绩效风险预警监控与报表查询 |

> 根目录 [`SKILL.md`](SKILL.md) 保留完整总览入口，兼容单 Skill 加载客户端。

---

## 快速安装与使用

### 1. 连接 SafeSellAI 远程 MCP（免安装）

```bash
# Claude Code
claude mcp add --transport http safesellai https://safesellai.com/mcp

# Codex CLI
codex mcp add safesellai --url https://safesellai.com/mcp
```

### 2. 安装 Agent Skills（Claude Code / Cursor / Codex / OpenClaw）

```bash
# 克隆并拷贝所需技能目录到客户端 skills 目录（例如 ~/.agents/skills/ 或 ~/.claude/skills/）
git clone https://github.com/thitrang20160-cell/safesellai-skill.git
```

在 **WorkBuddy**、**豆包**、**ClawHub / OpenClaw** 中搜索 `SafeSellAI` 或「跨境侵权自查」即可直接启用。

### 3. 典型对话示例

> 帮我用 SafeSellAI 检查这批准备上架亚马逊的标题和商品图：先查商标词和 TRO 风险，再对主图做外观专利 1:1 附图比对与图片版权核查，标出命中、未命中和待复核项。

> 帮我检查这个亚马逊 Listing 的侵权与平台合规风险，定位高危词并给出一版合规改写后的标题和五点。

---

## 开发者参考手册

| 手册 | 内容 |
| --- | --- |
| [网页商品排查](references/workbench.md) | 商标、Listing、批量链接、专利、版权、TRO、图形标和平台合规 |
| [店铺体检与插件](references/store-plugin.md) | 绑定授权、报告与导出、店铺告警、选品归档、插件排错 |
| [MCP 接入](references/mcp.md) | 匿名与带 Key 配置、工具发现、任务与文件调用 |
| [REST 与 AI 小安](references/api-xiaoan.md) | 公开 API、AI 小安、账号用量、申诉服务 |
| 开发者附件 | [MCP 工具参数](references/mcp-tools.json) · [REST OpenAPI](references/rest-openapi.json) · [MCP 连通脚本](scripts/mcp-smoke.py) |

> 检索结果用于提供可复核风险线索，不构成正式法律意见。

由 **SafeSell AI（泽远跨境AI团队 · 中山万木生光人工智能科技有限公司）** 维护。文档与示例采用 [MIT 许可](LICENSE)。
