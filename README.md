# 美国三维地势图 · 3D Topographic Relief of the USA

[简体中文](#中文) · [English](#english)

## 中文

美国地形交互式可视化项目，以独立 HTML 文件交付。界面展示美国地形、州选择、三维视角控件及若干地貌信息；8 个版本分为 X、R、V 三个系列。系列仅用于版本归类，不代表已验证的性能或精度差异。

**快速入口：** [观看演示视频（MP4）](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/topographic-relief-usa-demo.mp4) · [获取全部 8 个 HTML 版本（v1.0.0 Release）](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/tag/v1.0.0) · [下载主版本 HTML（原 V4/R4）](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v3.html)

### 目录

[演示视频](#演示视频) · [系列与版本](#系列与版本) · [Release 下载与校验](#release-下载与校验) · [下载与运行](#下载与运行) · [项目结构、数据与网络](#项目结构数据与网络) · [许可与免责声明](#许可使用限制与免责声明)

### 演示视频

[观看/下载美国三维地形图演示视频（MP4）](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/topographic-relief-usa-demo.mp4)。这是项目演示录屏，不代表性能或地理精度测试结果。

### 下载与运行

1. 从 [v1.0.0 Release](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/tag/v1.0.0) 选择并下载所需 HTML 版本；下方版本表也提供逐个下载链接。
2. 在启用 WebGL 的现代桌面浏览器中打开下载文件。若浏览器限制本地文件功能或页面无法正常显示，可在文件所在目录启动临时静态服务器：

   ```sh
   python -m http.server 8000
   ```

   然后访问 `http://localhost:8000/<下载的文件名>`。该命令只提供静态文件服务，不会安装项目依赖。
3. 如需验证文件完整性，计算 SHA-256 并与版本表中的值比较。

运行环境要求基于静态检查，未经兼容性实测；不同浏览器、操作系统、显卡和移动设备上的兼容性，以及实际帧率、内存/显存占用、渲染和导出结果均未验证。

**注意事项：** 页面中提及的地形数据来源与数量未独立核实；R1、R2 和原 V4/R4 在线打开时可能请求 Cloudflare Web Analytics 外部脚本；仓库未另行声明项目级许可。本项目不适用于依赖精确地理数据的用途。详见[数据与网络限制](#项目结构数据与网络)和[许可说明](#许可使用限制与免责声明)。

### 系列与版本

| 系列 | 版本（数量） |
| --- | --- |
| X | X-160FPS（1） |
| R | R0-nightlight、R1、R2、原 V4/R4（4） |
| V | V0、V1、V2（3） |

**X 系列：X-160FPS（1 个版本）**

![X 系列 X-160FPS 版本的真实界面截图](assets/screenshots/x-160fps.png)

*X 系列版本的真实界面截图。*

**R 系列：R0-nightlight、R1、R2、原 V4/R4（4 个版本）**

| R0-nightlight | R1 |
| --- | --- |
| ![R 系列 R0-nightlight 真实界面截图](assets/screenshots/r0-nightlight.png) | ![R 系列 R1 真实界面截图](assets/screenshots/r1.png) |

| R2 | 原 V4/R4（R 系列） |
| --- | --- |
| ![R 系列 R2 真实界面截图](assets/screenshots/r2.png) | ![原 V4、归入 R 系列的真实界面截图](assets/screenshots/r4-v4-original.png) |

*R 系列四个版本的真实界面截图。原 V4 的 Release 资产文件名保留为 `usa-topographic-v3.html`。*

**V 系列：V0、V1、V2（3 个版本）**

| V0 | V1 | V2 |
| --- | --- | --- |
| ![V 系列 V0 真实界面截图](assets/screenshots/v0.png) | ![V 系列 V1 真实界面截图](assets/screenshots/v1.png) | ![V 系列 V2 真实界面截图](assets/screenshots/v2.png) |

*V 系列三个版本的真实界面截图。*

### Release 下载与校验

所有版本及演示视频均可从 [v1.0.0 Release](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/tag/v1.0.0) 下载。表中校验值针对 Release 中下载文件的原始字节。原 V4/R4 的 Release 资产名为 `usa-topographic-v3.html`。

| 系列 / 源版本 | Release 下载 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| X — X-160FPS | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-x-160fps.html) | 8,470,471 | `0207622A8BABD391BBD278BBCC6EC271931EBD3998751A1F869240B1D657DE59` |
| R — R0-nightlight | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r0-nightlight.html) | 4,919,009 | `90433E755EF25904E04DB18B0734BC572CEE800280AC23E13B7CE56A78393E76` |
| R — R1 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r1.html) | 8,293,253 | `8E5720E09F9558E03F67DF01A58BEDE43DD59787D5E0ADD695BA4D92D6F17AC8` |
| R — R2 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r2.html) | 11,428,430 | `FD167FA123186727CA6C3C132EFC22649A415530D99888FDD13FCCF3E1E0C8AA` |
| R — 原 V4/R4 | [HTML（Release 文件名：`usa-topographic-v3.html`）](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v3.html) | 31,575,429 | `C43BEEA0ADD26867B957C344E21AD3E1BA6E8EC1A7FDCEA8228352AB5621C9B1` |
| V — V0 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v0.html) | 6,397,255 | `502C9A759564C2B0E4906DBF6F9ACB912BCC654C3941E8DA2B36E113CFD3C06B` |
| V — V1 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v1.html) | 6,398,524 | `8A2B0257252E20177763FFE35A92FEC3D4CA522E4A71CF8EAE69EAD71B480A18` |
| V — V2 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v2.html) | 6,425,796 | `52335EA690CDE95A17C9A68461B0F10945660F1C684D4D2031CAA560DB5CB07C` |

校验示例：

```powershell
Get-FileHash .\usa-topographic-v3.html -Algorithm SHA256
```

```sh
shasum -a 256 usa-topographic-v3.html
```

### 项目结构、数据与网络

仓库根目录的 [`index.html`](index.html) 是主版本文件，大小为 `31,575,429` 字节，SHA-256 为 `C43BEEA0ADD26867B957C344E21AD3E1BA6E8EC1A7FDCEA8228352AB5621C9B1`。静态检查显示页面将界面代码、样式和大量内容放在单个 HTML 中；识别到 React 19.2.6 与 Three.js r187。

界面包含美国地形、州选择、三维视角、日照外观、地形剖面及导出/显示控件等线索。页面文字提及“USGS 4096×2304”“16-bit USGS”及“5,147 条水网”；这些来源、数量和地理准确性未独立核实。

静态检查发现 R1、R2 和原 V4/R4 引用了 `static.cloudflareinsights.com` 上的 Cloudflare Web Analytics 脚本。联网打开这些版本时，浏览器可能请求该外部脚本；实际网络请求和数据处理行为未在浏览器中验证。静态检查没有在其余版本中发现外部脚本引用。

项目以 HTML 文件交付；仓库未提供构建脚本、依赖清单、测试、安装器或服务器端 API。页面可能需要较多图形资源；实际资源需求和兼容性未测试。

### 许可、使用限制与免责声明

仓库中的 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 列出从内嵌代码识别到的 React 19.2.6 和 Three.js r187 的 MIT 许可文本。这些声明并非完整软件物料清单，也不代表对项目中其他代码、数据或素材的许可结论；项目级许可未在仓库中另行声明。

本项目仅用于可视化和教育探索，不用于导航、工程、应急响应、测绘或任何需要精确地理数据的用途。地形、地名、海拔和水系信息可能不准确、不完整或未经验证。项目按“现状”提供，不附带任何明示或默示保证。

## English

An interactive visualization of U.S. terrain, delivered as individual HTML files. The interface presents terrain, state selection, 3D view controls, and some landform information. The eight versions are grouped into three series: X, R, and V. These are version groupings, not verified claims about differences in performance or accuracy.

**Quick links:** [Watch the demo video (MP4)](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/topographic-relief-usa-demo.mp4) · [Get all 8 HTML versions (v1.0.0 Release)](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/tag/v1.0.0) · [Download the main HTML version (original V4/R4)](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v3.html)

### Contents

[Demo video](#demo-video) · [Series and versions](#series-and-versions) · [Release downloads and checksums](#release-downloads-and-checksums) · [Download and run](#download-and-run) · [Data and network](#project-structure-data-and-network) · [Licensing and disclaimer](#licensing-use-limitations-and-disclaimer)

### Demo video

[Watch or download the U.S. 3D terrain demo video (MP4)](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/topographic-relief-usa-demo.mp4). This is a screen recording for demonstration, not a performance or geographic-accuracy test.

### Download and run

1. Choose and download an HTML version from the [v1.0.0 Release](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/tag/v1.0.0); individual download links are also in the version table below.
2. Open the downloaded file in a modern desktop browser with WebGL enabled. If the browser restricts local-file features or the page does not display correctly, start a temporary static server in the file's directory:

   ```sh
   python -m http.server 8000
   ```

   Then visit `http://localhost:8000/<downloaded-filename>`. This command only serves static files; it does not install project dependencies.
3. To verify the file, calculate its SHA-256 and compare it with the version table.

Runtime requirements are based on static inspection and have not been tested for compatibility. Compatibility across browsers, operating systems, graphics cards, and mobile devices—and actual frame rate, memory/video-memory use, rendering, and export results—has not been verified.

**Notes:** The terrain-data sources and counts mentioned in the page have not been independently verified. R1, R2, and the original V4/R4 may request an external Cloudflare Web Analytics script when opened online. The repository does not separately declare a project-wide license. This project is not suitable for uses requiring precise geographic data; see [data and network limitations](#project-structure-data-and-network) and [licensing](#licensing-use-limitations-and-disclaimer).

### Series and versions

| Series | Versions (count) |
| --- | --- |
| X | X-160FPS (1) |
| R | R0-nightlight, R1, R2, original V4/R4 (4) |
| V | V0, V1, V2 (3) |

**X series: X-160FPS (1 version)**

![Actual interface screenshot of the X-160FPS version in the X series](assets/screenshots/x-160fps.png)

*Actual interface screenshot of the X-series version.*

**R series: R0-nightlight, R1, R2, and the original V4/R4 (4 versions)**

| R0-nightlight | R1 |
| --- | --- |
| ![Actual interface screenshot of R0-nightlight in the R series](assets/screenshots/r0-nightlight.png) | ![Actual interface screenshot of R1 in the R series](assets/screenshots/r1.png) |

| R2 | Original V4/R4 (R series) |
| --- | --- |
| ![Actual interface screenshot of R2 in the R series](assets/screenshots/r2.png) | ![Actual interface screenshot of the original V4, classified in the R series](assets/screenshots/r4-v4-original.png) |

*Actual interface screenshots of the four R-series versions. The original V4 Release asset retains the filename `usa-topographic-v3.html`.*

**V series: V0, V1, V2 (3 versions)**

| V0 | V1 | V2 |
| --- | --- | --- |
| ![Actual interface screenshot of V0 in the V series](assets/screenshots/v0.png) | ![Actual interface screenshot of V1 in the V series](assets/screenshots/v1.png) | ![Actual interface screenshot of V2 in the V series](assets/screenshots/v2.png) |

*Actual interface screenshots of the three V-series versions.*

### Release downloads and checksums

All versions and the demo video are available from the [v1.0.0 Release](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/tag/v1.0.0). Checksums below are for the original bytes of the downloaded Release files. The original V4/R4 Release asset is named `usa-topographic-v3.html`.

| Series / source version | Release download | Size (bytes) | SHA-256 |
| --- | --- | ---: | --- |
| X — X-160FPS | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-x-160fps.html) | 8,470,471 | `0207622A8BABD391BBD278BBCC6EC271931EBD3998751A1F869240B1D657DE59` |
| R — R0-nightlight | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r0-nightlight.html) | 4,919,009 | `90433E755EF25904E04DB18B0734BC572CEE800280AC23E13B7CE56A78393E76` |
| R — R1 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r1.html) | 8,293,253 | `8E5720E09F9558E03F67DF01A58BEDE43DD59787D5E0ADD695BA4D92D6F17AC8` |
| R — R2 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r2.html) | 11,428,430 | `FD167FA123186727CA6C3C132EFC22649A415530D99888FDD13FCCF3E1E0C8AA` |
| R — original V4/R4 | [HTML (Release filename: `usa-topographic-v3.html`)](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v3.html) | 31,575,429 | `C43BEEA0ADD26867B957C344E21AD3E1BA6E8EC1A7FDCEA8228352AB5621C9B1` |
| V — V0 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v0.html) | 6,397,255 | `502C9A759564C2B0E4906DBF6F9ACB912BCC654C3941E8DA2B36E113CFD3C06B` |
| V — V1 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v1.html) | 6,398,524 | `8A2B0257252E20177763FFE35A92FEC3D4CA522E4A71CF8EAE69EAD71B480A18` |
| V — V2 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v2.html) | 6,425,796 | `52335EA690CDE95A17C9A68461B0F10945660F1C684D4D2031CAA560DB5CB07C` |

Checksum examples:

```powershell
Get-FileHash .\usa-topographic-v3.html -Algorithm SHA256
```

```sh
shasum -a 256 usa-topographic-v3.html
```

### Project structure, data, and network

The root [`index.html`](index.html) is the main version file, at `31,575,429` bytes with SHA-256 `C43BEEA0ADD26867B957C344E21AD3E1BA6E8EC1A7FDCEA8228352AB5621C9B1`. Static inspection shows that the page packages interface code, styles, and substantial content in one HTML file; React 19.2.6 and Three.js r187 were identified.

The interface contains clues for U.S. terrain, state selection, 3D view, sunlight appearance, terrain profiles, and export/display controls. The page text mentions “USGS 4096×2304,” “16-bit USGS,” and “5,147 water-network lines”; these sources, counts, and geographic accuracy have not been independently verified.

Static inspection found references in R1, R2, and the original V4/R4 to the Cloudflare Web Analytics script hosted at `static.cloudflareinsights.com`. When these versions are opened online, the browser may request that external script; actual network requests and data handling were not verified in a browser. Static inspection did not find external script references in the other versions.

The project is delivered as HTML files; the repository provides no build scripts, dependency manifest, tests, installer, or server-side API. The page may require substantial graphics resources; actual resource requirements and compatibility have not been tested.

### Licensing, use limitations, and disclaimer

[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) contains MIT license text for React 19.2.6 and Three.js r187, identified in the embedded code. These notices are not a complete software bill of materials and do not determine the licensing of other code, data, or assets in the project; no project-wide license is separately declared in the repository.

This project is for visualization and educational exploration only. Do not use it for navigation, engineering, emergency response, surveying, or any other purpose requiring precise geographic data. Terrain, place names, elevations, and water-network information may be inaccurate, incomplete, or unverified. The project is provided “as is,” without express or implied warranties.
