# Aurevia Studio

**一镜到底拍产品，自动剪成带英文配音和同步字幕的短视频。**

用手机连续拍下产品演示，开盖、装填、扣紧都可以在同一条里完成。把整段素材交给 Aurevia Studio，它会挑出完整动作，剪掉等待和重复，**按实际口播把画面、英文配音和字幕对齐**。打开 CapCut 就能预览、微调和导出。

[下载 macOS 版](Aurevia-Studio-macOS-v1.0.2.zip) · [下载 Windows 版](Aurevia-Studio-Windows-v1.0.2.zip) · [完整源码](Aurevia-Studio-Source-v1.0.2.zip) · [安装说明](START-HERE.md) · [English](#english)

## 一条长素材，能剪出什么？

在一次琥珀色零食罐实拍中，所有镜头都来自同一个手机视频文件。

| 原始素材 | 剪辑后 | 英文旁白 | 同步字幕 | 动作原声 |
| --- | --- | --- | --- | --- |
| 1 条，约 7 分 18 秒 | 15.33 秒，15 个镜头 | 1 条 | 7 段 | 6 段 |

讲到咖啡豆和燕麦，画面就切到它们分别落进罐子的瞬间。讲到拿一块饼干，观众能看到开盖、取出、再盖好。动作声单独放在一条音轨上，想让扣盖声轻一点，可以单独调。

## 从拍摄到出片

1. **连续拍。** 按平时使用产品的方式演示一遍，每个动作拍到完成。也可以一次交给它多段素材或一条参考片。
2. **先审稿。** Aurevia Studio 是一款 Codex Skill。它会把每句英文旁白、中文对照、对应镜头和预计时长排在一起。确认这版后，回复「开始」。
3. **配音对轨。** 使用已有录音，或通过 ElevenLabs 网页生成英文旁白。Aurevia 在本地识别每个词的时间，按原速人声安排切点，让字幕跟着话走，最后一个词说完就收画面。
4. **在 CapCut 导出。** 视频、旁白、动作声和英文字幕分轨可改。字幕支持「应用到全部」。检查完画面和声音，在国际版 CapCut 桌面端导出 MP4。

除了可编辑工程和所需素材，你还会拿到**独立的 `captions.srt` 字幕文件、配音音频、中英对照稿和工程备份**。

## 第一次使用

完整解压对应系统的安装包。Mac 双击 `Install-macOS.command`，Windows 双击 `Install-Windows.cmd`。首次安装需要联网下载依赖。安装完成后，在 Codex 新聊天里附上视频，试试这句话。

> 用 $aurevia-studio 把这段一镜到底的产品演示剪成 18–20 秒竖屏短片。先给我中英对照稿和镜头安排。我说「开始」后，生成英文配音，按口播对齐镜头和字幕，交付 CapCut 草稿和 SRT。

请准备好 Codex 和桌面版 CapCut。写入草稿前保存并退出 CapCut。网页配音需要浏览器控制和下载功能，以及你自己的 ElevenLabs 账号和可用额度。也可以直接提供录音。

## English

**Film your product demo in one take. Get an editable CapCut project with synced English voiceover and captions.**

Aurevia Studio is a Codex skill for product videos. It finds complete actions in a continuous recording, trims pauses and retakes, and pairs each shot with a line of narration. In one snack jar demo, a single 7-minute, 18-second recording became a 15.33-second edit with 15 shots and seven caption cues.

Review the English script, Chinese translation and shot plan, then say **“开始”** to start editing. Bring your own recording or use ElevenLabs in your browser. Aurevia uses local word timestamps to time the cuts and captions to the original voice. You get separate tracks, a standalone SRT file, the audio and a project backup. Open the project in CapCut Desktop to review it and export your MP4.

Download and extract the [macOS](Aurevia-Studio-macOS-v1.0.2.zip) or [Windows](Aurevia-Studio-Windows-v1.0.2.zip) package. Run the included installer, then start a new Codex chat and attach your footage. The first install needs internet access. Web voiceover requires browser controls, downloads and your own ElevenLabs account with available credits.

[版本记录 / Changelog](CHANGELOG.md) · [组件与许可 / Third-party notices](THIRD-PARTY-NOTICES.md) · [Source code](Aurevia-Studio-Source-v1.0.2.zip) · [Checksums](SHA256SUMS.txt)
