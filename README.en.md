# 3D Topographic Relief of the USA

[简体中文](README.md)

A Chinese-language 3D terrain visualization of the United States, delivered as a single HTML file. The interface displays U.S. terrain, state selection, and several landform details.

[![Download v1.0.0](https://img.shields.io/badge/下载-v1.0.0-2563eb)](https://github.com/Denxer6/Topographic-Relief-of-the-USA/releases/latest)
[![Single-file HTML](https://img.shields.io/badge/Delivery-Single%20HTML%20file-0f766e)](https://github.com/Denxer6/Topographic-Relief-of-the-USA/releases/latest/download/index.html)

> **Current release method:** Download `usa-topographic-v3.html` from the Release and open it in a browser.
## Demo video

[Download the U.S. 3D terrain demo video (MP4)](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/topographic-relief-usa-demo.mp4)

> This video is a screen recording demonstrating the project.

## Version downloads

The eight supplied HTML versions are included in the [v1.0.0 Release](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/tag/v1.0.0). The checksums in the table are for the original downloaded bytes. The version originally named V4 remains the default `usa-topographic-v3.html`, but is grouped into the R series based on its actual interface; the other versions have separate filenames. Versions within the same series are iterations; different series are distinct visual works.

## Series guide

Based on the actual interfaces and the user's confirmed version assignments, the eight versions are grouped into three series: X, R, and V.

### X series: X-160FPS

The X series has one version: X-160FPS.

![Actual interface screenshot of the X-160FPS version in the X series](assets/screenshots/x-160fps.png)

*Figure: Actual interface screenshot of the X series' only version, X-160FPS.*

### R series: R0-nightlight, R1, R2, and the original V4

The R series contains four versions: R0-nightlight, R1, R2, and usa-topographic-v3.

| R0-nightlight | R1 |
| --- | --- |
| ![Actual interface screenshot of R0-nightlight in the R series](assets/screenshots/r0-nightlight.png) | ![Actual interface screenshot of R1 in the R series](assets/screenshots/r1.png) |

| R2 | Original V4 (R-series default entry) |
| --- | --- |
| ![Actual interface screenshot of R2 in the R series](assets/screenshots/r2.png) | ![Actual screenshot of the file originally named V4, classified in the R series based on its interface](assets/screenshots/r4-v4-original.png) |

*Figure: Actual interface screenshots of the four R-series versions. The original V4 Release asset and filename remain unchanged.*

### V series: V0, V1, V2

The V series contains V0, V1, and V2. Static inspection did not find references to external scripts in these three files.

| V0 | V1 | V2 |
| --- | --- | --- |
| ![Actual interface screenshot of V0 in the V series](assets/screenshots/v0.png) | ![Actual interface screenshot of V1 in the V series](assets/screenshots/v1.png) | ![Actual interface screenshot of V2 in the V series](assets/screenshots/v2.png) |

*Figure: Actual interface screenshots of the three V-series versions.*

## Version manifest and checksums

| Source version | Download | Size (bytes) | SHA-256 |
| --- | --- | ---: | --- |
| X-160FPS (X series) | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-x-160fps.html) | 8,470,471 | `0207622A8BABD391BBD278BBCC6EC271931EBD3998751A1F869240B1D657DE59` |
| R0-nightlight | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r0-nightlight.html) | 4,919,009 | `90433E755EF25904E04DB18B0734BC572CEE800280AC23E13B7CE56A78393E76` |
| R1 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r1.html) | 8,293,253 | `8E5720E09F9558E03F67DF01A58BEDE43DD59787D5E0ADD695BA4D92D6F17AC8` |
| R2 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-r2.html) | 11,428,430 | `FD167FA123186727CA6C3C132EFC22649A415530D99888FDD13FCCF3E1E0C8AA` |
| R4 (original V4, R-series default) | [index.html](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/index.html) | 31,575,429 | `C43BEEA0ADD26867B957C344E21AD3E1BA6E8EC1A7FDCEA8228352AB5621C9B1` |
| V0 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v0.html) | 6,397,255 | `502C9A759564C2B0E4906DBF6F9ACB912BCC654C3941E8DA2B36E113CFD3C06B` |
| V1 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v1.html) | 6,398,524 | `8A2B0257252E20177763FFE35A92FEC3D4CA522E4A71CF8EAE69EAD71B480A18` |
| V2 | [HTML](https://github.com/mymelina/Topographic-Relief-of-the-USA/releases/download/v1.0.0/usa-topographic-v2.html) | 6,425,796 | `52335EA690CDE95A17C9A68461B0F10945660F1C684D4D2031CAA560DB5CB07C` |

## Project overview

The main program is [`index.html`](index.html) in the repository root, about 31.6 MB. Static inspection shows that it places the interface code, styles, and a large amount of embedded data in one file; the main code includes React 19.2.6 and Three.js r187. The HTML also references an external Cloudflare Web Analytics script.

```mermaid
flowchart LR
    A[Download index.html] --> B[Modern desktop browser]
    B --> C[React interface]
    C --> D[Three.js and WebGL terrain view]
    C --> E[State selection, view, and display controls]
    B -.Loaded when online.-> F[Cloudflare Web Analytics]
```

The diagram above is based on the HTML's static structure.

## Interface feature clues

| Feature | Clues in the source file |
| --- | --- |
| U.S. terrain and state selection | State codes, FIPS fields, and code that focuses/zooms after a state is selected |
| 3D view | Three.js, WebGL renderer, camera, and rotation/zoom controls |
| Sunlight appearance | “Sun / Moon” toggle and copy describing linked sunlight behavior |
| Landform information | Terrain profile tool, landform locations, and labeled elevations |
| Export and display | PNG export code, “Export standalone HTML,” terrain quality, and reset controls |
| Water network display | The interface mentions a water network; its quantity and geographic accuracy have not been verified |

## Download and run

1. Download `usa-topographic-v3.html` from [GitHub Releases](https://github.com/Denxer6/Topographic-Relief-of-the-USA/releases/latest).
2. Open the file in a modern desktop browser with WebGL support. If the browser restricts local-file features or the page does not display correctly, you can start a temporary static server in the file's directory:

   ```sh
   python -m http.server 8000
   ```

   Then visit <http://localhost:8000/>. This command only serves static files and does not install project dependencies.
3. To verify the downloaded file, calculate its SHA-256 and compare it with the value below.

**Runtime requirements (based on static inspection; not tested):** A modern browser, a graphics environment with WebGL enabled, and sufficient memory and video memory. A desktop device is recommended; compatibility across browsers, operating systems, graphics cards, and mobile devices has not been verified.

## Files and checksums

| File | Description |
| --- | --- |
| [`index.html`](index.html) | Original HTML supplied by the user, preserved byte-for-byte |
| [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | License texts for identified React and Three.js components |

- File size: `31,575,429` bytes (about 30.1 MiB / 31.6 MB)
- SHA-256: `C43BEEA0ADD26867B957C344E21AD3E1BA6E8EC1A7FDCEA8228352AB5621C9B1`
- Direct download: [`index.html` (GitHub Release)](https://github.com/Denxer6/Topographic-Relief-of-the-USA/releases/latest/download/index.html)

Checksum examples:

```powershell
Get-FileHash .\index.html -Algorithm SHA256
```

```sh
shasum -a 256 index.html
```

## Data, limitations, and compatibility

- The HTML interface states “USGS 4096×2304,” “16-bit USGS,” and “5,147 water-network lines.”
- The page may require substantial graphics resources. Actual frame rate, memory use, rendering, export results, and browser compatibility have not been tested.
- The source files do not provide build scripts, a dependency manifest, tests, an installer, or a server-side API; the project is delivered as HTML files.

## Network and security notes

Static inspection found that the HTML references the Cloudflare Web Analytics script hosted at `static.cloudflareinsights.com`. When opened online, the browser requests this external script; its network behavior and data handling are subject to Cloudflare's services and policies. Actual requests or collected data were not verified in browser developer tools.

The files contain substantial embedded JavaScript. This release was only statically inspected; the program was not executed, sandboxed, or security-audited.

## Licensing and sources

React 19.2.6 and Three.js r187 were identified in the embedded code; the corresponding MIT license texts are in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). These third-party notices are based on identifiable version markers and are not a complete software bill of materials.

## Disclaimer

This project is for visualization and educational exploration only. It is not for navigation, engineering, emergency response, surveying, or any other use requiring precise geographic data. Terrain, place names, elevations, and water-network information may be inaccurate, incomplete, or unverified. The project is provided “as is,” without express or implied warranties.