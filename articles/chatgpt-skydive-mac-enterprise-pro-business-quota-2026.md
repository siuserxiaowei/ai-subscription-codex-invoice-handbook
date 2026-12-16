# ChatGPT Skydive 与 dot 邮箱企业合规采购指南：Fastest 9.26倍算力折算、GPT-6.1 Terra 防注入、邮件 CC 防泄密与国内开票

> **适用对象**：企业 IT 安全与合规负责人（CISO / IT Admin）、供应链与财务采购主管、跨境业务团队负责人  
> **最后核验时间**：2026-12-16  
> **关联仓库索引**：[返回 AI 订阅与合规开票总手册（README）](../README.md) · [研发团队 Codex Persistent 配额与专票集采方案](./cursor-claude-code-codex-persistent-enterprise-fapiao-2026.md)

---

## 一、Mac 版 ChatGPT Skydive 周配额底表与 Fastest 9.26 倍算力折算机制

OpenAI 于 2026 年 12 月 14 日面向 macOS 26 桌面客户端推出的实时视频流电脑操控工作台 **ChatGPT Skydive**（底层驱动模型为 **GPT-6.1 Terra**），将桌面自动化从「高延迟单帧截图轮询」推进到了实时看屏对账、跨软件填表与画圈批注协作。

但在企业实际落地中，最普遍的两大采买事故是：**第一，误购了不含 Skydive 权限的基础商业席位；第二，员工全程开启 `Fastest` 极速档导致整周配额在半天内耗尽。**

### 1.1 各档位 Skydive 准入门槛与每周满额时长折算表

| 订阅套餐 / 商业席位 | 官方月度基准价 | Skydive 权限范围 | `Default` 标准模式满额周时长 | `Fastest` 极速模式满额周时长 | 企业选型核心边界 |
|---|---:|---|---:|---:|---|
| **Plus / Business Standard** | $20–$30 / 月 | **不包含** | — | — | 仅买 Standard 席位在 macOS 侧边栏无 Skydive 入口 |
| **个人 Pro 100** | $100 / 月 | 包含（非欧英瑞区） | **约 5.0 小时 / 周** | **约 0.54 小时 / 周** | 与 Chat/Work 及 Codex 共享同一 7 天周配额池 |
| **Business Premium 席位** | $100–$125 / 月 | **全球包含**（含欧英瑞） | **约 5.0 小时 / 周** | **约 0.54 小时 / 周** | 支持与 Standard 同工作区混配，工作区数据默认不用于训练 |
| **个人 Pro 200** | $200 / 月 | 包含（非欧英瑞区） | **约 10.0 小时 / 周** | **约 1.08 小时 / 周** | 兼顾每日 1–1.5 小时跨软件控屏与主力工程推理 |
| **个人 Pro 500** | $500 / 月 | 包含（非欧英瑞区） | **约 25.0 小时 / 周** | **约 2.70 小时 / 周** | 高吞吐桌面联调顶配档位 |

### 1.2 为什么 `Fastest` 档位会产生 9.26 倍算力折算？

从 Pro 500 顶配基准测算可见：整周配额全用于 Skydive 时，`Default` 模式可持续约 **25 小时**，切入 `Fastest` 模式后仅约 **2.7 小时**（`25 ÷ 2.7 ≈ 9.26`），即 **`Fastest` 单位时间算力消耗约为 `Default` 的 9.26 倍**：

- **高帧率采样与静默扣费**：`Fastest` 显著抬升视频帧采样频率与 GPT-6.1 Terra 动作解码并发度；即使开麦静默看文档，后台依然按高倍率计费。
- **省配额操作规范**：日常 Excel 核账与网页比对固定用 `Default`，仅高频连续 UI 调试时临时切 `Fastest`，离开工位立即断开会话。完整测算详见：[ChatGPT Skydive 额度掉得太快？Pro 100/200/500 每周时长、Fastest 9 倍消耗与省配额实战指南](https://payforgpt.com/blog/chatgpt-skydive-quota-drain-pro-100-200-500-fastest-credits-guide-2026)。

---

## 二、GPT-6.1 Terra 双层安全栈与防提示词注入（Prompt Injection）企业基线

当员工授权 Skydive「屏幕录制」与「辅助功能（Accessibility）」权限以读取外部网页、供应商 PDF 合同或客户邮件时，最大的内控隐患是**间接提示词注入（Indirect Prompt Injection）**——攻击者可在网页白底白字、PDF 隐藏图层或邮件正文中埋入恶意指令（例如诱导 Agent 点击终端执行脚本、读取本地密钥或点击邮件发送按钮）。

### 2.1 GPT-6.1 Terra 双层防御与人工确认红线

虽然 **GPT-6.1 Terra** 内置「视觉/DOM 指令隔离层 + 高敏动作拦截器」双层安全栈，但企业仍须部署 **终端控屏三条安全铁律**：

1. **物理隔离凭据窗口**：启动前关闭密码管理器、网银 U 盾窗口、SSH 私钥目录与生产数据库后台，优先「单窗口共享」而非「全桌面共享」。
2. **禁止外发动作自动落槌**：在 Custom Instructions 写入硬约束——*“凡涉及点击邮件【发送】、IM 外发、ERP 审批提交、财务付款或终端删除上传命令，必须停在草稿态由人工手动点击。”*
3. **关闭个人席位采样训练**：个人 Pro 办公席位须在 `Data Controls` 关闭 `Improve the model for everyone`，且禁止在涉密画面提交带屏幕帧的反馈样本。

---

## 三、ChatGPT 专属邮箱（dot）转发供应商报价单时的 CC 抄送泄密防范

除桌面端 Skydive 外，2026 年底企业行政、采购与外贸团队高频使用的另一项特性是 **ChatGPT 专属邮箱助手（dot 邮箱工作流）**：员工将冗长的英文邮件往来或多家供应商的 Excel/PDF 报价单转发至专属 `dot` 地址，由 AI 自动汇总比价表、提取交期条款并起草议价回复。

然而在实际商务往来中，**错误使用 `CC`（抄送）而非脱敏 `Fwd`（独立转发）** 已成为企业商业机密外泄的头号重灾区：

### 3.1 三类高危邮件泄密场景拆解

- **风险一：在外部往来邮件直接 `CC` 挂载 dot 地址**：采购员回复供应商 A 时将 `dot` 邮箱填进 `CC` 栏并附带内部指令（如*“压价 12%，预算上限 48 万，对比 B 厂 43 万底价”*）——该内部底牌会**随抄送直接发进外部供应商 A 收件箱**！
- **风险二：`Reply-All`（全部回复）链路污染**：基于含 `dot` 地址与上下游抄送方的邮件串触发全部回复，易将内部核价结论反向广播给外部联系人。
- **风险三：历史邮件链夹带敏感附件**：长邮件链底部折叠的历史合同、开户行变更函或身份扫描件未裁剪即整链转发，造成敏感数据外流。

### 3.2 企业邮件 DLP（防数据泄漏）6 项核查清单

- [ ] **严禁外部邮件 `CC` / `BCC` 挂载 dot 邮箱**，仅允许清洗附件后新建邮件单独 `Fwd` 至 `dot` 地址。
- [ ] **企业邮局网关配置出站阻断（Outbound DLP）**：凡收件/抄送栏**同时含外部商业域名与 `dot` 域名**，网关直接拦截告警。
- [ ] **剥离历史引文与底价批注**：转发供应商报价单前删除底部历史议价链、内部底价与银行/身份附件。
- [ ] **强制「仅生成草稿、人工新建回复」**，禁止 AI 助手直接向外部域名发信。
- [ ] **涉密供应链与标书统一收敛至默认零训练的企业工作区**。
- [ ] **季度审计外发转发日志**，排查高频大附件异常。

针对 `dot` 邮箱的完整网关拦截正则与风控预案，请查阅：[ChatGPT dot 专属邮箱转发邮件与 CC 抄送泄密风险：企业 DLP 合规与报价单防泄密指南](https://payforgpt.com/blog/chatgpt-dot-email-forwarding-cc-leak-risk-enterprise-dlp-compliance-2026)。

---

## 四、Business 席位混配对比个人 Pro 的国内企业专票采购核算

企业在为团队配置 Skydive 与日常 AI 办公席位时，不能简单按单价拍板，而应根据**每周控屏时长需求、团队统一管控诉求与地区合规门槛**在两种架构间精准组合：

| 评估维度 | 方案 A：ChatGPT Business 工作区混配（Standard + Premium） | 方案 B：独立个人 Pro 席位集采（Pro 100 / Pro 200 / Pro 500） |
|---|---|---|
| **典型席位配比法** | 80% 常规办公岗位配 Standard + 20% 跨系统对账/运营骨干配 **Business Premium（$100–$125/月）** | 按重度岗位精准采购 **Pro 100（5h/周）**、**Pro 200（10h/周）** 或 **Pro 500（25h/周）** |
| **单席 Skydive 上限** | Business Premium 固定约 **5 小时/周（Default）** | 最高可扩展至 **10–25 小时/周（Default）**，同时拥有更高 Codex 持续编码额度 |
| **管理后台与数据默认策略** | 统一组织工作区管理、成员离职一键回收席位、工作区数据默认不用于训练 | 独立账号交付（一对一企业邮箱归属），需由企业 IT 督导关闭个人训练开关 |
| **跨区可用性** | **全球可用**（含欧洲经济区、英国、瑞士驻外分支团队） | 欧/英/瑞节点受限于个人版区域策略，适合亚太/北美标准网络环境 |
| **最佳适用团队** | 财务、采购、运营、跨境外贸及有统一后台合规审计要求的中大型企业 | 研发与数据工程核心骨干、每日需超 1 小时桌面联调 + 重度 Codex CLI 的技术小组 |

> 两种架构的盈亏平衡点与混配算账详见：[买 ChatGPT Business 为什么没有 Skydive？Standard 与 Premium（$125）席位混配、对比个人 Pro 及国内企业开票指南](https://payforgpt.com/blog/chatgpt-business-premium-vs-pro-skydive-seat-mixing-china-invoice-2026)。

### 4.1 国内企业对公转账、数电普票与增值税专票合规指引

无论选择「Business 混配」还是「个人 Pro 分级集采」，通过国内正规技术服务通道采购均可实现**国内合同 + 对公转账 + 20 位数电发票「三流合一」**。办理前须严格核对以下财务红线：

1. **商品目录价不含开票费用**：公开商品目录价均不含税票成本，开具**数电普通发票**和**增值税专用发票**均需额外开票费用。
2. **付款前必联开票专线确认含票总价**：需企业、科研机构或高校抬头发票，**须在付款前联系开票专线胡古月（微信号：`TokenBuddy`）**，确认票种、18 位税号、开票类目、对公或公务卡付款账户及最终含票总价；样票与规则见 [国内开票中心（payforgpt.com/invoices）](https://payforgpt.com/invoices) 与 [企业对公采购专区（payforgpt.com/qiye-caigou）](https://payforgpt.com/qiye-caigou)。
3. **个人私账付款无法事后补开单位抬头**：员工用个人私账直接付款无法事后补开单位或学校抬头发票。

---

## 五、macOS 26 底层 TCC 授权、国内 Mac TUN 分流与国产 ERP 画圈内控补充清单

企业在批量部署 Mac 席位时，若遇到「已勾选 ChatGPT.app 但仍提示未获屏幕录制权限」「按 `Control + Space` 输入法被劫持」「普通文本正常但 Skydive 实时流频繁断连」或「财务担心 AI 误点金蝶/用友审核过账」，请按以下 4 项工程规范逐一核查：

1. **嵌套子应用包 `com.openai.sky.dive` 独立 TCC 授权**：Skydive 实际由 `/Applications/ChatGPT.app/Contents/Resources/Skydive.app` 采集屏幕与控制指针（同时需排查是否误装不含该组件的旧分支 `ChatGPT Classic`）；若拖拽失效，需在隐私设置点 `+` 后按 `Cmd + Shift + G` 选中该嵌套 `Skydive.app`，快捷键冲突域位于 `~/Library/Preferences/com.openai.Tinysky.plist`。详见：[Skydive 屏幕录制权限死循环与输入法快捷键冲突底层修复指南](https://payforgpt.com/blog/chatgpt-skydive-mac-tcc-permissions-skydive-app-tinysky-hotkey-conflict-fix-2026)。
2. **子进程实时音视频流 TUN 接管与双屏主显示器校准**：将 `Skydive` 与 `ChatGPT` 进程通过虚拟网卡 TUN 模式固定至非 EEA/英国/瑞士低抖动合规节点，在 AdGuard 等工具中排除 OpenAI 域名的 HTTPS MITM 流解密，并将操作窗口拖回主显示器（Primary Display）消除跨屏 HiDPI 坐标偏移。详见：[国内 Mac 用 Skydive 频繁断连与双屏点偏 TUN 排障指南](https://payforgpt.com/blog/china-mac-chatgpt-skydive-proxy-tun-disconnect-multi-monitor-lag-fix-2026)。
3. **飞书、WPS、金蝶/用友「红区只画圈指路、零代点」内控 SOP**：在 ERP、网银、电子税务局与跨境卖家后台强制锁定纯视觉画框指引模式，仅在脱敏本地副本表格允许辅助核账。详见：[企业怎么用 Skydive 操作飞书、WPS 与金蝶用友？画圈内控与专票采购指南](https://payforgpt.com/blog/chatgpt-skydive-feishu-wps-kingdee-erp-draw-guide-china-enterprise-sop-2026)。
4. **Mac + Windows 混合团队按硬件与岗位分层配席位**：Mac 创意主创（Premiere / Illustrator / 快捷指令）配 Pro / Business Premium，Windows 研发岗配 Codex Persistent（GPT-6.3 Astra），Windows 运营岗配 Plus，合并单份国内合同开具数电普票或增值税专票。详见：[Skydive 剪辑设计实测 vs Windows 替代方案及混合团队采购指南](https://payforgpt.com/blog/chatgpt-skydive-premiere-illustrator-shortcuts-vs-deepseek-windows-agent-2026)。

---

## 六、相关专题与财务核验入口

- **Skydive 算力消耗实测**：[ChatGPT Skydive Pro 100/200/500 周时长与 Fastest 9.26 倍折算指南](https://payforgpt.com/blog/chatgpt-skydive-quota-drain-pro-100-200-500-fastest-credits-guide-2026)
- **Business 混配 vs 个人 Pro 核算**：[ChatGPT Business Standard/Premium 席位混配对比个人 Pro 及企业开票指南](https://payforgpt.com/blog/chatgpt-business-premium-vs-pro-skydive-seat-mixing-china-invoice-2026)
- **dot 邮箱 CC 泄密与企业 DLP**：[ChatGPT dot 邮箱转发与 CC 抄送泄密风险及企业 DLP 合规方案](https://payforgpt.com/blog/chatgpt-dot-email-forwarding-cc-leak-risk-enterprise-dlp-compliance-2026)
- **发票样票与对公核验**：[PayForGPT 国内开票中心（payforgpt.com/invoices）](https://payforgpt.com/invoices) · [2026 国内企业采购 ChatGPT 对公转账与数电专票三流合一核验静态页](https://siuserxiaowei.github.io/china-enterprise-chatgpt-vat-invoice-procurement-2026/)
