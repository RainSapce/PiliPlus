<div align="center">
    <img width="200" height="200" src="assets/images/logo/logo.png" alt="PiliPlus logo">
    <h1>PiliPlus</h1>
</div>

<div align="center">

[中文](README.md) | English

![GitHub repo size](https://img.shields.io/github/repo-size/RainSapce/PiliPlus)
![GitHub Repo stars](https://img.shields.io/github/stars/RainSapce/PiliPlus)
![GitHub all releases](https://img.shields.io/github/downloads/RainSapce/PiliPlus/total)

</div>

<div align="center">
    <p>A third-party Bilibili client built with Flutter</p>

<img src="assets/screenshots/510shots_so.png" width="32%" alt="PiliPlus mobile screenshot" />
<img src="assets/screenshots/174shots_so.png" width="32%" alt="PiliPlus mobile screenshot" />
<img src="assets/screenshots/850shots_so.png" width="32%" alt="PiliPlus mobile screenshot" />
<br/>
<img src="assets/screenshots/main_screen.png" width="96%" alt="PiliPlus desktop screenshot" />
<br/>
</div>

<br/>

## Download

Download a build from [Releases](https://github.com/RainSapce/PiliPlus/releases), or clone the repository and build it locally.

### Windows arm64

The ARM64 portable build is produced by [win_arm64.yml](.github/workflows/win_arm64.yml) on a native ARM64 runner and published to [win-arm64-autobuild](https://github.com/RainSapce/PiliPlus/releases/tag/win-arm64-autobuild). Its media libraries (mpv/ANGLE) are ARM64 builds; all EXE/DLL files and the AOT snapshot are architecture-checked during packaging.

```powershell
# Download and extract PiliPlus_windows_*_arm64_portable.zip
.\piliplus.exe
```

### Linux arm64

The arm64 (aarch64) `.deb` is built automatically by [linux_arm64.yml](.github/workflows/linux_arm64.yml) and published to [arm64-autobuild](https://github.com/RainSapce/PiliPlus/releases/tag/arm64-autobuild). It bundles Noto Sans CJK SC + Noto Color Emoji and fontconfig fallback rules so Chinese text and emoji render correctly on custom Linux distributions (e.g. tablet Linux).

```bash
sudo apt install ./PiliPlus_linux_*_arm64.deb
```

## Disclaimer

PiliPlus is a personal project developed for educational purposes, intended only for learning and testing. Please delete it within 24 hours of downloading.
All APIs used were collected from the official website. This project does not provide any cracked content.

Credit to the original project: [guozhigq/pilipala](https://github.com/guozhigq/pilipala).
Credit to the upstream project: [orz12/PiliPalaX](https://github.com/orz12/PiliPalaX).
This repository makes more extensive changes. Thank you to the original authors for sharing their work as open source.

Thank you for using PiliPlus.

## Acknowledgements

- [bilibili-API-collect](https://github.com/SocialSisterYi/bilibili-API-collect)
- [flutter_meedu_videoplayer](https://github.com/zezo357/flutter_meedu_videoplayer)
- [media-kit](https://github.com/media-kit/media-kit)
- [dio](https://pub.dev/packages/dio)
- And others

## Star History

<a href="https://star-history.dera.page/#RainSapce/PiliPlus&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://star-history.dera.page/svg?repos=RainSapce/PiliPlus&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://star-history.dera.page/svg?repos=RainSapce/PiliPlus&type=Date" />
   <img alt="Star History Chart" src="https://star-history.dera.page/svg?repos=RainSapce/PiliPlus&type=Date" />
 </picture>
</a>
