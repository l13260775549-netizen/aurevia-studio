# Aurevia Studio

Version 1.0.2 · 2026-11-23

Product films, thoughtfully composed.

发商品实拍后，先看逐句中英文案、预计时长和对应镜头。确认本轮稿件并说「开始」，再做英文配音和可编辑 CapCut 草稿。

## 安装

1. 下载对应系统 ZIP，并**解压整个文件夹**。不要只取出安装入口文件。
2. macOS 双击 **Install-macOS.command**；Windows 双击 **Install-Windows.cmd**。
3. 等待安装结束，查看 `installation completed` 及环境检查报告。
4. 在 Codex 中开启新聊天，输入：

   > 使用 $aurevia-studio。这个是产品素材，这个是参考片，先给我中英对照文案和画面节奏，我说开始后再剪。

macOS 如提示文件无法打开，在 Finder 中右键该安装文件，选择“打开”；按系统要求确认。安装脚本未做 Apple 代码签名，不要关闭系统安全保护。Windows 如有系统提示，核对下载来源和文件内容后按系统流程处理；安装器只对本次 PowerShell 进程设置执行策略，不修改长期系统策略。

支持 **macOS 14+（Apple Silicon / Intel）** 与 **Windows 10/11 x64（Intel / AMD）**。Windows ARM 原生不在本版支持范围。

这是**完整技能 + 联网依赖安装包**，不是离线工具全集。首次安装需要下载数百 MB 依赖；网络速度会影响耗时。下载失败或校验不通过会停止，不静默替换来源。

## 包含什么

| 内容 | 安装方式 |
|---|---|
| Aurevia Studio 主技能 | 随包安装 |
| capcut-edit 依赖技能 | 随包安装，已移除依赖仓库路径的旧 Bash 配方 |
| elevenlabs-web-voiceover 依赖技能 | 随包安装 |
| 私有 Python、Node、CapCut CLI | 固定版本联网安装 |
| FFmpeg / FFprobe | 对应平台固定下载文件，校验 SHA-256 |
| 本地英文语音转写模型与音频依赖 | 固定模型版本和依赖锁文件联网安装 |
| Microsoft C++ Runtime（Windows 缺失时） | 打开微软签名安装器，由本人确认系统授权 |
| 环境检查、字幕预设、草稿打包脚本 | 随包安装 |

依赖仅用于本机工作，不接 ElevenLabs API，不购买订阅，不上传素材，不自动启动或退出 CapCut。

## 还需要本人完成的准备

- 自行安装并登录 Codex 或具备本机文件/程序执行能力的兼容 agent 环境。
- 自行安装国际版 CapCut。首次使用若没有工程模板，打开软件建立一个空工程，保存后完全退出。
- 需要英文配音时，登录自己的 ElevenLabs 账号。免费或付费额度及使用许可按自己的账户核对；本包不分享作者账号、额度或授权。
- 宿主需要可用的浏览器 UI 控制和下载工具，才能自动操作 ElevenLabs 网页。Skill 本身不会创造宿主工具；若缺少这一能力，可由本人下载配音后交给 Aurevia Studio 完成后续剪辑。

审核阶段可以读素材、看画面和改文案。改过文案后会再次送审。确认当前版本并说「开始」后才会使用配音额度和制作草稿。

## 文件位置与再次安装

默认三个技能安装到当前用户 `~/.codex/skills/`（设置 CODEX_HOME 时使用对应 skills 目录）。

- macOS 运行时：`~/.local/share/aurevia-studio/`
- Windows 运行时：`%LOCALAPPDATA%/aurevia-studio/`
- 同名技能旧版备份：运行时的 `backups/`
- 安装日志和报告：运行时的 `logs/`、`reports/`

安装不会改写已有视频草稿或源视频。重复安装会重用已校验的下载缓存，并在替换同名技能前备份。不要把安装后带有个人路径的 runtime.json 当作分享文件；给别人发送本次原始 ZIP。

安装目录可自行指定：macOS 入口接受 `--runtime-root PATH --skills-root PATH`；Windows 入口接受 `-RuntimeRoot PATH -SkillsRoot PATH`。macOS `--dry-run`、Windows `-DryRun` 只显示计划，不安装或下载。

## 检查范围

1.0.2 核对两个安装包的文件、校验值和安装入口。此前版本的安装和界面检查范围见 `VALIDATION.json`。本次未在 macOS 或 Windows 重新安装或打开 CapCut。

本包默认交付可编辑 CapCut 草稿，未承诺绕过软件直接生成完全一致的原生特效成片。用户明确要求 MP4 时，再按实际软件能力完成导出。

依赖来源与许可见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。固定版本、来源及校验值见 `installer/versions.json`；Python 与 Node 依赖分别使用 `requirements.lock`、`package-lock.json`。

## 本版更新

同款产品会换开场、卖点顺序与促单说法。默认至少 15 秒，有指定范围时按本轮要求。用一段自然偏快的英文原声按原速播放，按实际口播分字幕。快切保留动作结果，最后一个词说完时收画面。交付可编辑的原生字幕组，方便在 CapCut 里「应用到全部」。

详情见 [CHANGELOG.md](CHANGELOG.md)。
