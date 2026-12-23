<img src="docs/logo.png" alt="Bemplayer" width="420">

[简体中文](README.md) | English

An Emby client for Android TV, built for a remote control rather than a touchscreen.

**Latest version 0.6.39**, released 2026-12-23. Requires Android 7.0 or newer
(API 24).

## Screenshots

On a television, at 1080p.

<table>
<tr>
<td><img src="docs/screenshots/en/home.jpg" alt="Home" width="460"></td>
<td><img src="docs/screenshots/en/library.jpg" alt="A library" width="460"></td>
</tr>
<tr>
<td><img src="docs/screenshots/en/detail.jpg" alt="A title" width="460"></td>
<td><img src="docs/screenshots/en/player.jpg" alt="The player, with the episode list" width="460"></td>
</tr>
<tr>
<td><img src="docs/screenshots/en/search.jpg" alt="Search" width="460"></td>
<td><img src="docs/screenshots/en/settings.jpg" alt="Settings" width="460"></td>
</tr>
</table>

## Download

| Download | Best for | Size |
| --- | --- | --- |
| [universal](https://github.com/liveinaus/bemplayer/releases/download/v0.6.39/bemplayer-0.6.39-universal.apk) | Works on every Android TV device | 25.7 MB |

`universal` is the one to take: it works on every device. If Bemplayer opens with a screen
saying the TV's WebView is too old, that screen says what can be done, and on a TV with
Google's WebView it can download and install a newer one itself. A newer WebView is a
system component shared by every app on the TV, and Settings → Apps → Android System
WebView → Uninstall updates puts the old one back.

## Install

Android TV will not install an app from a file until you allow it. The prompt appears the
first time and points at the right settings screen.

**With a file manager or sideload app** such as Downloader or Send Files to TV: copy the
APK across, open it, and accept the install prompt.

**With adb**, from a computer on the same network:

```bash
adb connect <tv-ip>:5555
adb install -r bemplayer-0.6.39-universal.apk
```

Then open Bemplayer from the Android TV home screen and enter your Emby server address,
for example `http://192.168.1.10:8096`.

## Updates

Bemplayer checks for new versions on its own and can install them without a computer.
Settings, then Updates, then Check now. Auto check is on by default and can be turned off
on the same screen.

The first update asks you to allow Bemplayer to install apps. That permission is what lets
it replace itself, and the app takes you straight to the setting.

## Using the remote

| Key                | In the player                                                              |
| ------------------ | -------------------------------------------------------------------------- |
| Centre, play/pause | Play or pause                                                              |
| Left, right        | Seek. Hold to go faster: 10s, 30s, 1m, 5m                                  |
| Up                 | Up a row of buttons; from the top row, hide the controls                   |
| Down               | Down a row of buttons; again for the episode strip; hold for the list      |
| Back               | Close the menu or QR code, then the episode strip, then ask before leaving |

Anywhere else, Back goes back one screen and never closes the app on its own. At the
screen with nothing behind it, Back asks whether to quit Bemplayer; holding Back leaves
at once, without asking.

The green button opens the logs from any screen (Settings › System › Logs on a remote
without one), which is the quickest way to get
information for a bug report.

## What is in this release

### 改进 / Improved

- 打开影片更快：收到影片信息就立即显示，不再等“相关推荐”加载完；看过的剧集会同时请求剧集信息和分集列表。 / Titles open sooner: the screen shows as soon as the title itself has loaded instead of waiting for its recommendations, and a series seen before asks for its details and episodes together.
- 退出播放更顺畅：按返回立即退出，不再等服务器回应；详情页保持原样，只更新观看位置，不再重新加载整页；刚停下的影片会立即排到“继续观看”最前面。开始播放和切换下一集也不再等服务器确认。 / Leaving the player is smoother: Back leaves at once instead of waiting on the server, the title's screen stays as it was with only the new position updated, and what was just stopped moves to the front of Continue watching straight away. Starting to play and moving to the next episode no longer wait for the server either.
- 首页先显示“继续观看”和“下一集”，其余各行到一行显示一行，不再等最慢的一行；媒体库的“推荐”也一样。电视上保存和读取长列表也更快。 / Home shows Continue watching and Next up first, then each other row as it arrives, instead of waiting for the slowest; a library's Recommended tab does the same. Long lists are also saved and read faster on a TV.
- “已看”和“收藏”按下立即生效，服务器拒绝时会恢复原状。 / Watched and Favourite respond the moment they are pressed, and go back if the server refuses.
- 返回时，已加载过的海报直接显示，不再先闪过占位文字。 / Posters already loaded show at once on the way back, without flashing their placeholder first.
- 有多条线路的服务器，在电视上当前线路连不上时 8 秒后就换下一条，之前要等 30 秒。 / On a TV, a server with several addresses moves on from one that cannot be connected to after 8 seconds instead of 30.

### 修复 / Fixed

- 电视上能显示图形字幕了（PGS、DVD、DVB，常见于蓝光原盘和“特效字幕”）：之前这类字幕要靠服务器烧进画面，服务器直接播放文件时就完全不显示。现在由播放器自己画在画面上，位置和原盘一致，换画面比例时也跟着画面走。 / Picture subtitles now show on a TV (PGS, DVD and DVB, common on Blu-ray rips and styled "effects" subtitles): they used to rely on the server burning them into the picture, so when a server played the file as it is they never appeared. The player now draws them itself, where the disc put them, and they follow the picture when the aspect ratio changes.
- 用遥控器移到输入框上不再自动弹出电视键盘：移过去只是选中，按 OK 才开始输入；输入完按“完成”或移开即可收起键盘。 / Moving onto a text field with the remote no longer brings up the TV keyboard: landing on it only selects it, and pressing OK starts typing. Done on the keyboard, or moving away, puts the keyboard away again.
- 在“媒体库”标签下切换到另一个媒体库时不再是一片空白：之前要再点一次“媒体库”才会显示内容。现在新的媒体库从“推荐”打开，没有推荐时直接显示全部内容。加载中途切换媒体库或排序，也不会再混入上一个的内容。 / Switching to another library from the Library tab no longer shows an empty screen that needed the Library tab pressed again. The new library opens on Recommended, or on everything in it when there is nothing to recommend, and switching library or sort while a page loads no longer mixes in the previous one.
- 浏览媒体库时会自动加载更多：快到底部时下一页就开始加载，不用再按“加载更多”。按钮仍然保留，加载失败时可以按它重试。 / The library loads more by itself: the next page starts loading as the end comes near, with no need to press Load more. The button stays, and retries a page that failed.
- 切换过服务器后，播放记录不再卡住：之前一条发不出去的旧记录可能会挡住之后的所有记录，看到的位置就没有保存到服务器。 / Playback reports no longer get stuck after switching servers: one old report that could not be sent used to hold up every report behind it, so the place reached was never saved to the server.

What changed in every earlier version is in the [changelog](CHANGELOG.md).

## Verifying a download

```
4c14f67d8986a6f3c0463ff6546bee900f783bb2d8df0f44d1ddf0185cd51c79  bemplayer-0.6.39-universal.apk
```

Check one with `sha256sum bemplayer-0.6.39-universal.apk`.

## Reporting a problem

Open an issue at https://github.com/liveinaus/bemplayer/issues. The most useful thing you can attach
is a log export: press the green button on the remote (or open Settings › System ›
Logs), then Export, and the screen tells
you where the files landed.

Please include your device model, the Android version and the Emby server version.

For bug reports, suggestions or a chat, there is also the Telegram group
[@bemplayer](https://t.me/bemplayer). Its QR code is under Settings → About in the app.

## About this repository

This repository publishes builds only. It holds the releases, this page and
`update.json`, which is the file the app polls to discover new versions. The source is
kept in a separate private repository, and each release records the commit it was built
from: `12ad9e0`.

Version 0.6.39 is build 639.
