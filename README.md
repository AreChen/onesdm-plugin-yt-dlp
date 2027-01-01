# OnesDM Media Downloader (yt-dlp)

When a site exposes an HLS or DASH playlist, **Download & merge** in the
OnesDM extension sends it to the desktop media engine. Use **Merge selected**
for a separate MP4 video track and M4A audio track. When you explicitly send
the current page to Media Downloader from a matching extension, OnesDM passes
the browser's site-scoped cookies and User-Agent to the plugin for this task.
The plugin writes a temporary, domain-scoped cookie jar for yt-dlp and removes
it after the transfer. The plugin retries unavailable fragments
and stops on a missing fragment to avoid silently saving an incomplete video.

Media Downloader uses yt-dlp's site extractors and generic media page parser.
It matches common platforms such as YouTube, Bilibili, Douyin, TikTok, Vimeo,
X, Instagram, Reddit, Twitch, SoundCloud and Bandcamp. The link must expose
downloadable media to the pinned yt-dlp version. OnesDM reports protected streams
and unsupported pages as unsupported sources.

The package includes pinned yt-dlp and Deno runtimes. OnesDM supplies
FFmpeg when a video needs separate audio and video tracks. **Prefer native**
keeps the original container where possible. You can also choose MP4, WebM,
or MKV. The engine copies compatible source streams and reuses yt-dlp's
partial files when resuming. Older desktop builds with limited WebM output
support can fall back to MKV for split streams.

Install from the OnesDM plugin market or import the matching release ZIP.
Paste a link in **New download**. For an unlisted site, choose **Media
Downloader** under **Download engine**. Manual selection also accepts direct
HLS and DASH URLs. This uses the desktop SDK's `manual_inputs` support.
Choose quality, playlist and subtitle options. With playlist download off, a
playlist-only link queues its first item. **Audio only** selects an available
standalone audio track. **Prefer native** keeps the original container when
possible. Separate tracks may need a different container such as MKV.
Choose MP4, WebM or MKV for a particular player. The plugin copies compatible
streams without re-encoding. At the selected resolution you can prefer H.264,
H.265, AV1 or VP9 and request AAC, Opus or Vorbis audio. Preferences depend on
the source and container. Leave both on **Automatic** for the default ranking.

Choose uploaded subtitles, automatic captions only, or both. Pick one or more
languages and optionally prefer WebVTT, SRT or ASS. When that format is missing,
the plugin saves another available subtitle format without conversion. Command
line calls use comma-separated codes such as `en,zh-Hans,zh-Hant`. Subtitle
files are saved alongside the media when the video provides those tracks.

For mobile sources, use **User-Agent** and **Request language** in the download
options or save defaults in the plugin settings. Leave either blank to use
yt-dlp's default. OnesDM 0.9.0 and newer also accept the per-task
`user_agent_profile` and `accept_language` fields through MCP. Request headers
provided by the task, including those captured by the browser extension, take
precedence over the plugin defaults.

OnesDM 0.9.1 and newer display approximate totals for streams when yt-dlp can
estimate the size. Split video and audio downloads report both tracks together.
The local MP4 remux keeps the index at the end, saving an additional rewrite
of the file.

Open **Settings** on the installed Media Downloader card to save defaults for
new tasks, including pages sent to this plugin from the browser extension.
You can override these choices in **New download**. You can also set a
separate proxy. With the switch on, select the protocol and enter a host and
port. You can paste a complete HTTP(S) or SOCKS proxy URL as well.
With the switch off, yt-dlp uses the system network settings. Codex CLI
downloads use the saved defaults when AI integration is enabled. Existing
installations upgrade under the `yt-dlp` ID, and Codex can use
`ndm_yt_dlp__download` and `ndm_yt_dlp__audio` for both existing and new sites.

With a desktop and companion extension that support browser page capabilities,
the extension can submit the current page URL to Media Downloader.

Build with Rust 1.100.0. Use `cargo +1.100.0 test --locked` for local
verification. GitHub Actions publishes the platform archives and SHA-256
sidecars for each version tag. The upstream runtime versions and release
digests are recorded in [runtime-lock.json](runtime-lock.json).

## 中文

扩展发现 HLS 或 DASH 播放清单时，点击 **下载并合并**，桌面端会自动下载分段并合成一个文件。
如果视频和声音分开提供，可以勾选 MP4 视频与 M4A 音频，点击 **合并所选**。
明确点击扩展中的「用流媒体下载插件解析本页」时，OnesDM 会把对应网站的 Cookie 和浏览器 User-Agent 交给此任务。
插件用临时、按域名限定的 Cookie 文件供 yt-dlp 读取，任务结束后删除。分段重试后仍然缺失时，插件会停止并报告失败，避免悄悄跳过一段。

流媒体下载使用 yt-dlp 的站点解析器和通用媒体网页解析。YouTube、Bilibili、抖音、
TikTok、Vimeo、X、Instagram、Reddit、Twitch、SoundCloud、Bandcamp 等常见平台
可自动匹配。可下载的内容以随包 yt-dlp 版本对该链接的解析为准，受保护的流和无法解析
的页面会显示为来源不支持。

安装后在 **新建下载** 中粘贴链接。其他站点和 HLS/DASH 直链可在 **下载引擎**
中手动选 **流媒体下载**，需桌面端支持 `manual_inputs`。可选择画质、仅音频、
播放列表和字幕。关闭播放列表时，纯播放列表链接会下载第一项。仅音频会选择来源提供的
独立音轨。默认尽量保留原生封装，也可以指定 MP4、WebM 或
MKV。音视频分开提供时，合并可能需要换用 MKV 等兼容封装。插件直接复制兼容的原始轨道，
不重新编码。视频编码可在同分辨率下优先选择 H.264、H.265、AV1 或 VP9，音频可优先选择
AAC、Opus 或 Vorbis。选择范围取决于片源和封装，保留「自动」即可使用默认排序。

字幕可选择作者上传、仅自动字幕或两者都要。可以多选语言，并指定优先保存 WebVTT、SRT
或 ASS。若网站没有首选格式，将保留其他可用的字幕原文件。命令行调用可传入
逗号分隔的代码，例如 `en,zh-Hans,zh-Hant`。视频提供的相应字幕会随视频保存。

遇到需要手机请求的来源，可以在下载选项或插件设置中设置 **User-Agent** 和
**请求语言**。留空时沿用 yt-dlp 的默认值。OnesDM 0.9.0 起也可以通过 MCP 为任务
指定 `user_agent_profile` 和 `accept_language`。任务显式提供或浏览器扩展
捕获的请求头优先于插件默认值。

OnesDM 0.9.1 起会显示 yt-dlp 提供的流大小估算。分开下载音轨和画面时会合计
进度。本地 MP4 封装保留尾部索引，省去一次整文件重写。

在 **插件市场 → 流媒体下载 → 设置** 保存偏好后，从浏览器扩展发给该插件的新任务也会沿用这些设置。
在桌面端 **新建下载** 时可以单独调整本次选项。开启 **使用独立代理**
后请选择 HTTP(S) 或 SOCKS 协议，再填主机和端口，也可以粘贴完整地址。关闭时沿用系统网络设置。开启 AI 集成后，
Codex CLI 发起的新任务也会使用这些默认选项。原 YouTube 插件通过 `yt-dlp`
这个 ID 升级，Codex 工具 `ndm_yt_dlp__download` 和 `ndm_yt_dlp__audio`
可调用新增的站点。

配套桌面端和浏览器扩展支持网页解析能力时，可从扩展把当前网页交给流媒体下载插件。
