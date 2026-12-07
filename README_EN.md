# GuoHe Short Drama Downloader (Hongguo / Hema / Xifan)

[简体中文](README.md) | [繁體中文](README_TW.md) | **English**

![Release](https://img.shields.io/github/v/release/lingxiaoyiyu-hub/hongguo-duanju-download?label=Release)
![Downloads](https://img.shields.io/github/downloads/lingxiaoyiyu-hub/hongguo-duanju-download/total?label=Downloads)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078d4)

> A portable Windows desktop client for searching, streaming, and batch-downloading Chinese short dramas & motion comics from **Hongguo (红果)**, **Hema (河马)**, and **Xifan (西饭)**. Supports **watermark-free 1080p MP4 batch downloads**, **automatic CENC / ByteVC2 decryption & hardware-accelerated transcoding**, **share-link parsing**, **release calendar & auto-monitoring**, and **built-in playback**. Single executable, zero installation, free trial included.

![GuoHe Short Drama Downloader Main UI](assets/xdown_main.png)

## 🎬 Feature Walkthrough

![GuoHe Short Drama Downloader Demo](assets/demo.gif)

## ⬇ Download

**[Download GuoHe_v2.3.8.exe (GitHub Releases)](https://github.com/lingxiaoyiyu-hub/hongguo-duanju-download/releases/download/v2.3.8/GuoHe_v2.3.8.exe)**
(172.5 MB | Windows 10/11 64-bit | Portable single-file `.exe`)

> Alternative direct mirror (ModelScope): [GuoHe_v2.3.8.exe](https://www.modelscope.cn/models/lingxiaoyiyu/xdown-releases/resolve/master/%E6%9E%9C%E6%A0%B8%E7%9F%AD%E5%89%A7%E4%B8%8B%E8%BD%BD_v2.3.8.exe)
> Official Website: <https://xcbot.cyou/> | Mirror Page: <https://www.modelscope.cn/models/lingxiaoyiyu/xdown-releases>

## 🎁 Free Trial Key

```
XDACDE8FBA80D12204A3
```

Launch the app and paste the free trial license key above to try all features.

## Quick Start (3 Steps)

1. Download and run `GuoHe_v2.3.8.exe` (if Windows SmartScreen appears, click **More info → Run anyway**; if double-clicking does not open, right-click → **Run as administrator**).
2. Paste the free trial key above into the login box.
3. Click **Verify & Sign In** to browse charts, search dramas, stream online, or batch-download watermark-free 1080p MP4 files.

## Key Features

- **3-Source Aggregation (Hongguo + Hema + Xifan)** — Switch seamlessly between Hongguo (main source) and built-in backup sources (**Hema** and **Xifan**) whenever one upstream is busy. All three support search, category browsing, streaming, and full-series batch downloads.
- **True 1080p Watermark-Free MP4 · Auto CENC / ByteVC2 Decryption** — Bundled offline signing & decryption/transcoding engine (`ffmpeg` + `librempeg`) automatically converts CENC-encrypted and ByteVC2 streams into standard MP4 files, with GPU hardware acceleration (**NVENC / QSV / AMF**).
- **Fast Multi-Episode Batch Downloading** — Drag-select gesture across episodes, local downloaded badges, automatic skip of completed episodes on "Select All", multi-threaded segmented downloads, pause/resume, per-drama subfolders, and customizable naming rules.
- **Share-Link Search & 7-Dimensional Filtering** — Search by title, actor, keyword, or paste a share link/code directly. Filter by genre (Live Action / Motion Comic / AI Drama), theme, trope, era, sort, audience, time range, and aspect ratio (vertical/landscape).
- **Charts · Release Calendar · Auto-Monitor** — Live Top 100 charts, daily release calendar, personal follow list, and interval monitoring that automatically queues newly released dramas.
- **Built-in Player & One-Click Component Repair** — Stream episodes directly without downloading first. Includes automatic self-healing and one-click component repair if antivirus software quarantines bundled tools.

**Discover & Filter — 7-dimensional tag filters across Live Action, Comic, and AI Dramas**

![Discover](assets/xdown_category.png)

**Drama Details — Built-in playback, drag episode selection, and one-click Download All**

![Drama Details](assets/xdown_detail.png)

**Rankings — Live Top 100 trending charts**

![Rankings](assets/xdown_rank.png)

**Release Monitor — Track daily releases and auto-download updates**

![Release Monitor](assets/xdown_monitor.png)

## FAQ

**Blocked by Windows SmartScreen or antivirus?**
Click **More info → Run anyway**. Portable self-extracting executables can trigger false positives; add the folder to your antivirus exclusion list. If any internal component was quarantined, use **Repair Resolver** in Download Settings to restore it in one click.

**Nothing happens when double-clicking the `.exe`?**
Check Task Manager to make sure `果核短剧下载` isn't already running in the background. Otherwise right-click the file → **Properties → Unblock**, or run as administrator.

**Downloads are slow or failing?**
Switch to **Hema** or **Xifan** backup sources inside the app, or tune download concurrency (1–16) in Settings. Interrupted tasks support resume and one-click retry.

## Changelog

- **v2.3.8** (2026-12-03): Fixed rare skipped episodes on pause/resume; switched Hema search to live endpoint to fix missing new dramas; preserved scroll position and page number when returning from drama details; fixed "All" genre filter missing Comic & AI dramas and resetting filters on refresh; added share-link/code/ID parsing for Hema search; skipped completed episodes and resumed paused ones when re-queueing full series.
- **v2.3.7** (2026-12-02): Fixed Hongguo download failures.

> See full release history on [GitHub Releases](https://github.com/lingxiaoyiyu-hub/hongguo-duanju-download/releases).

## Disclaimer

This tool is provided for personal learning and technical research only. Please delete after evaluation and do not use for commercial infringement. All drama copyrights belong to their respective owners. Users assume all responsibility for how this software is used.
