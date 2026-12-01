<p align="center">
  <a href="README.md">English</a> · <b>简体中文</b>
</p>

<p align="center">
  <img src="docs/showcase/sigma-x-app.png" alt="TeXEq SigmaX" width="84">
</p>

<h1 align="center">TeXEq 3.1.0 (SigmaX)</h1>

<p align="center">
  <strong>Office 公式编辑，从此一步到位。</strong><br>
  <em>专为科研论文与高校课件重写的现代公式引擎 —— Mac 与 Windows 原生双端无损互通。</em>
</p>

<p align="center">
  <a href="https://github.com/Rancho-123/texeq/releases/tag/v3.1.0"><img src="docs/badges/version-3.1.0.svg" alt="版本 3.1.0"></a>
  <img src="docs/badges/platforms.svg" alt="macOS & Windows">
  <img src="docs/badges/notarized.svg" alt="Apple 公证签名">
  <img src="docs/badges/office.svg" alt="Office 2019 / 2021 / 365">
  <img src="docs/badges/engine.svg" alt="KaTeX 引擎">
  <img src="docs/badges/trial.svg" alt="15 天全功能试用">
  <img src="docs/badges/edu.svg" alt="高校 edu 免费 3 年">
</p>

<p align="center">
  <a href="https://texeq.aiyance.wang"><b>官方网站</b></a> ·
  <a href="https://github.com/Rancho-123/texeq/releases/latest"><b>下载 v3.1.0</b></a> ·
  <a href="https://texeq.aiyance.wang/#pricing">买断与高校免费</a> ·
  <a href="docs/INSTALL.md">安装指南</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="https://github.com/Rancho-123/texeq/issues">问题反馈</a>
</p>

<p align="center">
  <a href="https://texeq.aiyance.wang"><img src="docs/social-preview.png" alt="TeXEq 3.1.0 — Office 公式编辑，从此一步到位" width="860"></a>
</p>

支持 **AI 推导一键落进 Word**、**正文字号同步齐平缩放**、**MathType / AxMath 双击接管** 与 **截图云 OCR 识别**，Mac 与 Windows 无损互通。

**无需 Windows 虚拟机，无需安装数 GB 的 TeX 环境，安装即写。**

---

## 六项底层重构，把时间还给思考本身

### 01 · AI TO WORD — *AI 回答，一键落进 Word。*
> `标题层级` · `行内公式` · `行间公式`

从 **DeepSeek、ChatGPT、Claude、Gemini** 复制出的 Markdown 与 LaTeX，一键解析为 Word 标准标题、加粗、行内与行间可编辑公式，省去逐条重敲。

### 02 · TYPOGRAPHY SYNC — *调字号，公式跟着长。*
> `基线齐平` · `自动编号` · `交叉引用`

在 Word「开始」栏修改正文字号，图片公式按比例同步缩放且基线严丝合缝；支持章节自动编号与交叉引用；PowerPoint 支持全选批量改字号。

### 03 · DUAL EDITOR — *懂 LaTeX 很快，不懂也很快。*
> `符号面板` · `双向同步` · `智能补全`

左侧符号面板点选、中间居中实时排版、底部语法高亮源码双向同步，内置命令自动补全与 **689 条离线词典**，完全离线流畅渲染。

### 04 · CLOUD OCR — *截图一框，公式秒出。*
> `切页框选` · `剪贴板识别` · `自定义 API`

PDF 文献与课件里的多重积分和矩阵，一框还原为可编辑 LaTeX。内置官方云识别开箱即用（空图自动退还额度，按需补充的次数包永不过期），亦支持私有 API。

### 05 · LEGACY TAKEOVER — *旧公式，双击接管。*
> `MathType` · `AxMath` · `原位升级`

老论文与旧课件中遗留的 MathType、AxMath 公式无需重敲，双击直接解析接管，原位升级为高清矢量公式并尽量保留原有位置、大小与层级。（纯图片公式无法逆向提取时原样保留不破坏文档。）

### 06 · CROSS-PLATFORM — *Mac 写，Windows 接着改。*
> `macOS` · `Windows` · `零乱码协作`

同一份 Word 或 PowerPoint 跨系统流转，双击公式无缝继续编辑；发给未装插件的导师和审稿人同样高清印刷级矢量、零乱码。

---

## 真实界面与效果预览

### 双向实时编辑器 & 截图云 OCR

| 双向实时 LaTeX 编辑器 | 内置截图云 OCR 识图 |
| :---: | :---: |
| ![TeXEq 实时 LaTeX 编辑器](docs/showcase/latex-editor-live.png) | ![TeXEq 云端 OCR 识别结果](docs/showcase/ocr-result-live.png) |
| 居中实时排版预览 + 底部语法高亮源码双向同步 | 框选 PDF / 课件公式，秒出干净可编辑 LaTeX |

### 符号面板 & 公式库

| 分类符号面板 | 常用公式模板库 |
| :---: | :---: |
| ![TeXEq 符号面板](docs/showcase/tools-symbols.webp) | ![TeXEq 公式库](docs/showcase/formula-library.webp) |
| 29 类 689 条离线符号与算子，可搜可点 | 科研常用结构一键插入，效率翻倍 |

### Word & PowerPoint 原生集成

| PowerPoint 真 SVG 矢量公式 | Word 行内 / 行间 / 编号公式 |
| :---: | :---: |
| ![PowerPoint 中的 TeXEq 选项卡与 SVG 公式](docs/powerpoint.png) | ![Word 中的 TeXEq 选项卡与三种公式](docs/word.png) |
| 真正矢量图形，大屏投影无限放大不失真 | 原生排版基线齐平，支持统一编号与交叉引用 |

### OCR 通道配置 & 偏好设置

| 官方云 OCR & 自定义 API | 偏好设置与设备管理 |
| :---: | :---: |
| ![TeXEq OCR 接口配置](docs/showcase/ocr-provider.webp) | ![TeXEq 设置界面](docs/showcase/settings.png) |
| 免配 Key 开箱即用，也支持接入私有 OCR 服务 | 字号、编号格式、换机授权一站式管理 |

---

## 系统兼容性

| 项目 | macOS | Windows |
| --- | --- | --- |
| 操作系统 | macOS 15（Sequoia）及以上 | Windows 10 / 11 |
| 芯片架构 | Apple 芯片（`arm64`） | 三架构通用版（`x64` / `ARM64` / `x86`） |
| 宿主软件 | Microsoft Word / PowerPoint 2019 / 2021 / 365（桌面版） | Microsoft Word / PowerPoint 2019 / 2021 / 365（桌面版） |
| 安装包签名 | **Apple Developer ID 签名与官方公证 `.pkg`** | 通用 `.exe` 安装程序 |
| 排版引擎 | 内置 KaTeX（完全离线，无需安装 TeX 发行版） | 内置 KaTeX（完全离线，无需安装 TeX 发行版） |

## 下载与安装（v3.1.0）

- **GitHub Releases**：[v3.1.0 发布页](https://github.com/Rancho-123/texeq/releases/tag/v3.1.0)
- **macOS（Apple 公证签名）**：[TeXEq-3.1.0-SigmaX.pkg](https://github.com/Rancho-123/texeq/releases/download/v3.1.0/TeXEq-3.1.0-SigmaX.pkg) · [官网高速下载](https://texeq.aiyance.wang/api/download/TeXEq-3.1.0-SigmaX.pkg)
- **Windows（三架构通用版）**：[TeXEq-3.1.0-Windows-Universal.exe](https://github.com/Rancho-123/texeq/releases/download/v3.1.0/TeXEq-3.1.0-Windows-Universal.exe) · [官网高速下载](https://texeq.aiyance.wang/api/download/TeXEq-3.1.0-Windows-Universal.exe)

详细安装步骤、SHA-256 校验与常见问题排查见 [docs/INSTALL.md](docs/INSTALL.md)。

## 试用、买断与高校公益免费

- **15 天全功能免费试用**：下载即用，不注册、不填表。
- **标准买断授权 — ¥25（一次性买断，无订阅）**：
  - 同时激活 **2 台设备**（**Mac 与 Windows 通用**，客户端支持自助换机解绑）。
  - 永久可用，含 5 年更新权益。
- **高校师生 3 年免费公益授权（¥0）**：
  - 支持全球 `.edu.cn` / `.ac.cn` / `.edu` / `.ac.uk` 等高校与科研院所邮箱，在 [官网定价区](https://texeq.aiyance.wang/#pricing) 输入邮箱即可免费领取 3 年教育授权码。
- **官方云 OCR 次数包**：按需补充、永不过期；交流群内亦不定期发放 OCR 兑换码。

> *「TeXEq 坚持不搞按年订阅——¥25 只为分摊服务器与云端识图成本，所有在校师生凭教育邮箱一律免费用三年。」*

## 关于本仓库

本仓库为 TeXEq 的**公开发布、文档与问题反馈渠道**。

- **TeXEq 为闭源商业软件**，本仓库不公开源代码。
- 许可条款见 [LICENSE.md](LICENSE.md) 与 [官网用户协议](https://texeq.aiyance.wang/legal.html)。
- 反馈与建议：欢迎提交 [Issues](https://github.com/Rancho-123/texeq/issues) 或发送邮件至 <rancholab@126.com>。

## 相关链接

- 官方网站（中文）：<https://texeq.aiyance.wang>
- 官方网站（English）：<https://texeq.aiyance.wang/en.html>
- Releases 下载：<https://github.com/Rancho-123/texeq/releases/latest>
- 常见问题：<https://texeq.aiyance.wang/faq.html>
- 更新日志：[CHANGELOG.md](CHANGELOG.md)
- 用户协议与隐私：<https://texeq.aiyance.wang/legal.html>

---

*TeXEq 为独立开发软件，与 MathType、AxMath 官方无关联。MathType、AxMath 为其各自权利人的商标。*
