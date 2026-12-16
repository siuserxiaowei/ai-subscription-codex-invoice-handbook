# AI Subscription, Codex CLI 0.172 & Compliance Handbook (2026)

[![Last Verified](https://img.shields.io/badge/Last%20Verified-2026--12--16-0f766e?style=flat-square)](#)
[![Sister Repo](https://img.shields.io/badge/Safety%20Checklist-chatgpt--daichong--safety--checklist-1d4ed8?style=flat-square)](https://github.com/siuserxiaowei/chatgpt-daichong-safety-checklist)
[![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=flat-square)](./LICENSE)

> **2026 AI 订阅档位、OpenAI Skydive（GPT-6.1 Terra）桌面控屏实战、Codex CLI 配置模板、国内企业数电普票/专票「三流合一」年底封账报销图文开源速查手册**  
> Practical engineering & finance reference for ChatGPT Plus/Pro (100/200/500), Codex CLI 0.172, Gemini Pro/Ultra, Claude tiers, China B2B VAT invoicing, and HK/MO/TW payment troubleshooting.
>
> 🔗 **安全核验姊妹仓库**：如需买前渠道红黑榜、临时 Session JSON 离线自检脚本（零联网 Python）、30 秒到账验收与退款边界模板，请移步 **[`siuserxiaowei/chatgpt-daichong-safety-checklist`](https://github.com/siuserxiaowei/chatgpt-daichong-safety-checklist)**。

---

## 📂 2026-12 研发团队排障与采购专题（articles/）

研发团队可从下列专题查找故障处理步骤、席位配比与付款前的开票清单。

1. **[Cursor / Claude Code 无国内发票怎么办？2026 研发团队 Codex Persistent 持续模式配额与国内增值税专票集中采购方案](./articles/cursor-claude-code-codex-persistent-enterprise-fapiao-2026.md)**  
   拆解 GPT-6.3 Astra + Codex Persistent 持续模式（桌面端 `∞` 开关与 CLI）在 12-14 Chat/Work 合并后的共享周配额扣减机制、无人值守仓库 `config.toml` 安全护栏、研发岗位分级配席位（Plus / 5x 对齐 Pro 100 / 20x 对齐 Pro 200）及国内企业对公转账与增值税专票三流合一方案。
2. **[ChatGPT Skydive 与 dot 邮箱企业合规采购指南：Fastest 9.26倍算力折算、GPT-6.1 Terra 防注入、邮件 CC 防泄密与国内开票](./articles/chatgpt-skydive-mac-enterprise-pro-business-quota-2026.md)**  
   实测 macOS 26 版 Skydive 周配额与 `Fastest` 9.26 倍算力折算、GPT-6.1 Terra 防提示词注入基线、ChatGPT 专属邮箱（dot）转发供应商报价单时的 `CC` 抄送泄密防范（企业邮件 DLP 6 项核查清单），以及 Business 席位混配对比个人 Pro 的国内企业开票采购核算。
3. **[Mac 上的 ChatGPT Skydive 反复要权限、连上又断，IT 怎么查？](./articles/chatgpt-skydive-mac-tcc-tun-it-checklist-2026.md)**
   从侧栏、录屏权限和网络症状入手，附只读的应用包核对命令、TUN 分流排查表、脱敏工单及飞书、WPS、金蝶试点验收清单。

- **最新配套线上深度文与财务核验入口**：
  - [Codex Persistent 持续模式（GPT-6.3 Astra）配额消耗与企业 Pro 集采指南](https://payforgpt.com/blog/codex-persistent-mode-gpt-6-3-astra-quota-drain-enterprise-pro-procurement-2026) · [Cursor / Claude Code 无国内发票转企业集中采购方案](https://payforgpt.com/blog/cursor-claude-code-no-china-fapiao-enterprise-codex-claude-max-procurement-2026)
  - [ChatGPT dot 专属邮箱转发邮件与 CC 抄送泄密风险：企业 DLP 合规指南](https://payforgpt.com/blog/chatgpt-dot-email-forwarding-cc-leak-risk-enterprise-dlp-compliance-2026) · [国内企业采购 ChatGPT 数电发票 vs 英文 Receipt 三流合一审计核验](https://payforgpt.com/blog/china-chatgpt-daichong-vat-invoice-vs-english-receipt-three-flow-audit-2026)
  - [企业对公采购专区（payforgpt.com/qiye-caigou）](https://payforgpt.com/qiye-caigou) · [国内数电样票与开票规则（payforgpt.com/invoices）](https://payforgpt.com/invoices) · [Codex 研发档位说明（payforgpt.com/codex）](https://payforgpt.com/codex) · [Codex ROI 计算器](https://payforgpt.com/tools/codex-pro-roi-calculator)
  - [静态核验专题页：2026 国内企业采购 ChatGPT / Codex / Gemini 对公转账、数电普票与增值税专票三流合一核验指南](https://siuserxiaowei.github.io/china-enterprise-chatgpt-vat-invoice-procurement-2026/)

---

## 目录 / Table of Contents

| 模块 / Module | 文件路径 / File | 适用人群 / Audience |
|---|---|---|
| **0. 2026-12 研发团队排障与采购专题** | [Skydive Mac 权限与断线](./articles/chatgpt-skydive-mac-tcc-tun-it-checklist-2026.md) · [`Codex Persistent 企采方案`](./articles/cursor-claude-code-codex-persistent-enterprise-fapiao-2026.md) · [`Skydive & dot 邮箱合规采购`](./articles/chatgpt-skydive-mac-enterprise-pro-business-quota-2026.md) | CTO、研发总监、IT 采购、CISO、财务负责人 |
| **1. 2026 主流 AI 订阅档位速查** | 本页 [Tier Matrix](#1-2026-主流-ai-订阅档位与配额速查--tier-matrix) | 个人开发者、团队负责人、采购 |
| **2. Codex CLI 0.172.0 配置模板** | [`codex-cli-0.172/config.example.toml`](./codex-cli-0.172/config.example.toml) | 终端重度开发、MCP 多工具挂载、研发团队控权 |
| **3. 高校课题组、实验室算力/Token 与年底经费报销专题（2026-12）** | [`Token 报销三步法`](./guides/university-llm-token-api-reimbursement-2026.md) · [`Cursor/Claude Code 报销`](./guides/cursor-claude-code-lab-invoice-2026.md) · [`年底经费与 764 号文`](./guides/year-end-research-grant-nsfc-764-compliance-2026.md) · [`实验室席位 vs API 选型`](./guides/university-lab-gpt-gemini-claude-procurement-matrix-2026.md) | 高校 PI、实验室主任、科研秘书、硕博研究生 |
| **4. 国内企业/高校增值税专票三流合一核对清单** | [`guides/china-b2b-vat-invoice-checklist.md`](./guides/china-b2b-vat-invoice-checklist.md) | 财务、行政采购、研发主管、高校课题组 |
| **5. 港澳台信用卡拒付与替代路径排障表** | [`guides/hk-mo-tw-payment-troubleshooting.md`](./guides/hk-mo-tw-payment-troubleshooting.md) | 香港、澳门、台湾个人与跨境团队用户 |
| **6. 免费在线自检与算账工具索引** | 本页 [Diagnostic Tools](#3-免费在线自检与算账工具--free-diagnostic-tools) | 排障、财务比价、环境检测 |

---

## 1. 2026 主流 AI 订阅档位与配额速查 / Tier Matrix

> 以下按 2026 年 12 月各厂商公开档位与高频工程/办公场景整理；具体额度窗口与地区含税价请以官方结账页或最新公告为准。

### 1.1 OpenAI (ChatGPT & Codex CLI)

| 官方档位 | 官方标价 (USD) | 核心能力与 Codex 定位 | 典型适用场景 |
|---|---:|---|---|
| **ChatGPT Plus** | $20 / 月 | 日常多模态对话、主流推理模型、入门级 Codex CLI 共享订阅额度 | 个人轻中度日常辅助、每天 1–2 小时代码审查/脚本编写 |
| **ChatGPT Pro 100** *(社区常称 5x / Pro 10x)* | $100 / 月 | 高频推理与显著放大的 Codex 连续任务额度，降低大仓库重构撞限频次 | 每天半天以上重度终端编码、多文件重构与自动化测试 |
| **ChatGPT Pro 200** *(社区常称 20x)* | $200 / 月 | 面向全天候重度推理、多代理并行与高频 Codex CLI 会话（含每期 $200 API Credits） | 全职工程主力、团队研发核心席位、大仓持续迭代 |
| **ChatGPT Pro 500** *(官方顶配旗舰)* | $500 / 月 | 最高包含用量与完整 Ultrafast 极速模式（含每期 $500 API Credits） | 极重度多任务代理并行、科研/工程高吞吐工作流 |

![Plus / Pro 10x (Pro 100) / Pro 200 / Pro 500 四档权益与价差阶梯](./assets/01-pro-10x-200-500-ladder.png)

![不花冤枉钱：5 道自测题精准锁定 Plus / Pro 100 / 200 / 500](./assets/02-pro-5question-decision-tree.png)

### 1.2 Google (Gemini & Antigravity)

| 官方档位 | 官方标价 (USD) | 核心能力与边界 | 典型适用场景 |
|---|---:|---|---|
| **Gemini Pro (Google AI Pro)** | $19.99 / 月 | 长上下文代码/文档理解、Google 生态联动（Workspace/Drive）、2TB 存储 | 全仓库长上下文阅读、多模态文档分析、性价比主力；详见 [Gemini Pro 专题与原号/成品号边界参考](https://payforgpt.com/gemini-pro) |
| **Google AI Ultra** | $249.99 / 月 *(官方常含首月/季度优惠)* | 最高优先级长上下文与重度代理/视频生成额度 | 重度多模态创作、超高吞吐实验与专业工作流 |

### 1.3 Anthropic (Claude)

| 官方档位 | 官方标价 (USD) | 核心能力与风控提醒 | 典型适用场景 |
|---|---:|---|---|
| **Claude Pro** | $20 / 月 | Claude Code / Web 日常编码与长文写作 | 个人开发者、日常重构与文档撰写 |
| **Claude Max (5x / 20x)** | $100 / $200 / 月 | 5 倍与 20 倍高频会话窗口，适配连续 Claude Code 长任务 | 重度编码团队（注意保持登录节点与支付信息稳定，避免多地频繁跳 IP 触发风控） |

---

## 2. Codex CLI 0.172.0 核心工程变更摘要

OpenAI 于 2026 年 11 月 24 日发布的 **Codex CLI 0.172.0** 聚焦终端启动速度、多 MCP 治理与团队权限细化：

1. **stdio MCP 延迟启动（Lazy-start）**：已缓存工具清单的可选 stdio MCP 服务器默认延后至首次调用工具时再拉起，冷启动时间与闲置内存占用明显下降。
2. **工具级审批审阅人（Tool-level Approval Reviewer）**：支持在 `config.toml` 中按单个 MCP 服务器或高危工具粒度配置审批策略与审阅规则，避免「全放行」或「每步都弹窗」两个极端。
3. **斜杠命令 Tab 补全与线程链接（Thread Links）**：如输入 `/mcp lo` 按 `Tab` 自动补全为 `/mcp login`；Command Center 支持 `Shift+Up/Down` 快速切换任务组，并可直接从历史记录打开嵌套子代理会话。
4. **`codex exec resume` 路径与沙箱保持修复**：修复了跨系统远程开发或断点续跑时丢失工作目录、可写路径与沙箱策略的问题。
5. **流式限额报错直出与 GPT-6.2 文档迁移**：额度触顶时直接流式指出触发的 spend limit 类型；内置 `openai-docs` 技能同步适配 GPT-6.2（Astra / Sol），Code Mode 全面切至 gRPC（旧 `code_mode_host_grpc` 废弃项应清理）。

直接可用的配置模板见：[`codex-cli-0.172/config.example.toml`](./codex-cli-0.172/config.example.toml)

---

## 3. 免费在线自检与算账工具 / Free Diagnostic Tools

![遇到 ChatGPT 降智 / 验证循环？30 秒免费自检 + 5 步恢复路线图](./assets/06-ip-check-5step-recovery.png)

![为什么「标价低但无票」反而更贵？可报销用户净成本对比图](./assets/03-plus-invoice-net-cost.png)

以下整理了开源社区与日常排障中高频使用的纯本地 / 免登录免费在线核验工具（引用自 [PayForGPT](https://payforgpt.com) 工具箱）：

- **ChatGPT 降智 / PoW 难度检测**：[payforgpt.com/tools/jiangzhi-check](https://payforgpt.com/tools/jiangzhi-check)  
  简/繁双语，纯本地运行零上传，用于判断当前节点是否触发高 PoW 难度导致模型隐性降智或长输出截断。
- **Codex 海外手机接码自检与 giffgaff 保号日历**：[payforgpt.com/tools/codex-phone-check](https://payforgpt.com/tools/codex-phone-check)  
  排查 VoIP 虚拟号段拒收、IP 与号段冲突，支持本地导出 `.ics` 180 天保号提醒日历。
- **AI 访问与官网结账 6 维环境自检**：[payforgpt.com/tools/env-check](https://payforgpt.com/tools/env-check)  
  在绑卡或发起支付前核查浏览器环境、代理出口、地区一致性与常见拦截因子。
- **跨境直付 vs 国内合规开票税后净成本对比计算器**：[payforgpt.com/tools/cross-border-tax-compare](https://payforgpt.com/tools/cross-border-tax-compare)  
  面向一般纳税人（进项抵扣）、高新技术企业（100% 研发加计扣除）、小规模纳税人及高校课题组，自动对比海外美元扣款无国内发票 vs 国内增值税专票/数电普票的实际税后净成本。
- **Codex / Antigravity / Claude 额度重置倒计时与 PST 时区换算**：[payforgpt.com/tools/quota-reset-tracker](https://payforgpt.com/tools/quota-reset-tracker)  
  实时查看 Codex、Antigravity 与 Claude 订阅的滚动/周度额度重置倒计时与北京时间换算。
- **Codex 与双模型订阅 ROI 计算器**：[payforgpt.com/tools/codex-pro-roi-calculator](https://payforgpt.com/tools/codex-pro-roi-calculator)  
  结合日常代码任务频次与团队席位数，测算 Plus / Pro 5x / Pro 20x 与双模型混用的投入产出比。
- **AI 订阅 KYC 与封号风险自查**：[payforgpt.com/tools/kyc-ban-risk-check](https://payforgpt.com/tools/kyc-ban-risk-check)  
  排查 Claude、ChatGPT、Gemini 的地区政策、支付卡片与网络环境风控因子。
- **境外 AI 订阅付款失败排查与多币种预算**：[payforgpt.com/tools/payment-decline-check](https://payforgpt.com/tools/payment-decline-check)  
  定位港/澳/台及跨境卡拒付原因，同步换算多币种实际扣款成本。
- **ChatGPT Session JSON 本机安全检查**：[payforgpt.com/tools/session-inspector](https://payforgpt.com/tools/session-inspector)  
  纯浏览器本地解析检查临时 Session 字段与过期时间，零上传不留存。
- **高校与企业分散采购三方比价单 / 履约验收单生成器**：[payforgpt.com/tools/procurement-bid-acceptance-generator](https://payforgpt.com/tools/procurement-bid-acceptance-generator)  
  免登录按高校计财处与科研采购内控规范，一键生成三方比价记录与技术服务履约验收单 PDF。
- **AI 发票与科研经费报销合规自检器**：[payforgpt.com/tools/invoice-reimbursement-check](https://payforgpt.com/tools/invoice-reimbursement-check)  
  付款前快速核验高校公务卡、对公转账、备注栏课题号、税收分类编码及退单红线。

---

## 4. 延伸专题文档索引 / Reference Guides

### 4.1 高校课题组、实验室算力/Token 与年底经费报销专题（2026-12）

![高校科研经费买 Token / AI 订阅：双线分流与四流合一审计闭环](./assets/07-uni-token-reimbursement-flow.png)

面向高校课题组（计算机 / 生信 / 材料 AI4S / 医学 / 经管社科）采购 GPT、Gemini、Claude 独立交互席位与实验批处理 API 算力池，以及 12 月计财处年终封账与国自然 764 号文合规审计的 4 篇深度图文速查手册：

1. **[买大模型 Token 可以报销吗？2026 高校科研经费 Token 报销三步法、增值税科目与消耗明细审计指南](./guides/university-llm-token-api-reimbursement-2026.md)**  
   详解金税四期 `*信息技术服务*算力服务 / 技术服务费` 税收编码与高校业务费入账科目映射、审计级 `Token消耗明细` CSV 字段规范，附可直接复制的《采购必要性说明》与《履约验收单》模板。
2. **[Cursor 与 Claude Code 怎么开发票报销？2026 高校课题组 AI 编程订阅 vs API 接入 3 种方案对比](./guides/cursor-claude-code-lab-invoice-2026.md)**  
   横评海外外币卡 Stripe 英文账单、独立订阅席位与科研 API 网关三种路径的高校计财处过审率，提供 Claude Code / Codex CLI 接入 [TokenSell](https://tokensell.store) 的最小配置与多学生限额子 Key 防跑飞规范。
3. **[2026 年底科研经费花不完会被收回吗？国自然 764 号文红线、经费清零边界与 AI 合规预存指南](./guides/year-end-research-grant-nsfc-764-compliance-2026.md)**  
   拆解高校 6 类经费年底清零 vs 跨年滚存边界、国家自然科学基金委《项目资金违规行为清单》（国科金发诚〔2026〕764 号）3 条高压红线及 12 月封账 72 小时冲刺排期表。
4. **[高校实验室采购 GPT、Gemini 与 Claude 选订阅席位还是 API？2026 课题组选型总表与对公流程](./guides/university-lab-gpt-gemini-claude-procurement-matrix-2026.md)**  
   提供 5 大跨学科课题组「核心独立交互席位 + 公共限额 API 池」预算配比矩阵、高校分散采购三方比价材料清单与立项说明模板。

- **高校双线合规通道速查**：
  - **1–4 席个人/硕博/导师订阅**可查看 [PayForGPT 开票说明](https://payforgpt.com/invoices)。使用高校公务卡前，先联系开票专线微信 `TokenBuddy` 核对学校抬头、类目、付款账户与最终含票总价。数电普票按官网现价开具，支持 0 加点、当天开出。站内个人私账付款无法补开学校抬头。
  - **≥5 席课题组批量订阅 / 实验室统筹采购**可查看 [企业与高校对公专区](https://payforgpt.com/qiye-caigou) 及 [高校实验室专页](https://payforgpt.com/lab)。学校对公转账前，先向开票专线确认抬头、类目、付款账户、票种和最终含票总价。3% 小微企业增值税专用发票需额外开票费用/税点。
  - **代码跑实验 / 多模型评测 / CLI 按量调用**：走 [TokenSell 科研与企业 API 网关](https://tokensell.store)（技术文档：[docs.tokensell.store](https://docs.tokensell.store)，OpenAI 兼容接口统一接入 GPT / Claude / Gemini，支持学生独立限额子 Key、导出审计级 Token 消耗 CSV，对公支持国内数电普票或 **增值税专用发票**）。

### 4.2 2026-12-16 新增：OpenAI ChatGPT Skydive（GPT-6.1 Terra）8 篇全景实战与年底财务封账 8 篇企采矩阵

- **OpenAI ChatGPT Skydive（macOS 26 实时控屏）选型、额度算账、安全护栏与桌面工作流**：
  - [ChatGPT Skydive Mac 上手指南：系统要求、辅助权限授权与基础操作](https://payforgpt.com/blog/chatgpt-skydive-mac-guide)
  - [ChatGPT Skydive 额度掉得太快？Pro 100/200/500 每周时长、Fastest 9 倍消耗与省配额实战指南](https://payforgpt.com/blog/chatgpt-skydive-quota-drain-pro-100-200-500-fastest-credits-guide-2026)
  - [买 ChatGPT Business 为什么没有 Skydive？Standard 与 Premium（$125）席位混配、对比个人 Pro 及国内企业开票指南](https://payforgpt.com/blog/chatgpt-business-premium-vs-pro-skydive-seat-mixing-china-invoice-2026)
  - [ChatGPT Skydive 看网页邮件会被提示词注入吗？GPT-6.1 Terra 双层安全栈、防误触与 Custom Instructions 模板](https://payforgpt.com/blog/chatgpt-skydive-gpt-6-1-terra-prompt-injection-safety-custom-instructions-2026)
  - [ChatGPT Skydive 四大桌面工作流实战：Excel 年底财务对账、PPT/Figma 画圈改稿与终端排错指令手册](https://payforgpt.com/blog/chatgpt-skydive-mac-workflows-excel-figma-terminal-browser-playbook-2026)
  - [OpenAI Skydive、旧版 Computer Use、ChatGPT Dots 与 Codex 持久模式差在哪？2026 桌面 Agent 选型指南](https://payforgpt.com/blog/chatgpt-skydive-vs-computer-use-dots-claude-desktop-2026)
  - [ChatGPT Skydive 支持 Windows 吗？macOS 26 门槛、欧英区限制与 50% 额度暂停排障指南](https://payforgpt.com/blog/chatgpt-skydive-windows-macos26-eea-50-percent-pause-fix-2026)
  - [企业与高校实验室敢开 ChatGPT Skydive 看屏幕吗？零音视频留存边界、防误发红线与合规开票采购指南](https://payforgpt.com/blog/enterprise-lab-chatgpt-skydive-screen-privacy-invoice-guide-2026)
- **国内企业 12 月底财务封账、金蝶/用友入账与多席位对公专票集采专栏**：
  - [公司财务 12 月 20/25 日封账停报怎么办？年底对公打款、锁当年数电票与 2027 分批开通实操](https://payforgpt.com/blog/company-december-20-25-financial-closing-ai-prepayment-invoice-2026)
  - [企业采购 ChatGPT / Codex / Gemini 财务怎么入账？技术服务费、预付账款会计分录与年底封账准则](https://payforgpt.com/blog/enterprise-ai-subscription-kingdee-yonyou-accounting-entries-amortization-2026)
  - [年底封账员工买 ChatGPT / Cursor 只有英文 Invoice 报销被驳回怎么办？转企业对公集中采购方案](https://payforgpt.com/blog/year-end-closing-english-invoice-rejected-corporate-procurement-switch-2026)
  - [国企、央企与上市公司采购 ChatGPT 怎么过内控审计？三方比价单与项目验收单实操](https://payforgpt.com/blog/soe-listed-company-chatgpt-procurement-internal-control-three-quotes-acceptance-2026)
  - [企业研发团队批量采购 ChatGPT Pro 200 / Pro 500 怎么开增值税专票？席位配比与进项抵扣算账](https://payforgpt.com/blog/enterprise-rd-chatgpt-pro-200-pro-500-bulk-procurement-special-vat-invoice-2026)
  - [公司买 Cursor / Claude Code 没法对公转账开国内发票？研发团队 AI 编程订阅集中采购方案](https://payforgpt.com/blog/cursor-claude-code-no-china-fapiao-enterprise-codex-claude-max-procurement-2026)
  - [外贸、出海与设计团队企业采购 Google AI Ultra / Gemini Pro 怎么开国内发票？对比 Workspace 代理门槛](https://payforgpt.com/blog/foreign-trade-design-google-ai-ultra-gemini-pro-enterprise-fapiao-vs-workspace-2026)
  - [高企与科技型中小企业采购 ChatGPT / Codex 能计入研发费用加计扣除吗？税务备查资料清单](https://payforgpt.com/blog/tech-sme-high-tech-rd-super-deduction-ai-subscription-invoice-archive-2026)

### 4.3 2026-12 旗舰 CLI / 平台更新与模型对比

- **2026-12 旗舰 CLI / 平台更新与风控实测**：
  - [Codex CLI 0.174 升级了什么？终端直连 Cloud、/status 查额度与双栏工作台指南](https://payforgpt.com/blog/codex-cli-0-174-cloud-chat-status-quota-guide-2026)
  - [12 月 11 日 Custom GPTs 与旧版语音下线怎么办？迁 Plugins 避坑与 GPT-Live 指南](https://payforgpt.com/blog/chatgpt-december-11-custom-gpts-voice-retirement-migration-2026)
  - [Antigravity 违规会封 Gmail 主号吗？12 月风控新规、Argon 下架与低额度预警指南](https://payforgpt.com/blog/antigravity-december-2026-terms-argon-removed-quota-guide)
  - [Claude Code 12 月新功能怎么用？Web MCP、Git 插件直装与 Pro/Max 额度对比](https://payforgpt.com/blog/ai-coding-cli-mcp-web-git-plugins-max-quota-guide-2026)
  - [海外 AI 封号潮与 Persona KYC 怎么应对？虚拟卡/土区风控与订阅迁移对比指南](https://payforgpt.com/blog/ai-kyc-ban-virtual-card-migration-2026)
- **2026-12 旗舰模型横向对比与选型**：
  - [GPT-6.2 Astra/Sol 与 Claude Fable 5.2/Opus 5.5 怎么选？写代码与防封对比](https://payforgpt.com/blog/gpt-6-2-astra-sol-vs-claude-fable-5-2-opus-5-5-guide-2026)
  - [GPT-6.2 Astra/Sol 与 Gemini 4 Neon/Carbon 怎么选？榜单实测与订阅决策指南](https://payforgpt.com/blog/gpt-6-2-astra-sol-vs-gemini-4-neon-carbon-guide-2026)
  - [GPT-6.2 Astra 与 DeepSeek V4.1 Flash 怎么选？免费版够用吗与高频工作对比](https://payforgpt.com/blog/gpt-6-2-astra-vs-deepseek-v4-1-flash-free-enough-2026)
  - [ChatGPT Plus vs Pro 档位对比](https://payforgpt.com/compare/chatgpt-plus-vs-pro-tiers) · [Codex vs Cursor 工程对比](https://payforgpt.com/compare/codex-vs-cursor) · [ChatGPT Plus vs Claude Pro 对比](https://payforgpt.com/compare/chatgpt-plus-vs-claude-pro)

### 4.3 企业开票、安全核验与港澳台专题

```mermaid
flowchart LR
    A["明确采购主体与席位数"] --> B{"1–4 席公务卡/零星 vs ≥5 席企业/实验室？"}
    B -- "1–4 席公务卡/单位报销" --> C["付款前联 TokenBuddy 核含票总价 → 付款 → 数电普票"]
    B -- "≥5 席企业/实验室" --> D["联 TokenBuddy 核含票总价 → 签合同对公转账 → 增值税专票/普票"]
    C --> E["30 秒官方到账核验 + 退出所有设备"]
    D --> E
```

- **买前安全核验、Session 离线自检脚本与可下载验收单模板（姊妹仓）**：
  - GitHub 旗舰手册：[siuserxiaowei/chatgpt-daichong-safety-checklist](https://github.com/siuserxiaowei/chatgpt-daichong-safety-checklist)
  - 信任与售后中心：[payforgpt.com/trust/safe](https://payforgpt.com/trust/safe) · [payforgpt.com/trust/session](https://payforgpt.com/trust/session) · [payforgpt.com/trust/verify](https://payforgpt.com/trust/verify)

- **国内企业批量采购、对公转账与增值税专票规范**：  
  - 本仓库检查清单：[`guides/china-b2b-vat-invoice-checklist.md`](./guides/china-b2b-vat-invoice-checklist.md)  
  - 线上完整流程与合同模板说明：[ChatGPT 充值与 Codex 充值实时入口](https://payforgpt.com/) · [ChatGPT 国内开票（数电普票 / 增值税专票）](https://payforgpt.com/invoices) · [企业对公采购专区](https://payforgpt.com/qiye-caigou) · [关于 PayForGPT](https://payforgpt.com/about)
  - 12 月新上线实务：[个人垫付不能补开单位票合规指南](https://payforgpt.com/ai-subscriptions/chatgpt-personal-advance-reissue-domestic-vat-invoice-guide) · [2027 Q1 企业 AI 年度预算立项模板](https://payforgpt.com/ai-subscriptions/2027-q1-enterprise-ai-budget-proposal-template-guide)
- **香港 / 澳门 / 台湾订阅支付排障与跨区避坑**：  
  - 本仓库排障表：[`guides/hk-mo-tw-payment-troubleshooting.md`](./guides/hk-mo-tw-payment-troubleshooting.md)  
  - 香港地区 ChatGPT Plus 付款路径与实测参考（繁體中文）：[payforgpt.com/zh-hant/region/hong-kong-chatgpt-plus-payment](https://payforgpt.com/zh-hant/region/hong-kong-chatgpt-plus-payment)
- **Codex / OpenAI / Claude 海外实体手机号验证与长期保号工具（独立第三方参考）**：  
  - [Codex 手机短信验证排查指南](https://getgiffgaff.com/guides/codex-phone-verification/) · [G2 已开通含余额英国实体卡](https://getgiffgaff.com/shop/giffgaff-g2/) · [无外币卡 G0 白卡 + £10 充值券套装](https://getgiffgaff.com/shop/giffgaff-g0-voucher-combo/) · [11 款免登录保号日历与 APN 浏览器工具](https://getgiffgaff.com/tools/)
- **Gemini Pro / Ultra 选型与账号边界**：  
  - [payforgpt.com/gemini-pro](https://payforgpt.com/gemini-pro)

---

### 2026-12 口径更新与延伸入口

> **PayForGPT 开票说明（2026-12-17）**
>
> 国内数电普通发票支持 0 加点、当天开出（按官网现价开票，不额外加收开票费用）。3% 小微企业增值税专用发票需额外开票费用/税点。无论开具普票或专票，均须在付款前联系开票专线确认抬头、类目、合规付款账户（对公转账或高校公务卡）与最终含票总价，站内个人私账付款无法补开单位抬头。
>
> 开票专线微信 `TokenBuddy`（胡古月） · [开票与报销说明](https://payforgpt.com/invoices) · [企业采购专页](https://payforgpt.com/qiye-caigou) · [高校科研报销中心](https://payforgpt.com/lab)

- 开通前核对服务边界、临时 Session 处理方式与售后规则：[PayForGPT 信任与安全说明](https://payforgpt.com/trust)
- Codex 额度、Plus / Pro 5x / Pro 20x 档位怎么选：[Codex 充值与档位说明](https://payforgpt.com/codex)

## 5. 贡献与免责声明 / Contributing & Disclaimer

- 欢迎通过 Issue / PR 补充最新的 CLI 配置字段变更、各地银行发卡行实测状态及财务入账实务经验。
- 本仓库所有财税与报销说明均属于通用实务参考，具体会计科目、进项抵扣与研发加计扣除口径请以贵司主管税务机关及财务制度为准。
- 采用 [MIT License](./LICENSE) 开源。
