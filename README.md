<img src="docs/logo.png" alt="Bemplayer" width="420">

简体中文 | [English](README.en.md)

一款为 Android TV 打造的 Emby 客户端，为遥控器而设计，而不是触摸屏。

**最新版本 0.6.39**，发布于 2026-12-23。需要 Android 7.0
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
| [universal](https://github.com/liveinaus/bemplayer/releases/download/v0.6.39/bemplayer-0.6.39-universal.apk) | 适用于所有 Android TV 设备 | 25.7 MB |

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
adb install -r bemplayer-0.6.39-universal.apk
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

以前每个版本改了什么，见 [更新日志](CHANGELOG.md)。

## 校验下载的文件

```
4c14f67d8986a6f3c0463ff6546bee900f783bb2d8df0f44d1ddf0185cd51c79  bemplayer-0.6.39-universal.apk
```

用 `sha256sum bemplayer-0.6.39-universal.apk` 校验其中一个。

## 反馈问题

到 https://github.com/liveinaus/bemplayer/issues 提交 issue。最有用的附件是日志导出：按遥控器上的绿色
按键（或 设置 › 系统 › 运行日志），然后选导出，屏幕上会告诉你文件放在哪里。

请一并附上设备型号、Android 版本和 Emby 服务器版本。

问题反馈、功能建议或随便聊聊，也可以加入 Telegram 群组 [@bemplayer](https://t.me/bemplayer)。
应用里 设置 → 关于 有它的二维码。

## 关于这个仓库

这个仓库只发布构建产物。它存放各个发行版、这个页面，以及 `update.json`，也就是应用用来发现新
版本的那个文件。源代码放在另一个私有仓库里，每次发布都会记录它构建自哪个提交：
`12ad9e0`。

版本 0.6.39 是第 639 号构建。
