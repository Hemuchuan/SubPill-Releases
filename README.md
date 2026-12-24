# SubFlow Releases

**SubFlow** 是一款 iOS 实时音频识别与中英双语画中画（PiP）悬浮字幕工具，适用于 B站、YouTube、X、TikTok、播客与网课等无字幕音视频场景。

> 本仓库**仅用于发布编译好的未签名 .ipa 安装包**，不包含源代码。

## 核心亮点

- **系统内录跨应用悬浮**：ReplayKit 音频广播 + 本地回环 Socket（零 App Group 依赖），搭配画中画混音悬浮窗不打断视频播放。
- **全部核心功能免费**：支持 Apple 原生 SpeechAnalyzer / WhisperKit 本地识别、Apple 离线翻译 / MLX 本地 Qwen3 LLM / DeepSeek & 局域网 Ollama、麦克风实时收音、双语同步显示与记录导出（SRT / Markdown）。
- **个性化排版**：支持中英文界面切换（Settings → Language）、独立字号与颜色、多字体、4 档悬浮窗比例、自动分页与像素级防漏尾。
- **自定义悬浮窗背景**：支持自定义纯色背景或相册照片壁纸 + 遮罩暗度调节（请作者喝杯 5 元奶茶即可解锁 🧋）。

## 下载与安装（全能签 / 巨魔 / 个人 P12）

1. 前往右侧 **[Releases](https://github.com/Hemuchuan/SubFlow-Releases/releases)** 下载最新版本的 SubFlow-vX.X.X-Unsigned.ipa。
2. 使用全能签 / ESign 等工具导入 .ipa 并使用自己的证书签名安装：
   - **必开**：保留全部插件（PlugIns/SubFlowBroadcastExtension.appex）
   - **必开**：嵌套签名 / 签名所有扩展
   - **无需**：App Group 权限
3. 首次打开请允许「本地网络」权限；在主页点击「启动」并授权 SubFlow 内录 即可自动弹出双语悬浮窗。

## 系统要求

- iOS 26.0 及以上真机（推荐 iPhone 13 Pro / 15 Pro 及以上机型体验最佳；老机型建议选用「省电极速」方案）。