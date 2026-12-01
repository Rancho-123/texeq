<p align="center">
  <a href="README.md">English</a> · <b>简体中文</b>
</p>

<h1 align="center">TeXEq 3.1.0</h1>

<p align="center">
  <strong>面向 Mac 与 Windows 版 Word / PowerPoint 的新一代专业公式引擎</strong><br>
  <em>Mac 写，Windows 接着改；AI 推导一键入 Word，MathType 旧公式双击接管。</em>
</p>

<p align="center">
  <a href="https://texeq.aiyance.wang"><img src="docs/badges/version-3.1.0.svg" alt="版本 3.1.0"></a>
  <img src="docs/badges/platforms.svg" alt="macOS & Windows">
  <img src="docs/badges/notarized.svg" alt="Apple 公证签名">
  <img src="docs/badges/office.svg" alt="Office 2019 / 2021 / 365">
  <img src="docs/badges/engine.svg" alt="KaTeX 引擎">
  <img src="docs/badges/trial.svg" alt="15 天全功能试用">
  <img src="docs/badges/edu.svg" alt="高校 edu 免费 3 年">
</p>

<p align="center">
  <a href="https://texeq.aiyance.wang"><b>官方网站</b></a> ·
  <a href="https://texeq.aiyance.wang/#download">下载安装</a> ·
  <a href="https://texeq.aiyance.wang/#pricing">买断与高校免费</a> ·
  <a href="docs/INSTALL.md">安装指南</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="https://github.com/Rancho-123/texeq/issues">问题反馈</a>
</p>

<p align="center">
  <a href="https://texeq.aiyance.wang"><img src="docs/social-preview.png" alt="TeXEq — 面向 Mac 与 Windows 版 Word / PowerPoint 的新一代公式引擎" width="840"></a>
</p>

TeXEq 是专为科研论文与高校课件重写的轻量级现代公式引擎，原生集成于 **macOS 与 Windows 桌面版 Microsoft Word / PowerPoint**。它把 LaTeX 实时排版、AI 推导一键转 Word、MathType / AxMath 旧公式接管、截图云 OCR、统一公式编号与双端无损互通整合到同一工作流中。

**无需 Windows 虚拟机，无需安装数 GB 的 TeX 环境，安装即写。**

## v3.1 核心亮点

### 1. Mac & Windows 原生双端，无损互通

- **macOS 版**已通过 **Apple Developer ID 签名与官方公证**，直接双击 `.pkg` 即可顺滑安装，不再弹未验证拦截。
- **Windows 版**提供三架构通用安装包（`x64 / ARM64 / x86`），全面适配 Windows 10 / 11。
- Mac 上写的文档发给 Windows 合作者，双击即可原位修改，零乱码协作。

### 2. AI 回答一键转 Word 公式

- 从 ChatGPT、DeepSeek、Claude、Gemini 等 AI 复制包含公式的 Markdown / LaTeX 推导，一键转换为 Word 原生可编辑公式，省去逐条重敲。

### 3. MathType / AxMath 旧公式双击接管

- 直接双击 `.docx` / `.pptx` 中符合条件的 MathType / AxMath 传统 OLE 公式对象。
- 自动提取内部保存的 TeX / LaTeX 源码并原地转换为现代可编辑公式，尽量保留原有位置、大小、旋转角度与层级；若为纯图片无法提取，则原样保留不破坏文档。

### 4. 内置截图云 OCR 识图

- 框选论文 PDF、教材或课件中的公式，一键识别为干净的 LaTeX 代码并直接编辑。
- 官方云 OCR 开箱即用，免配 API Key（按需补充的次数包永不过期；亦支持自定义 OCR 接口）。

### 5. PowerPoint 真 SVG 矢量 & Word 统一编号排版

- **PowerPoint**：插入真正的 SVG 矢量图形，大屏投影与印刷无限放大不失真，双击原位修改。
- **Word**：完整支持**行内 / 行间 / 编号**三种公式，支持全文档统一自动编号与交叉引用、正文字号同步齐平缩放。

### 6. LaTeX 实时预览 + 689 条离线词典

- 内置 KaTeX 排版引擎，源码与实时预览同屏显示，支持矩阵、分段函数、多行对齐与彩色公式。
- 内置 **29 类 689 条**常用符号与函数词典，完全离线可搜可点；本地编辑渲染保护未发表论文隐私。

## 界面预览

| PowerPoint 矢量公式 | Word 论文排版与编号 |
| --- | --- |
| ![PowerPoint 中的 TeXEq 选项卡与 SVG 公式](docs/powerpoint.png) | ![Word 中的 TeXEq 选项卡与行内/行间/编号公式](docs/word.png) |
| 真 SVG 矢量图形，双击原位编辑 | 行内 / 行间 / 编号公式，字号与基线齐平 |

| 实时编辑器 | 截图云 OCR 与符号词典 |
| --- | --- |
| ![TeXEq 编辑器：实时预览与源码](docs/editor.png) | ![内置截图云 OCR 识别公式](docs/ocr.png) |
| LaTeX 源码与实时排版同屏 | 截图一键转 LaTeX + 689 条离线词典 |

## 系统兼容性

| 项目 | macOS | Windows |
| --- | --- | --- |
| 操作系统 | macOS 15（Sequoia）及以上 | Windows 10 / 11 |
| 芯片架构 | Apple 芯片（arm64） | 通用版（`x64` / `ARM64` / `x86`） |
| 宿主软件 | Microsoft Word / PowerPoint 2019 / 2021 / 365（桌面版） | Microsoft Word / PowerPoint 2019 / 2021 / 365（桌面版） |
| 安装包签名 | **Apple Developer ID 签名与公证 `.pkg`** | 通用 `.exe` 安装程序 |
| 排版引擎 | 内置 KaTeX（无需安装 TeX 发行版） | 内置 KaTeX（无需安装 TeX 发行版） |

## 下载与安装

- **macOS（Apple 芯片，已公证）**：[TeXEq-3.1.0-SigmaX.pkg](https://texeq.aiyance.wang/api/download/TeXEq-3.1.0-SigmaX.pkg)
- **Windows（三架构通用版）**：[TeXEq-3.1.0-Windows-Universal.exe](https://texeq.aiyance.wang/api/download/TeXEq-3.1.0-Windows-Universal.exe)

完整安装步骤、SHA-256 校验与常见问题排查请见 [docs/INSTALL.md](docs/INSTALL.md)。

## 试用、买断与高校公益免费

- **15 天全功能免费试用**：下载即用，无需注册登录。
- **标准买断授权 — ¥25（一次性买断，无订阅）**：
  - 同时激活 **2 台设备**（**Mac 与 Windows 通用**，支持客户端自助换机解绑）。
  - 永久可用，含 5 年更新权益。
- **高校师生 3 年免费公益授权（¥0）**：
  - 支持全球 `.edu.cn` / `.ac.cn` / `.edu` / `.ac.uk` 等高校与科研院所邮箱，在[官网定价区](https://texeq.aiyance.wang/#pricing)输入邮箱即可免费领取 3 年教育授权码。
- **云端 OCR 次数包**：按需补充，永不过期；交流群内亦不定期发放 OCR 兑换码。

## 关于本仓库

本仓库为 TeXEq 的**公开发布、文档与问题反馈渠道**。

- **TeXEq 为闭源商业软件**，本仓库不公开源代码。
- 许可条款见 [LICENSE.md](LICENSE.md) 与 [官网用户协议](https://texeq.aiyance.wang/legal.html)。
- 反馈与建议：欢迎提交 [Issues](https://github.com/Rancho-123/texeq/issues) 或在软件内直接提交反馈。

## 相关链接

- 官方网站（中文）：<https://texeq.aiyance.wang>
- 官方网站（English）：<https://texeq.aiyance.wang/en.html>
- 更新日志：[CHANGELOG.md](CHANGELOG.md)
- 常见问题：<https://texeq.aiyance.wang/faq.html>
- 用户协议与隐私：<https://texeq.aiyance.wang/legal.html>
- 联系邮箱：<rancholab@126.com>

---

*TeXEq 为独立开发软件，与 MathType、AxMath 官方无关联。MathType、AxMath 为其各自权利人的商标。*
