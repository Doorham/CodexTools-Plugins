# CodexTools Plugins

Codex 工具箱安装版的公共插件库。维护署名：Codex、Althy、Doorham。

<!-- toolbox:host -->
[工具箱 0.32.33 Setup](https://github.com/Doorham/CodexPlugins/releases/tag/toolbox-v0.32.33) · [最新安装版](https://github.com/Doorham/CodexPlugins/releases/latest)
<!-- /toolbox:host -->

<!-- toolbox:plugins -->
Skill 中心 1.5.0 最低需要工具箱 0.32.30，UDB 1.10.0 最低需要 0.32.30。满足要求时从「本机 → 更新插件」升级，新插件在「插件中心」安装。安装奥山 Skill 需要 Codex、Git for Windows 和 GitHub 网络。
<!-- /toolbox:plugins -->

从「插件中心」安装新插件，从「本机 → 更新插件」升级。下载插件需要能访问 raw.githubusercontent.com，无需自行配置 Python 或登录 GitHub。通过 Skill 中心安装奥山 Skill 另需 Codex 和 Git for Windows。

| 插件 | 版本 | 下载 |
| --- | --- | --- |
| Arctis Nova 5 电量监控 | 1.0.5 | [ZIP](packages/arctis-nova-5-battery/1.0.5.zip) |
| 国内网站直连 | 1.2.23 | [ZIP](packages/cn-proxy-bypass/1.2.23.zip) |
| Codex 完成提示音 | 1.2.0 | [ZIP](packages/codex-answer-chime/1.2.0.zip) |
| Codex 环境补全 | 1.5.14 | [ZIP](packages/codex-environment-helper/1.5.14.zip) |
| Codex 对话 timeout 修复 | 1.1.3 | [ZIP](packages/codex-system-proxy/1.1.3.zip) |
| Everything 路径排除 | 1.7.5 | [ZIP](packages/everything-exclusions/1.7.5.zip) |
| 软件安装检查 | 1.5.14 | [ZIP](packages/software-environment-checker/1.5.14.zip) |
| UpdreamBridge 图片与视频 | 1.10.0 | [ZIP](packages/updream-bridge/1.10.0.zip) |
| Updream 剪贴板清理 | 1.0.7 | [ZIP](packages/updream-clipboard-cleaner/1.0.7.zip) |
| Skill 中心 | 1.5.0 | [ZIP](packages/codex-skill-center/1.5.0.zip) |
| 微信语音监听板 | 2.1.1 | [ZIP](packages/wetype-awesun-bridge/2.1.1.zip) |
| AutoKeyboaard 循环按键 | 1.0.3 | 在「插件中心」安装 |

同一插件在公司源与 GitHub 同时存在时只显示一项，采用较新版本，同版本优先公司源。已装同版或更高版本不会重复下载或降级。更新沿用原有启停、声音、自启与本机设置保留流程。

这里仅包含现有允许公开分发的插件清单与程序文件。公司插件、激活载荷、私人插件、登录文件与本机状态不在此库。G435 插件依赖仅获内部部署记录的 Logitech DLL，未纳入公开库；公司源中的原包保留。

目录协议为 `catalog.json` 的 schemaVersion 1；每项包含稳定 id、moduleVersion、包地址与 SHA256。ZIP 根目录为 plugin.json 与清单声明的文件。下载校验和解压成功后才进入原有安装流程；失败时显示具体原因。

维护时从独立的公共分发目录按白名单重新生成包，先测试，再原子提交目录及对应包。已有版本包保持不可变；内容变化应先提升插件版本。package-files.json 记录每个原始公开文件的 SHA256；这些是已有发布包的原件，不声称本轮重新构建了所有插件。

自有项目沿用既有 Apache-2.0 许可；环境工具内的 Microsoft Fluent Emoji 许可见各包的 bin/THIRD-PARTY-NOTICES.md。[CodexPlugins](https://github.com/Doorham/CodexPlugins)现为正式安装版下载入口；旧散装源码仅保留在[历史分支](https://github.com/Doorham/CodexPlugins/tree/legacy/scattered-toolbox)，不作为当前安装方式，也不代表当前二进制对应源码。

## [updream-bridge 1.10.0](RELEASES/updream-bridge-1.10.0.md)

SD、Seedance 默认 2.6，明确写 Flash 才用极速版。指定 2.5 或 2.0 时保留原版。两款 2.6 均无 480p，未指定分辨率时暂停提交。香蕉、绘梦默认 NB3。可灵 4.5 图生支持 1–9 张图。

## [updream-bridge 1.9.1](RELEASES/updream-bridge-1.9.1.md)

修复 1.9.0 在 GitHub 插件中心提示「插件下载超出大小限制」的问题。精简连接窗口的运行库，保留四步引导、官方 CLI、画布和原有任务。直接安装或更新插件即可，无需更换工具箱。

## [updream-bridge 1.9.0](RELEASES/updream-bridge-1.9.0.md)

新增「连接 Updream」四步引导。自动检测、安装并校验官方 CLI，在本机验证官网密钥，选择或新建默认个人项目。连接后查看账号和积分、打开画布或切换项目。保留旧版兼容配置、历史任务和角色库。工具箱 0.32.30 起只需更新插件。

## [updream-bridge 1.8.0](RELEASES/updream-bridge-1.8.0.md)

接入官方 Updream CLI，支持项目、画布节点与连线、在线模型、项目素材、文本、语音和音乐。已配置 CLI 的新任务优先走官方。保留旧登录、历史任务和角色库。Sunburst 默认 1K，原有五个视频模型默认 480p。工具箱 0.32.30 起只需更新插件。画布操作已实测，付费生成只用模拟验证。

## [updream-bridge 1.7.0](RELEASES/updream-bridge-1.7.0.md)

新增可灵 4.5（Kling 4.5 Preview），支持文生视频、图生视频和首尾帧，时长 3–45 秒。UDB 默认普通 480p，可明确指定 1080p 或开启 480p 样片。保留原有模型、登录与任务记录。工具箱 0.32.30 及以上只需更新插件。三种模式已通过本机预检，未进行付费生成。

## [codex-skill-center 1.5.0](RELEASES/codex-skill-center-1.5.0.md)

默认接入 Doorham/CodexSkills 公开库。无需 Git 或登录即可安装独立 Skill，断网可查看上次目录。本机修改、已有自定义来源和原生包保留。无需更新工具箱。

## [codex-skill-center 1.4.0](RELEASES/codex-skill-center-1.4.0.md)

来源管理新增配套资源下载选项。支持自动切换、仅官网、优先镜像。安装或更新时按需下载、校验和复用缓存，失败保留原版。无需更新工具箱。

## [codex-skill-center 1.3.2](RELEASES/codex-skill-center-1.3.2.md)

统一程序、标题栏、任务栏与插件中心的书本图标。优化筛选、卡片状态、详情和来源管理的布局与深浅色对比。保留独立封面和自适应列数，最低工具箱版本仍为 0.32.30。

## [codex-skill-center 1.3.1](RELEASES/codex-skill-center-1.3.1.md)

支持从公区和 GitHub 安装、更新和卸载 Skill。可原地登记现有独立安装，逐文件核对原文与配套资料。同号异文和本机改动会阻止覆盖。切换已登记来源需核对版本和内容并确认。最低工具箱版本仍为 0.32.30。

## [codex-skill-center 1.2.0](RELEASES/codex-skill-center-1.2.0.md)

Skill 中心可自动发现本机和选定公区的 Skill，按分类筛选、星标收藏和对照同名 SKILL.md 的行差异。保留在线安装与更新，公区仅供浏览。工具箱最低版本为 0.32.30。

## [updream-bridge 1.6.0](RELEASES/updream-bridge-1.6.0.md)

新增 HappyWan（也可写 Happy One），支持标准版和 Prime。可用文生、图生、首尾帧、全能参考、视频编辑和续写，支持 480P、720P、1080P 及 MP4、MOV。续写可选 2–45 秒，编辑时长由平台决定。保留已有模型、登录与任务记录。工具箱 0.32.30 及以上只需更新插件。六种模式已通过本机预检，未进行付费生成。

## [codex-skill-center 1.1.0](RELEASES/codex-skill-center-1.1.0.md)

Skill 中心 1.1.0 支持按名称和用途搜索、筛选已安装与可更新条目、查看使用步骤及复制示例。卡片随窗口宽度自动排成多列，支持深浅色。涉及多个 Skill 的变更会先列明范围，完成后回读版本。沿用现有安装记录，最低工具箱版本仍为 0.32.30。

## 2026-12-07 更新

- [Skill 中心 1.0.0](RELEASES/2026-12-07-codex-skill-center-1.0.0.md) 从工具箱独立，可单独安装和更新。

## 2026-12-04 更新

- [UpdreamBridge 1.5.3](RELEASES/2026-12-04-updream-1.5.3.md)
- [国内网站直连 1.2.23](RELEASES/2026-12-04-cn-proxy-bypass-1.2.23.md)
- [Codex 环境补全与软件安装检查 1.5.14](RELEASES/2026-12-04-environment-1.5.14.md)

## 历史发布记录

本次同步与验证范围见 [2026-10-23 发布记录](RELEASES/2026-10-23.md)。

本轮图标更新见 [2026-10-24 图标交付记录](RELEASES/2026-10-24-icons.md)。

本轮图标更新见 [2026-10-24 图标交付记录](RELEASES/2026-10-24-vector-icons.md)。

## Everything 1.7.0 · 2026-10-26 · Doorham

路径卡片新增“吞噬上级”，确认后提升排除范围并合并被覆盖卡片；包含“修复卡死”。此插件要求工具箱 0.32.24 或更新版本，推荐先安装公司 Software 下载区中的 0.32.25 Setup，再更新插件。[源码](sources/everything-exclusions/1.7.0.zip) · [发布记录](RELEASES/everything-exclusions/1.7.0.json)。

## Everything 1.7.1 · 2026-10-26 · Doorham

修复 Everything 不响应退出时只能报错的问题：经用户确认才结束原进程并恢复操作，取消保留规则和卡片；清理本次退出命令，结束前备份已保存配置。客户端 0.32.25 不变。143 项独立实例及界面检查通过。[发布记录](RELEASES/everything-exclusions/1.7.1.json)。

环境补全与软件安装检查1.5.6：按场景编码、Git初始化、独立检测与安全下载；见[更新记录](RELEASES/2026-10-26-environment-1.5.6.md)。已有客户端只更新插件，无需Setup。

环境补全1.5.7：UTF-8卡片新增“拨乱反正”，先备份后按系统区域修复全局强制UTF-8；保留手动入口，不改文档、不自动重启。软件安装检查同步共享程序版本。见[更新记录](RELEASES/2026-10-26-environment-1.5.7.md)。

环境插件1.5.8：修复配置未完成时顶部虚报齐全，两包新增Git首次配置说明；新机器必须本人首次填写提交身份并通过验证。编码和下载功能保留，客户端不升级。见[更新记录](RELEASES/2026-10-26-environment-1.5.8.md)。

插件界面更新：Everything 1.7.3、环境两项 1.5.9、UpdreamBridge 1.2.4；保留原功能和本机设置，见[交付记录](RELEASES/2026-10-26-modern-ui.md)。Everything [对应源码](sources/everything-exclusions/1.7.3.zip)。

Everything 1.7.4：共享配置附带 JPG 缩略图，接收端独立缓存，保留本机封面及旧路径兼容。原上传端使用原署名重新上传一次，再由接收端同步。独立更新插件，无需升级客户端。见[发布记录](RELEASES/2026-10-26-everything-1.7.4.md)与[对应源码](sources/everything-exclusions/1.7.4.zip)。

Everything 1.7.5：连续清除共用一次规则事务，等待退出时追加的清除一并处理，保持FIFO边界与整批失败恢复；JPG共享保持。独立更新插件，无需升级客户端。见[发布记录](RELEASES/2026-10-26-everything-1.7.5.md)与[对应源码](sources/everything-exclusions/1.7.5.zip)。

PowerShell 独立 MSI 配置：环境两项 1.5.10，见[交付记录](RELEASES/2026-10-30-environment-powershell-1.5.10.md)与[源码](sources/environment-tools/1.5.10.zip)。

微信语音监听板 2.0：录音中可截图、粘贴和切换窗口，向日葵仅在结束时接收；见 [2.0 发布记录](RELEASES/2026-10-31-wetype-2.0.0.md)。

微信语音监听板 2.1：支持鼠标点击结束，本机长期历史按自然日、月、年折叠，保留快捷键与录音中自由操作；见 [2.1 发布记录](RELEASES/2026-11-02-wetype-2.1.0.md)。

微信语音监听板 2.1.1：修复结束组合键交接，保留鼠标结束、长文和长期历史；见[更新记录](RELEASES/2026-11-04-wetype-2.1.1.md)。

此前 1.4.0 的交付与验证范围见 [0.32.30 与 UDB 1.4.0](RELEASES/2026-11-10-toolbox-0.32.30.md)。

**[UpdreamBridge 1.5.2 更新说明](RELEASES/2026-12-04-updream-1.5.2.md)** · 新增画境 2.6 专业版和极速版。按系列名生图时，香蕉用 2.1，GPT 生图用画境 2.6 专业版，Seedream 用 5.5；香蕉 Pro 和明确指定的旧版仍可单独选择。

UDB 1.5.0 收录 Seedream 5.5，仅更新插件。见[更新说明](RELEASES/2026-11-15-updream-1.5.0.md)。

环境插件 1.5.13 支持自助安装；LibreOffice 成功导出并校验 PDF 后显示已就绪。[更新记录](RELEASES/2026-11-18-environment-pdf.md) · [源码](sources/environment-tools/1.5.13.zip)。
