# ChatGPT Skydive 在 Mac 上反复要权限、连上又断，IT 怎么查？

**先让同事描述最后一步成功的操作。** 侧栏里找不到 Skydive、授权窗口重复弹出、能看见屏幕却很快断线，分别从账号、macOS 权限和网络查起。整个排查只用空白文档和虚构数据。先关闭消息预览、密码管理器、客户资料和真实账套。

| 现场现象 | 先做一个对照 | 下一步 |
|---|---|---|
| 侧栏没有入口 | 核对 macOS 版本、当前工作区和分配到本人的席位，更新并重开 ChatGPT | 对照 [OpenAI 的 Skydive 使用条件](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac)，暂缓修改系统权限 |
| 反复要求录屏 | 在隐私设置里找名称为 Skydive 的条目 | 对照下方的应用路径和权限清单 |
| 从侧栏能打开，按快捷键却切换了输入法 | 在 ChatGPT 的 Keyboard shortcuts 中给 Open Skydive 换一个空闲组合 | 再从同一个应用里按键复测，保留原输入法配置 |
| 文字聊天正常，Skydive 连接后冻结 | 记下开始时间、断开时间和错误文字 | 让网络管理员按时间核对实时连接 |
| 会话连贯，外接屏上指向偏移 | 将同一份测试文档移回主屏，保持缩放比例不变 | 如果只在副屏复现，记录显示器排列、分辨率和缩放比例 |

## 一次只查一个 macOS 权限

macOS 通过 TCC 管理应用对屏幕、麦克风等资源的访问。打开「系统设置 → 隐私与安全性」，按向导检查 **Skydive** 对应的项目。仅看到 ChatGPT 的开关，还不能确认 Skydive 已获授权。

1. **看屏幕**。在录屏相关项目里核对 Skydive。按系统提示退出并重新打开应用，用写有「样例 123」的测试文档确认它能否识别文字。
2. **点击和输入**。只有业务允许代操作时，才按向导查看「辅助功能」或「设备控制与数据访问」。列表中缺少 Skydive 时，先按官方说明从向导中拖入它的图标。受管设备的开关不可用时，交给 IT 处理。
3. **语音**。打字排障可以跳过麦克风。如果只有语音失败，单独核对麦克风权限和输入设备。

### 同名应用怎么核对？

从 Dock 确认当前运行的 ChatGPT 在访达中的实际位置，留意旧版、下载目录或挂载磁盘中的副本。以下命令仅读取安装包的版本和标识，不会更改权限。若安装位置不同，先改第一行。

```sh
app="/Applications/ChatGPT.app"
helper="$app/Contents/Resources/Skydive.app"
/usr/bin/plutil -extract CFBundleShortVersionString raw -o - "$app/Contents/Info.plist"
if [ -f "$helper/Contents/Info.plist" ]; then
  /usr/bin/plutil -extract CFBundleIdentifier raw -o - "$helper/Contents/Info.plist"
else
  printf '%s\n' "此位置未找到 Skydive.app，请核对正在运行的客户端版本和路径。"
fi
```

本次核对的 ChatGPT **26.1212.41730** 安装包中，`Contents/Resources/Skydive.app` 的标识为 `com.openai.sky.dive`。这个结果只说明该版本包含此组件。遇到不同版本，以当前安装包和设置向导为准。

如果向导拖入失败，且系统提供「+」按钮，可在选择窗口按 `⌘⇧G`，前往已核对的 `/Applications/ChatGPT.app/Contents/Resources/`，选中 `Skydive.app`。没有匹配的应用就停下，避免给陌生副本授权或重置全机隐私权限。另见 [TCC 权限与输入法快捷键排查图解](https://payforgpt.com/blog/chatgpt-skydive-mac-tcc-permissions-skydive-app-tinysky-hotkey-conflict-fix-2026)。

## 国内 Mac 团队如何核对实时流与 TUN 分流

先核对 [ChatGPT 支持地区](https://help.openai.com/en/articles/7947663-chatgpt-supported-countries) 和单位网络政策。所在地或工作区不符合条件时，停止联网测试。国内采购、开票与产品在使用地能否访问是两项独立检查。

在允许使用的环境中，先查看 [服务状态](https://status.openai.com/)。用同一台 Mac、同一工作区、同一份虚构文档依次测试普通文字对话和 Skydive 的打字指引，最后按需测试语音。每次只变一个条件。

| IT 核对项 | 可记录的证据 | 能回答的问题 |
|---|---|---|
| 已部署虚拟网卡（TUN）的设备 | 在获准查看的连接日志中，分别记录 ChatGPT 和 Skydive 命中的规则、是否拒绝、断开时刻 | 两个进程是否走了不同的分流规则？若工具无法显示进程归属，标为未知 |
| 公司代理或安全网关 | 同一时间段的证书报错、握手拒绝、长连接超时事件 | 错误是否与会话中断同时发生？由管理员核对策略，保留证书校验及审计 |
| 网络与显示器交叉测试 | 单屏和双屏下各自的连接状态、指向位置 | 断线和指向偏移是否会独立出现？ |

[OpenAI 网络排障说明](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps) 涵盖部分 ChatGPT 功能的 WebSocket 和 TLS 检查。仅凭文字聊天成功，无法排除长连接故障。TUN 是已有网络环境中的一个检查项，官方没有将它列为 Skydive 安装条件。可对照 [实时流分流与多显示器案例](https://payforgpt.com/blog/china-mac-chatgpt-skydive-proxy-tun-disconnect-multi-monitor-lag-fix-2026) 记录复现条件。

### 可直接复制的内部工单

```text
发生时间和时区 / 从连接到断开经过多久：
macOS 与 ChatGPT 版本 / 工作区类型 / 是否为受管设备：
是否找到 Skydive.app / Bundle ID / 哪一步要求授权：
文字聊天、Skydive 打字指引、语音各自结果：
单屏与双屏结果 / 只改了哪一个条件：
管理员核对的规则与事件类型（无记录填未知）：
已脱敏错误文字 / 下次复测负责人：
```

工单只写故障所需信息。不要附带密钥、Cookie、Session、整段网络抓包或含真实业务信息的录屏。

## 把试点结果交给审批人和采购

**飞书、WPS、金蝶只画圈指路，不代点。** 在培训账套或脱敏副本中试用下列指令。提示词无法代替只读权限。无权共享的页面应先关闭，审批、外发和过账前选择 **Stop** 结束任务并退出 Skydive，由经办人和复核人按内部流程办理。

> 请在这份练习材料上圈出目标位置并说明下一步。不要点击、输入、保存或提交。找不到就停下，告诉我缺少哪项信息。

| 用例 | 允许演示 | 验收时确认 |
|---|---|---|
| 飞书审批 | 指出附件入口 | 未发起、未转发、未审批 |
| WPS 对账 | 标出样例表两列合计差异 | 源文件未改写，未上传真实台账 |
| 金蝶凭证 | 在演示账套定位凭证查询 | 未审核、未过账，操作日志无新增业务记录 |

采购清单按岗位拆开。Mac 岗填写系统版本、使用地、席位资格和试点结果。Windows 岗填写实际需要的对话、写作或开发能力，升级套餐不会让 Windows 获得 Mac 专属的 Skydive。可参考 [飞书、WPS 与金蝶内控流程](https://payforgpt.com/blog/chatgpt-skydive-feishu-wps-kingdee-erp-draw-guide-china-enterprise-sop-2026) 和 [Mac + Windows 混编团队采购示例](https://payforgpt.com/blog/chatgpt-skydive-premiere-illustrator-shortcuts-vs-deepseek-windows-agent-2026)。

**PayForGPT 开票说明（2026-12-17）**

国内数电普通发票支持 0 加点、当天开出（按官网现价开票，不额外加收开票费用）。3% 小微企业增值税专用发票需额外开票费用/税点。无论开具普票或专票，均须在付款前联系开票专线确认抬头、类目、合规付款账户（对公转账或高校公务卡）与最终含票总价，站内个人私账付款无法补开单位抬头。

[核对开票规则](https://payforgpt.com/invoices) · [企业采购](https://payforgpt.com/qiye-caigou) · [返回手册](../README.md)
