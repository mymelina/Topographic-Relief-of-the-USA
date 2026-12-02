# 美国三维地势图 · 3D Topographic Relief of the USA

一个中文界面的美国三维地形可视化项目，以单个 HTML 文件交付。界面展示美国地形、州选择和若干地貌信息；项目的地图数据、兼容性与运行效果尚未经过独立验证。

[![下载 v1.0.0](https://img.shields.io/badge/下载-v1.0.0-2563eb)](https://github.com/Denxer6/Topographic-Relief-of-the-USA/releases/latest)
[![单文件 HTML](https://img.shields.io/badge/交付-单文件%20HTML-0f766e)](https://github.com/Denxer6/Topographic-Relief-of-the-USA/releases/latest/download/index.html)

> **当前发布方式：**下载 Release 中的 `index.html` 后在浏览器打开。本仓库没有启用 GitHub Pages，也不宣称提供在线演示。
## 演示视频

[下载美国三维地形图演示视频（MP4）](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/topographic-relief-usa-demo.mp4)

> 视频为项目演示录屏；发布时保留原始文件字节，不代表运行兼容性或地形数据已独立验证。

## 版本下载

已将提供的 8 个 HTML 版本收录在 [v1.0.0 Release](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/tag/v1.0.0)。表中校验值针对下载文件的原始字节；原文件名为 V4 的版本仍是默认 `index.html`，但按实际界面归入 R 系列，其余版本使用独立文件名。版本名称沿用源文件标记；除静态检查外，未独立验证各版本的功能差异。

## 系列导览

八个版本按实际界面及用户确认的版本归属分为 X、R、V 三个系列。以下截图均来自用户提供的真实界面截图，不代表已实测帧率、兼容性或功能差异。

### X 系列：X-160FPS

X 系列只有 X-160FPS 一个版本。静态检查未发现外部脚本；“160FPS”来自源文件名，本项目未实测帧率，不据此宣称实际性能。

![X 系列 X-160FPS 版本的真实界面截图](assets/screenshots/x-160fps.png)

*图：X 系列唯一版本 X-160FPS 的真实界面截图。*

### R 系列：R0-nightlight、R1、R2、原 V4

R 系列包含四个版本：R0-nightlight、R1、R2，以及源文件名为 V4、实际归入 R 系列的默认 `index.html`。静态检查发现 R1、R2 和原 V4 引用了 Cloudflare Web Analytics，R0-nightlight 未发现外部脚本。

| R0-nightlight | R1 |
| --- | --- |
| ![R 系列 R0-nightlight 真实界面截图](assets/screenshots/r0-nightlight.png) | ![R 系列 R1 真实界面截图](assets/screenshots/r1.png) |

| R2 | 原 V4（R 系列默认入口） |
| --- | --- |
| ![R 系列 R2 真实界面截图](assets/screenshots/r2.png) | ![原 V4 文件名但按实际界面归为 R 系列的真实截图](assets/screenshots/r4-v4-original.png) |

*图：R 系列四个版本的真实界面截图。原 V4 的 Release 资产名和文件名保持不变。*

### V 系列：V0、V1、V2

V 系列包含三个版本：V0、V1 和 V2。静态检查未发现这三个文件引用外部脚本。

| V0 | V1 | V2 |
| --- | --- | --- |
| ![V 系列 V0 真实界面截图](assets/screenshots/v0.png) | ![V 系列 V1 真实界面截图](assets/screenshots/v1.png) | ![V 系列 V2 真实界面截图](assets/screenshots/v2.png) |

*图：V 系列三个版本的真实界面截图。*

## 版本清单与校验

| 源版本 | 下载 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| X-160FPS（X 系列） | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-x-160fps.html) | 8,470,471 | `0207622A8BABD391BBD278BBCC6EC271931EBD3998751A1F869240B1D657DE59` |
| R0-nightlight | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r0-nightlight.html) | 4,919,009 | `90433E755EF25904E04DB18B0734BC572CEE800280AC23E13B7CE56A78393E76` |
| R1 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r1.html) | 8,293,253 | `8E5720E09F9558E03F67DF01A58BEDE43DD59787D5E0ADD695BA4D92D6F17AC8` |
| R2 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r2.html) | 11,428,430 | `FD167FA123186727CA6C3C132EFC22649A415530D99888FDD13FCCF3E1E0C8AA` |
| R4（原 V4，R 系列默认） | [index.html](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/index.html) | 31,575,429 | `C43BEEA0ADD26867B957C344E21AD3E1BA6E8EC1A7FDCEA8228352AB5621C9B1` |
| V0 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v0.html) | 6,397,255 | `502C9A759564C2B0E4906DBF6F9ACB912BCC654C3941E8DA2B36E113CFD3C06B` |
| V1 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v1.html) | 6,398,524 | `8A2B0257252E20177763FFE35A92FEC3D4CA522E4A71CF8EAE69EAD71B480A18` |
| V2 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v2.html) | 6,425,796 | `52335EA690CDE95A17C9A68461B0F10945660F1C684D4D2031CAA560DB5CB07C` |

静态检查发现 R1、R2 和原 V4 引用了 Cloudflare Web Analytics 外部脚本；其他文件中未发现外部脚本引用。此项仅为静态观察，并非运行时网络审计。

## 项目概览

主程序是根目录的 [`index.html`](index.html)，约 31.6 MB。静态检查显示它把界面代码、样式和大量内嵌数据放在同一文件中；主要代码包括 React 19.2.6 与 Three.js r187。该 HTML 还引用 Cloudflare Web Analytics 外部脚本，因此并非完全不联网的文件。

```mermaid
flowchart LR
    A[下载 index.html] --> B[现代桌面浏览器]
    B --> C[React 界面]
    C --> D[Three.js 与 WebGL 地形视图]
    C --> E[州选择、视角与显示控制]
    B -.联网时加载.-> F[Cloudflare Web Analytics]
```

上图根据 HTML 的静态结构绘制，不是运行截图。由于没有在浏览器中执行该文件，本仓库不提供伪造的应用截图或经过验证的在线预览。

## 界面功能线索

源文件中可以看到以下界面文案和实现线索。它们说明文件中**声称提供**这些功能，但不代表已经完成运行或数据准确性测试：

| 功能 | 源文件中的线索 |
| --- | --- |
| 美国地形与州选择 | 州代码、FIPS 字段、选择州后定位/放大的代码 |
| 三维视角 | Three.js、WebGL 渲染器、相机和旋转/缩放控制 |
| 日照外观 | “Sun / Moon”切换及日照联动文案 |
| 地貌信息 | 地形剖面工具、地貌地点及标注的海拔 |
| 导出与显示 | PNG 导出代码、“导出独立 HTML”、地形画质和复位控件 |
| 水系显示 | 界面文案提及水网；其数量与地理准确性未核实 |

## 下载与运行

1. 从 [GitHub Releases](https://github.com/Denxer6/Topographic-Relief-of-the-USA/releases/latest) 下载 `index.html`。
2. 在支持 WebGL 的现代桌面浏览器中打开文件。若浏览器限制本地文件功能或页面无法正常显示，可在文件所在目录启动临时静态服务器：

   ```sh
   python -m http.server 8000
   ```

   然后访问 <http://localhost:8000/>。该命令仅提供静态文件服务，不会安装项目依赖。
3. 如需校验下载文件，请先计算 SHA-256，并与下方值比较。

**运行要求（基于静态检查，未实测）：**现代浏览器、启用 WebGL 的图形环境，以及足够的内存和显存。建议使用桌面设备；不同浏览器、操作系统、显卡和移动设备上的兼容性尚未验证。

## 文件与校验

| 文件 | 说明 |
| --- | --- |
| [`index.html`](index.html) | 用户提供的原始 HTML，逐字节保留 |
| [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | 已识别的 React 与 Three.js 许可文本 |

- 文件大小：`31,575,429` 字节（约 30.1 MiB / 31.6 MB）
- SHA-256：`C43BEEA0ADD26867B957C344E21AD3E1BA6E8EC1A7FDCEA8228352AB5621C9B1`
- 直接下载：[index.html（GitHub Release）](https://github.com/Denxer6/Topographic-Relief-of-the-USA/releases/latest/download/index.html)

校验示例：

```powershell
Get-FileHash .\index.html -Algorithm SHA256
```

```sh
shasum -a 256 index.html
```

## 数据、限制与兼容性

- HTML 界面写有“USGS 4096×2304”“16-bit USGS”及“5,147 条水网”等说明。本项目没有独立核验数据来源、分辨率、处理方式、数量或地理精度；这些只是源文件中的标签，不应视为官方认证或测绘成果。
- 页面可能需要较多图形资源。实际帧率、内存占用、渲染效果、导出结果及浏览器兼容性均未测试。
- 源文件未提供构建脚本、依赖清单、测试、安装器或服务器端 API；项目交付的是 HTML 文件。
- 当前没有 GitHub Pages 部署、在线演示、安装器或单独截图。

## 网络与安全提示

静态检查发现 HTML 引用了 `static.cloudflareinsights.com` 上的 Cloudflare Web Analytics 脚本。联网打开时，浏览器会请求该外部脚本；其网络行为与数据处理受 Cloudflare 服务及其政策约束。没有在浏览器开发者工具中验证实际请求或收集的数据。

文件包含大量内嵌 JavaScript。本次发布只做了静态检查，没有执行、沙箱运行或安全审计该程序。请仅在你信任文件来源时打开；不要把它当作经过安全审计的软件，也不要将敏感信息输入到页面中。

## 许可与来源

已从内嵌代码识别到 React 19.2.6 和 Three.js r187；相应 MIT 许可文本见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。这只是根据可识别的版本标记整理的第三方声明，并非完整软件物料清单。

原始 HTML 没有声明本项目自身的许可证，也没有标注地形/水系数据的明确来源或授权。仓库不会据此授予对原始项目代码或内嵌数据的额外使用权；在复用、修改或再分发前，请自行确认相关权利与数据许可。项目不隶属于或受美国地质调查局（USGS）、NASA 或其他政府机构认可。

## 免责声明

本项目仅用于可视化和教育探索，不用于导航、工程、应急响应、测绘或其他需要精确地理数据的用途。地形、地名、海拔和水系信息可能不准确、不完整或未经验证。项目按“现状”提供，不附带任何明示或默示保证。
