<img src="docs/logo.png" alt="Bemplayer" width="420">

简体中文 | [English](README.en.md)

一款为 Android TV 打造的 Emby 客户端，为遥控器而设计，而不是触摸屏。

**最新版本 0.6.36**，发布于 2026-12-05。需要 Android 7.0
或更高版本（API 24）。

## 截图

在电视上的样子（1080p）。

<table>
<tr>
<td><img src="docs/screenshots/zh/home.jpg" alt="首页" width="460"></td>
<td><img src="docs/screenshots/zh/library.jpg" alt="媒体库" width="460"></td>
</tr>
<tr>
<td><img src="docs/screenshots/zh/detail.jpg" alt="详情页" width="460"></td>
<td><img src="docs/screenshots/zh/player.jpg" alt="播放器与选集" width="460"></td>
</tr>
<tr>
<td><img src="docs/screenshots/zh/search.jpg" alt="搜索" width="460"></td>
<td><img src="docs/screenshots/zh/settings.jpg" alt="设置" width="460"></td>
</tr>
</table>

## 下载

| 下载 | 适合 | 大小 |
| --- | --- | --- |
| [universal](https://github.com/liveinaus/bemplayer/releases/download/v0.6.36/bemplayer-0.6.36-universal.apk) | 适用于所有 Android TV 设备 | 25.5 MB |

下载 `universal` 即可，所有设备都能用。如果打开 Bemplayer 后显示「此电视的 WebView 太旧」，那个界面会说明
可以怎么做；使用 Google WebView 的电视可以在界面上直接下载并安装新版。新的 WebView 是电视上所有应用共用的
系统组件，如需恢复：设置 → 应用 → Android System WebView → 卸载更新。

## 安装

Android TV 默认不允许安装来自文件的应用。第一次安装时会弹出提示，并直接指向对应的设置页面。

**用文件管理器或投送工具**，例如 Downloader 或 Send Files to TV：把 APK 传到电视上，打开
它，同意安装提示。

**用 adb**，在同一网络的电脑上执行：

```bash
adb connect <电视的IP>:5555
adb install -r bemplayer-0.6.36-universal.apk
```

然后在 Android TV 主界面打开 Bemplayer，填入你的 Emby 服务器地址，例如
`http://192.168.1.10:8096`。

## 更新

Bemplayer 会自行检查新版本，不用电脑也能安装。进入设置，再进更新，然后点立即检查。自动检查
默认开启，也可以在同一个页面关掉。

第一次更新会请求允许 Bemplayer 安装应用。正是这个权限让它可以替换自己，应用会直接带你到那个
设置项。

## 遥控器按键

| 按键              | 在播放器中                                             |
| ----------------- | ------------------------------------------------------ |
| 确定键、播放/暂停 | 播放或暂停                                             |
| 左、右            | 快退快进。按住会加速：10 秒、30 秒、1 分、5 分         |
| 上                | 回到上一行按钮；在最上一行时收起控制栏                 |
| 下                | 到达下一行按钮；再按展开剧集缩略图条；长按打开选集列表 |
| 返回              | 先关菜单或二维码，再收起剧集条，最后询问是否停止播放   |

在其他界面，返回键是返回上一层，不会自己关掉应用。回到没有上一层可回的那一屏时，按返回会询问
是否退出 Bemplayer；长按返回则直接退出，不再询问。

绿色按键在任何界面都能打开运行日志（遥控器没有绿色按键时，在 设置 › 系统 › 运行日志 打开），这是拿到反馈问题所需资料最快的办法。

## 这个版本有什么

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

以前每个版本改了什么，见 [更新日志](CHANGELOG.md)。

## 校验下载的文件

```
49f0899cb900fa636c85597adc1f240a766919977785e6b4b7bc614d4c3ba1b3  bemplayer-0.6.36-universal.apk
```

用 `sha256sum bemplayer-0.6.36-universal.apk` 校验其中一个。

## 反馈问题

到 https://github.com/liveinaus/bemplayer/issues 提交 issue。最有用的附件是日志导出：按遥控器上的绿色
按键（或 设置 › 系统 › 运行日志），然后选导出，屏幕上会告诉你文件放在哪里。

请一并附上设备型号、Android 版本和 Emby 服务器版本。

问题反馈、功能建议或随便聊聊，也可以加入 Telegram 群组 [@bemplayer](https://t.me/bemplayer)。
应用里 设置 → 关于 有它的二维码。

## 关于这个仓库

这个仓库只发布构建产物。它存放各个发行版、这个页面，以及 `update.json`，也就是应用用来发现新
版本的那个文件。源代码放在另一个私有仓库里，每次发布都会记录它构建自哪个提交：
`99da26a`。

版本 0.6.36 是第 636 号构建。
