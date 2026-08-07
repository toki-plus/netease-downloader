# Netease Downloader

用于研究音乐服务 API 集成、下载任务管理和音频元数据处理的桌面应用。

项目将搜索、二维码登录、歌曲与歌单解析、下载队列以及 ID3 元数据写入整合到统一界面，重点验证完整桌面产品流程和异步任务体验。

> 本项目仅供技术研究与个人合法使用。请遵守服务条款和版权法规，不得下载或传播无权使用的内容。

## 项目背景

一个完整的媒体下载工具不仅需要获取文件，还需要处理身份状态、搜索结果、任务队列、错误反馈、文件命名、封面和元数据。本项目围绕这些环节构建了端到端桌面应用。

## 主要能力

- 关键词搜索与结果展示
- 二维码登录与本地 Cookie 管理
- 单曲、歌单和专辑信息解析
- 多音质选项与下载进度反馈
- 音频封面、歌词和 ID3 元数据写入
- 使用工作线程避免阻塞桌面界面
- 集中处理网络、解析和下载异常

## 技术设计

- `music_api.py`：HTTP、加密参数、搜索、解析与登录流程
- `music_downloader.py`：下载任务、文件格式和元数据处理
- `cookie_manager.py`：登录状态与 Cookie 生命周期
- `workers.py`：后台任务与界面信号
- `main_window.py`：桌面交互与任务展示

主要技术：Python、PyQt5、Requests、Cryptography、Mutagen、QR Code。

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

## 使用边界

- 第三方接口或登录流程变化可能导致部分功能失效。
- 用户应自行确认账号权限、内容授权和地区法规。
- Cookie 属于敏感信息，不应提交到仓库或分享给他人。
- 当前版本尚未建立完整的自动化测试与 CI。

## 项目价值

本项目展示了桌面应用中的 API 适配、身份状态、异步任务、错误处理和媒体元数据管理，而不仅是单一下载脚本。

## License

See [LICENSE](./LICENSE).
