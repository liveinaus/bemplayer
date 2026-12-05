<img src="docs/logo.png" alt="Bemplayer" width="420">

[简体中文](README.md) | English

An Emby client for Android TV, built for a remote control rather than a touchscreen.

**Latest version 0.6.36**, released 2026-12-05. Requires Android 7.0 or newer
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
| [universal](https://github.com/liveinaus/bemplayer/releases/download/v0.6.36/bemplayer-0.6.36-universal.apk) | Works on every Android TV device | 25.5 MB |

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
adb install -r bemplayer-0.6.36-universal.apk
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

### 新增 / Added

- Siri 语音控制：用 HomePod 上的 Siri 控制播放，不用拿遥控器。在「设置 › 语音」里打开后，按列表在 iPhone 的“快捷指令”里新建快捷指令（可用手机扫码复制地址），比如说“嘿 Siri，电视下一集”。万能快捷指令“播放器”可以听整句话：下一集、上一集、快进三十秒、快退两分半、跳到二十分钟、从头开始、暂停、继续、跳过片头、中文字幕、关字幕、换音轨、切换到粤语、第五集、第二季第三集、继续看某部剧、播放某部电影。片名按读音匹配，Siri 写错了字也能找到；不确定是哪一部时会列出来，说“第二个”即可。屏幕上方会显示听到了什么。只在应用打开、语音控制开启时有效，以 bemplayer.local 出现在家庭网络上，IP 地址变了也不用改快捷指令；每个请求都要带密钥，只接受播放命令，不会发回任何信息。 / Siri voice control: control playback with Siri on a HomePod instead of the remote. Turn it on under Settings › Voice, then make the listed shortcuts in the Shortcuts app on an iPhone (the addresses can be copied there from a QR code), and say, for example, "Hey Siri, TV next". The general shortcut takes a whole phrase: next or previous episode, skip forward 30 seconds, rewind 2 minutes, go to 20 minutes, start over, pause, resume, skip intro, Chinese or English subtitles, subtitles off, change audio, switch to Cantonese, episode 5, season 2 episode 3, continue watching a show, play a film. Titles are matched by how they sound, so a name Siri spelt wrong is still found; when it is not clear which one was meant, a numbered list appears and "the second one" picks. What was heard is shown at the top of the screen. It works while the app is open and voice control is on, appears on the home network as bemplayer.local so the shortcuts keep working when the address changes, needs a key on every request, takes playback commands only, and sends nothing back.

- 一键添加 Siri 快捷指令：在「设置 › 语音」里点“在手机上查看”，用 iPhone 扫码，先添加并点一下“连接这台电视”，再在想要的快捷指令旁点“添加”：已有 iCloud 链接的直接打开“快捷指令”添加，其余的会下载签名文件，在 iPhone 的“下载”里打开即可添加，不用再手动新建、粘贴地址。万能的“播放器”和固定的几句可以只加一种，也可以都加。每个快捷指令加好后点一次“试一下”并允许访问文件，HomePod 上才能用。 / Siri shortcuts added with a tap: under Settings › Voice, choose Show on phone and scan the code with an iPhone, add and tap Connect this TV, then tap Add beside each shortcut wanted: one with an iCloud link opens straight in Shortcuts, and the rest download a signed file to open from Downloads on the iPhone, with no building shortcuts or pasting addresses by hand. Add the general "Bemplayer" one, the fixed phrases, or both. Tap Test once on each and allow file access, so Siri on a HomePod can run it.
- 播放时可以调整画面比例：播放栏新增“画面比例”按钮，可选自动、16:9、4:3、21:9、拉伸铺满和裁切铺满。视频文件标错比例、画面被压扁或拉高时可以手动改正。选择会一直保留到退出播放，同一部剧的下一集也沿用。 / The picture's aspect ratio can be changed while watching: a new Aspect ratio button on the player bar offers Auto, 16:9, 4:3, 21:9, Stretch to fill and Zoom to fill, for a file that says the wrong shape and comes out squashed or stretched tall. The choice stays until the player is left, so the next episode of a series keeps it.
- 单个服务器可以不走代理：设置了 HTTP 代理后，「设置 › 服务器」里每个服务器旁会出现“不走代理”按钮。打开后这个服务器的所有线路都直接连接，包括海报和视频，视频跳转到其他地址下载时也一样。其他服务器仍然走代理。 / A server can skip the proxy: with an HTTP proxy set, each server under Settings › Servers has a Skip proxy button. Turned on, every address of that server connects directly, posters and video included, even when the video is handed off to another address to download from. Other servers still go through the proxy.

### 修复 / Fixed

- 搜索时不再出现一排 401 和 403 错误：之前搜索用的连接和平时浏览的不完全一样，有的服务器因此拒绝；登录过期时也不会重新登录。现在搜索和浏览用同一身份，登录过期会自动重新登录后继续搜索。 / Searching no longer shows a row of 401 and 403 errors from servers that otherwise work: the search reached each server differently from browsing, which some servers refused, and an expired sign-in was never renewed. A search now reaches each server the same way browsing does, and signs in again when a sign-in has expired.
- 开发版检查更新不再报 403：之前要先查询 GitHub 的接口，同一网络每小时只能查 60 次，用完就会被拒绝。现在改为读取 GitHub 的发布列表页面，和正式版一样不受这个限制。 / Checking for updates on the dev channel no longer fails with 403: it used to ask GitHub's API first, which allows 60 checks an hour per network and then refuses. It now reads GitHub's releases feed instead, which, like the stable channel, has no such limit.
- iPhone 和 Mac 查找 bemplayer.local 时不会再让它掉线：苹果设备会同时通过 IPv6 询问，电视之前回复失败后整个广播就停了。现在改用 IPv4 组播回复，查找名字也不再要等好几秒。手机页面上的“添加”直接用电视的 IP 下载，点了就有反应。 / Looking up bemplayer.local from an iPhone or Mac no longer knocks it offline: Apple devices also ask over IPv6, the TV's reply to that failed, and the whole announcement stopped. It now answers over IPv4 multicast, and the name no longer takes seconds to find. Add on the phone page downloads from the TV's IP, so it responds at once.
- bemplayer.local 不再在几秒后消失：在 Shield 上，名字广播出去后有时很快被撤回，之后就一直找不到。现在应用每 20 秒检查一次，发现广播停了就重新广播，并把原因写进运行日志。 / bemplayer.local no longer disappears seconds after the app opens: on a Shield the name sometimes went out and was withdrawn, and stayed gone. The app now checks every 20 seconds, announces it again if it has stopped, and writes why to the logs.
- 语音控制现在会在家庭网络上正确出现为 bemplayer.local：之前只能用 IP 地址连接，因为名字可能广播到了电视内部的网络上。电视现在使用正在连接的 Wi-Fi 或有线网络；如果还是无法广播，运行日志会写明原因。手机配对显示的地址也用同样的方式选择。 / Voice control now appears on the home network as bemplayer.local: before, only the IP address worked, because the name could be announced on one of the television's internal networks. The television now uses the Wi-Fi or wired network it is actually on, and if the name still cannot be announced, the logs say why. Phone pairing picks its address the same way.
- 按返回键会回到刚才离开的那张卡片，而不是回到屏幕顶部：媒体库、剧集列表、演员、搜索和首页都一样。从媒体库进入影片再返回，媒体库保持原样，不会重新加载，也不会回到第一页。 / Back now lands on the card it left from instead of the top of the screen, in the library, episode lists, cast, search and home. Coming back to the library from a title finds it as it was left, without loading it again or returning to the first page.
- 媒体库底部的“加载更多”在加载时不再丢失焦点：之前下一次按键会从侧边栏重新开始。加载完成后焦点会移到第一张新海报上。 / Load more at the end of the library no longer loses focus while it loads, which made the next press start over from the sidebar. Once the page is in, focus moves to the first new poster.

What changed in every earlier version is in the [changelog](CHANGELOG.md).

## Verifying a download

```
49f0899cb900fa636c85597adc1f240a766919977785e6b4b7bc614d4c3ba1b3  bemplayer-0.6.36-universal.apk
```

Check one with `sha256sum bemplayer-0.6.36-universal.apk`.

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
from: `99da26a`.

Version 0.6.36 is build 636.
