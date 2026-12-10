# Netease Downloader · 网易云音乐桌面工具案例

[English](./README_en.md)

一个用 Python 做的桌面音乐工具，覆盖搜索、单曲和歌单解析，以及你有权限取得的音频文件的保存。它也展示如何在桌面端处理登录、下载进度、封面和标签。

公开 Python 源码。可用音质和内容取决于账号权限和服务的当前状态。

请使用你有权取得和保存的内容，并遵守服务规则。

[项目背景](#项目背景) · [界面截图](#界面与操作演示) · [操作说明](#按界面和流程使用) · [快速开始](#快速开始) · [联系作者](#联系作者)

## 项目背景

一个完整的媒体下载工具不仅需要获取文件，还需要处理身份状态、搜索结果、任务队列、错误反馈、文件命名、封面和元数据。本项目围绕这些环节构建了端到端桌面应用，目标是让"搜索—解析—下载—入库"成为一次连贯的交互，而不是一堆脚本的拼接。

## 适用人群

想参考桌面音乐工具怎样组织搜索、歌单、下载进度和标签的用户与开发者。

## 实际使用示例

先通过歌名或歌手查找曲目，也可以粘贴歌曲、歌单或专辑链接。确认结果与可用音质后再保存，便于后续按曲名、歌手和专辑整理。

## 界面与操作演示

<p align="center">
  <img src="./images/cover_software.png" alt="软件主界面" width="800"/>
  <br>
  <em>软件主界面：集成搜索、解析、下载等核心功能</em>
</p>

<p align="center">
  <img src="./images/cover_demo.png" alt="功能演示" width="800"/>
  <br>
  <em>功能演示</em>
</p>

## 主要能力

- <strong>多维度解析引擎</strong>：关键词搜索（歌名 / 歌手）结果列表化展示；支持通过歌曲 ID 或 URL 精准解析单曲；支持歌单 / 专辑 ID 或 URL 一键批量解析全部曲目。
- <strong>多音质下载</strong>：提供标准、极高、无损、Hi-Res 等多档音质选项（可选音质取决于账号权限）；下载任务在后台工作线程执行，界面保持响应并实时显示进度条。
- <strong>智能文件命名</strong>：自动按"歌手 - 歌名"格式生成文件名，并过滤特殊字符以保证跨平台兼容性。
- <strong>自动化元数据写入</strong>：下载完成后自动将歌曲名、歌手、专辑、音轨号等 ID3 标签写入文件，抓取并嵌入高清专辑封面；支持 MP3、FLAC、M4A 等主流格式，同时保存歌词。
- <strong>二维码扫码登录</strong>：集成扫码登录，用网易云音乐 App 扫码确认即可完成登录，本地自动管理 Cookie 生命周期，无需手动抓取凭证。
- <strong>一体化交互</strong>：界面划分为歌曲搜索、单曲解析、歌单 / 专辑解析、音乐下载四个功能区；解析后可即时预览封面、详细信息与歌词。
- <strong>集中异常处理</strong>：网络错误、解析失败、下载中断在统一通道内捕获与提示，不会拖垮界面线程。

## 按界面和流程使用

### 搜索与解析

搜索页适合只有歌名或歌手的情况。已经拿到歌曲链接时，可以直接解析单曲；歌单或专辑有独立的解析页，用来一次浏览多首歌。

### 登录状态与音质

需要账号权限的内容由账号的可用权限决定。登录状态失效或音质不可用时，先检查服务端和官方客户端是否还能访问，再核对桌面工具的错误提示。

### 保存与整理

在下载页选择一项你有权保存的内容，确认音质与目录。处理任务走后台，界面会更新进度。完成后可以打开保存目录核对文件名、专辑封面与标签。

## 快速开始

### 环境要求

- Windows、macOS 或 Linux（主要在 Windows 环境验证）
- Python 3.8+

```bash
git clone https://github.com/toki-plus/netease-downloader.git
cd netease-downloader
python -m venv venv
```

激活虚拟环境后：

```bash
pip install -r requirements.txt
python main.py
```

首次使用建议从菜单 `登录 -> 二维码登录` 完成扫码登录，状态栏显示已登录后即可按账号权限选择更高音质。双击搜索结果中的歌曲会自动切换到单曲解析并展示封面与歌词预览。

## 技术设计

- `music_api.py`：HTTP 会话、接口请求加密参数构造（签名与加解密流程）、搜索、解析与登录流程
- `music_downloader.py`：下载任务调度、文件格式处理与元数据写入
- `cookie_manager.py`：登录状态与 Cookie 的获取、持久化与失效处理
- `workers.py`：基于 QThread 的后台任务与界面信号通信，避免阻塞主线程
- `main_window.py`：桌面交互、四大功能区与任务状态展示

主要技术：Python、PyQt5、Requests、Cryptography、Mutagen、QR Code。

## 使用边界

- 本项目仅供个人学习与技术研究使用，请在下载前自行确认拥有相应内容的合法使用权。
- 第三方接口或登录流程变化可能导致部分功能失效。
- 用户应自行确认账号权限、内容授权和地区法规。
- Cookie 属于敏感信息，不应提交到仓库或分享给他人。
- 当前版本尚未建立完整的自动化测试与 CI。

## 📂 更多项目

- [video-mover](https://github.com/toki-plus/video-mover) — 多平台内容分发自动化流水线：素材处理、文案生成、定时调度与多平台适配
- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) — 长视频智能初筛：Whisper 转写 + LLM 评分 + 人工终审，分钟级定位高光片段
- [ai-ttv-workflow](https://github.com/toki-plus/ai-ttv-workflow) — 文案到短视频的桌面工作流，关键节点保留人工确认
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) — 多模型 AIGC 视频生成流水线：文生图、图生视频、文生音乐的异步编排
- [ai-mixed-cut](https://github.com/toki-plus/ai-mixed-cut) — 素材库结构化与脚本重组的视频再创作工作流
- [ai-trader-for-mt4](https://github.com/toki-plus/ai-trader-for-mt4) — LLM×MT4 受控执行框架：工具约束、风控规则、状态管理与异步桥接
- [ai-trader-for-mt5](https://github.com/toki-plus/ai-trader-for-mt5) — 面向 MT5 的 AI 交易助手与 EA 工程化框架
- [auto-usps-tracker](https://github.com/toki-plus/auto-usps-tracker) — 跨境电商批量物流追踪与 Excel 报告自动化
- [AB-Video-Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator) — 基于高帧率抽帧混合的视频再创作实验工具

## 联系作者

如果你也对这个项目感兴趣，欢迎为它点亮一颗 Star。你的支持是我继续更新的动力。

如果你想进一步了解项目、有使用反馈，或希望探讨合作，欢迎通过[我的 GitHub 主页](https://github.com/toki-plus)联系我。

## 许可证

详见仓库中的 [LICENSE](./LICENSE)。
