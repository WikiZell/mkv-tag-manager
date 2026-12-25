<img src="icon.png" width="96" align="left" alt="">

# MKV Tag Manager

Tags, titles, covers, subtitles and track names for whole folders of MKV files, for series and movies.
Created by **[WikiZell](https://github.com/WikiZell)** · [Support me on Ko-fi ❤](https://ko-fi.com/wikizell)

**[⬇ Download the latest version](https://github.com/WikiZell/mkv-tag-manager/releases/latest/download/MKV-Tag-Manager.exe)** (Windows 64-bit, one file, no installer)

## Install

1. Put `MKV-Tag-Manager.exe` in a folder of yours (not `Program Files`, or it cannot update itself) and start it.
   The program is not code-signed, so Windows may show a SmartScreen warning at the first start. The SHA-256 of
   the file is on the [release page](https://github.com/WikiZell/mkv-tag-manager/releases/latest).
2. Install [MKVToolNix](https://mkvtoolnix.download/). FFmpeg is needed too: if it is missing, **Settings →
   External tools** downloads it.
3. For metadata, enter your own TMDb token or TheTVDB key in **Settings**. They are kept in the Windows Credential
   Manager.

## Updates

The program looks for a new version when it starts (at most once an hour; you can turn it off in **Settings**).
When there is one, **⬆ Update** appears at the top right. The download is checked and tested before it replaces
the program, then you restart it. Settings and credentials stay.

## The tabs

| Tab | What it does |
|---|---|
| ✏ Editor | tags, title, cover and tracks of one file |
| 🔍 Metadata | search TMDb / TheTVDB and match the files: a series, one movie, or several movies (one per file) |
| 💬 Subtitles | style of the subtitles converted to ASS, with preview |
| 🎞 Batch | everything on the whole queue: conversion, track names, flags, titles, covers, file names |
| 🎙 Dubtitles | finds the subtitle track that transcribes the dubbed audio |
| ⚙ Settings | credentials, updates, tools, appearance |

## Quick start

**A series**
1. Drop the folder on the window.
2. **Metadata → Series**: search the show, load it, check the episode matches, **Apply**.
3. **Batch**: choose the options, look at the **Dry Run**, start.

**Several movies, one per file**
1. Drop the files on the window.
2. **Metadata → 🎬 Movies (one per file) → Find movies**.
3. Yellow rows are doubtful: choose the movie or skip the file. Then **Apply tags + titles** and the posters.
4. **Write all**, or the **Batch**.

## Are my files safe?

- The batch never changes the source files: it writes new ones and checks them.
- **Save** and **Write all** change the files themselves, only after you confirm, and read them back afterwards.

## Credits

Created by [WikiZell](https://github.com/WikiZell). If it saves you time: [ko-fi.com/wikizell](https://ko-fi.com/wikizell).

It works with [MKVToolNix](https://mkvtoolnix.download/), [FFmpeg](https://ffmpeg.org/) and
[whisper.cpp](https://github.com/ggml-org/whisper.cpp), and is built with [egui](https://github.com/emilk/egui).
Licences of the libraries: [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

This product uses the TMDB API but is not endorsed or certified by TMDB. Metadata is also provided by TheTVDB.

This repository holds the program and its guide; the source code is not public. Problems and ideas:
[Issues](https://github.com/WikiZell/mkv-tag-manager/issues).
