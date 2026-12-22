# Aurevia Studio：来源与第三方组件

本分享包包含三套技能说明与必要辅助脚本。安装时从下列来源下载运行依赖，不捆绑个人视频、草稿、账户登录态、API key、系统字体、CapCut 软件或 ElevenLabs 配音额度。确切固定版本、下载 URL 和校验值见 `installer/versions.json`；此文件说明来源和许可范围。

## 随包包含

| 内容 | 来源与许可 |
| --- | --- |
| `capcut-edit` 适配版及命令索引 | 根据 [renezander030/capcut-cli](https://github.com/renezander030/capcut-cli) 0.33.1 整理，MIT。原版权及全文在 `payload/skills/capcut-edit/LICENSE`。保留底层 CLI 命令，改为跨平台入口，不携带依赖上游仓库和单文件直接写入的旧 Bash 配方。 |
| `elevenlabs-web-voiceover` | 本工作流的网页操作说明，不包含 ElevenLabs 软件、服务授权、声音资产或任何账户信息。 |
| `aurevia-studio` | 本工作流的商品视频编排技能、预设与辅助脚本。未打包此前客户素材或机器身份。 |

## 安装时下载

| 组件 | 上游许可 / 来源 |
| --- | --- |
| CapCut CLI | 0.33.1，MIT；[上游仓库](https://github.com/renezander030/capcut-cli)、[MIT 许可证](https://github.com/renezander030/capcut-cli/blob/master/LICENSE)。它是社区独立工具，非 CapCut / ByteDance 官方产品。 |
| uv | MIT 或 Apache-2.0；[Astral uv](https://github.com/astral-sh/uv)。 |
| Python | Python Software Foundation License 及随附第三方声明；[CPython LICENSE](https://github.com/python/cpython/blob/3.12/LICENSE)。通过 uv 的 Python 分发机制安装。 |
| Node.js | MIT 及其 bundled dependencies 的单独许可；[Node LICENSE](https://github.com/nodejs/node/blob/main/LICENSE)。 |
| FFmpeg / FFprobe | FFmpeg 核心为 LGPL-2.1-or-later；启用 GPL 组件和 libx264 的构建受 GPL，启用 version3 则采用相应 v3 许可。以实际下载构建的许可证及配置为准。[上游许可说明](https://github.com/FFmpeg/FFmpeg/blob/master/LICENSE.md)。 |
| faster-whisper | 1.2.1，MIT；[SYSTRAN faster-whisper LICENSE](https://github.com/SYSTRAN/faster-whisper/blob/master/LICENSE)。 |
| base.en 模型 | `Systran/faster-whisper-base.en` 模型卡标注 MIT，是 OpenAI Whisper base.en 的 CTranslate2 转换版本。[模型卡](https://huggingface.co/Systran/faster-whisper-base.en)、[原模型许可](https://github.com/openai/whisper/blob/main/LICENSE)。 |
| CTranslate2 | MIT；[LICENSE](https://github.com/OpenNMT/CTranslate2/blob/master/LICENSE)。 |
| PyAV | BSD-3-Clause；所链接 FFmpeg 库另遵循自己的许可。[PyAV LICENSE](https://github.com/PyAV-Org/PyAV/blob/master/LICENSE.txt)。 |
| NumPy | BSD-3-Clause，并附若干独立组件许可；[LICENSE](https://github.com/numpy/numpy/blob/main/LICENSE.txt)。 |
| ONNX Runtime | MIT；[LICENSE](https://github.com/microsoft/onnxruntime/blob/main/LICENSE)。 |
| Microsoft Visual C++ Runtime | 仅 Windows 缺失时使用；按微软随安装器提供的条款授权，不作为本包自有组件。[官方下载与支持说明](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)。 |
| huggingface-hub | Apache-2.0；[LICENSE](https://github.com/huggingface/huggingface_hub/blob/main/LICENSE)。 |

macOS FFmpeg 构建下载自 [Martin Riedl 的构建服务器](https://ffmpeg.martin-riedl.de/)，Windows 构建下载自 [Gyan 的 Windows 构建服务器](https://www.gyan.dev/ffmpeg/builds/)。这些是构建提供方，不应称为 FFmpeg 官方二进制发行方。构建仓库的 MIT 许可证不等于其编译出来的 FFmpeg 是 MIT；包含 libx264 的构建应保留实际 GPL 许可、来源与构建配置。

安装器下载的依赖仍属于各上游组件。保留下载存档及其许可证/来源文件；若另行重新分发运行时或 FFmpeg 二进制，需要同时满足对应组件的许可证要求。本分享 ZIP 本身不携带这些二进制或模型权重。

## 不随包提供的服务

CapCut 桌面软件、Agent 宿主、浏览器控制能力和 ElevenLabs 账户由接收者自行准备。安装技能不能授权软件、提供付费额度或复制他人的登录。ElevenLabs 商用许可与额度以接收者当前账户为准，由使用时的网页流程核实。

源地址核对日期：2026-11-09。说明中的依赖版本用于复现已选择的安装组合，不表示对所有操作系统版本及未来 CapCut 版本作兼容保证。
