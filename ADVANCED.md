# SDRadio — advanced users and developers

[![Build](https://github.com/aUsernameWoW/sleeping-dogs-custom-radio/actions/workflows/build.yml/badge.svg)](https://github.com/aUsernameWoW/sleeping-dogs-custom-radio/actions/workflows/build.yml)

> [!IMPORTANT]
> **关于这个 mod**：它完全是用 Claude Code 里的 Claude Fable 和 Opus vibe coding 写出来的。我不是专家，但会尽我所能保证它的质量，遇到问题欢迎反馈。作为一个长期缺少 mod 而自己下场做 mod 的普通玩家，我在 vibe 的过程中收获了许多快乐；如果你也有想实现的灵感，不妨也试着 vibe 一下。我不会以我的 mod 盈利，也不接受捐助。如果你喜欢我的作品，请给[致谢](#致谢)中提到的开源项目点个 star，也可以考虑向这些项目和作者捐赠（如果他们接受捐赠的话），祝你游玩愉快！
>
> **About this mod**: it was fully vibe-coded with Claude Fable and Opus in Claude Code. I'm not an expert, but I do
> my best to ensure its quality; if you run into a problem, please report it. I'm an ordinary player who went a long
> time without mods for this game and finally started making them myself. Vibe coding them has been a lot of fun; if
> you have an idea of your own, it might be for you too. I won't make money from my mods and don't accept donations.
> If you like my work, please star the open-source projects listed in the [Credits](#credits) instead, and consider
> donating to them and their authors if they accept donations. Have fun!

[中文](#中文) | [English](#english)

新手安装说明见 [README.md](README.md)。 · Step-by-step install for players: [README.md](README.md).

## 中文

### 原理

游戏的电台完全由数据驱动，所以 mod 只添加数据、提供文件，不改游戏逻辑：

1. **电台列表**：游戏从 `Global.big` 的 XML 缓存里读 `Radios.xml`。mod hook 了读取函数，在末尾为音乐文件夹本身和每个子文件夹各加一个 `<Station>`，每个音乐文件对应一个 `<Track>`。HUD 和切台逻辑自动跟上。电台号最多到 44（游戏自带 11 个台）：mod 生成的 Wwise ID 和游戏音频包里的 ID 比对过，到 44 号台都不冲突。
2. **音频库（bank）**：mod 在运行时生成这个电台的 Wwise bank（每首歌一个流式 Sound + Play 事件），挂在车载电台原本的总线、效果和 RTPC 下面，所以音量、车内音效、暂停和对话压低都和原版一样。
3. **音频流**：hook Wwise 的底层文件 I/O，把我们的文件 ID 变成虚拟文件：bank 本身，或者每首歌实时解码成的
   16 位立体声 WAV。
4. 一首结束后由游戏自己的逻辑随机挑下一首。
5. **图标**：mod 启动时把图标做成游戏格式的 UI 贴图包，写成 `.asi` 旁边的 `SDRadio-logo.perm.bin` 和
   `.temp.bin`，电台列表里写上这个包的相对路径。游戏的归档里没有这个路径，就会从磁盘读取，和加载自带电台的图标完全一样，不需要任何 hook，也不占用别的电台的图标。见下面的[自定义图标](#自定义图标)。
6. **直播电台（实验功能，`[Live]`）**：再加一个电台，播放实时音源。它的曲目是一首声明长 1 小时的 WAV，游戏来读时，mod 不管读的是哪个位置，都从一个 10 秒的环形缓冲里取最新的音频，开播时落后最新音频 5 秒作为缓冲余量。读取总是立即完成、从不等待音源（音源来不及时先补静音，攒够再接着播），因为挂起的读取会占住游戏音频引擎的 I/O 名额，让游戏卡顿。音源目前有测试信号、**另一个程序的声音**（Windows 11 的按进程捕获，见下面的设置）、**Spotify**（运行 librespot 作为 Spotify Connect 设备，读它通过管道输出的 PCM）和**网络电台**：用 WinHTTP 拉 MP3 或 Ogg Vorbis 的流（走系统代理，支持 .m3u / .pls），从 ICY 元数据或 Vorbis 注释读曲名，重采样到 48 kHz，按实时速度送进缓冲，断线自动重连。HUD 上显示当前歌名（电台还没报歌名时显示它的域名），也写进日志。

实现细节和逆向笔记见 [CLAUDE.md](CLAUDE.md) 和 [docs/radio-internals.md](docs/radio-internals.md)（英文）。

**格式**：MP3、FLAC、WAV、OGG Vorbis 由 mod 自带的解码器（dr_libs、stb_vorbis）处理，任何平台都一样；M4A/AAC、WMA 等借助 Windows 的 Media Foundation，在 Wine/Proton 下是否可用取决于其版本。多声道的歌（例如 5.1、7.1）按原来的声道交给游戏的音频引擎（Wwise），不在 mod 里混成立体声：环绕音箱或装了 SDAtmos 时各声道从对应的音箱出来，立体声输出时由 Wwise 按标准系数下混（中置和环绕 -3 dB，舍弃 LFE）。Wwise 不支持的少见布局（如 6.1）由 mod 用同样的系数混成立体声；单声道照旧复制成左右两声道。歌名和歌手取自 ID3、Vorbis
comment、RIFF INFO 标签，没有标签时用文件名；GBK 编码的老式中文标签也能识别。日志里每首歌都写明用的是哪个解码器。

状态：Windows 上已在游戏内验证（FLAC）；MP3/OGG/M4A、Linux / macOS（Proton、Wine、CrossOver）上的游戏内表现待测（自动测试在 Wine 11 和 Wine 9 下都通过）。直播电台和网络电台在 Windows 游戏内能正常播放；HUD 上显示当前歌名（装了汉化补丁时中文歌名也能正常显示，没装时未测）；游戏偶尔卡顿（读取在等音源）和在 SDRadio 的两个台之间切换后偶尔换不了台（两个台共用图标，触发了游戏 HUD 的一个 bug）这两个问题都已修复，并在游戏内确认。AAC、Opus、FLAC 格式的网络电台暂不支持。

### 需求

- 《热血无赖：终极版》的两个发行版本（当前版本在游戏里验证过；旧版 v1.0 里特征码同样唯一匹配），Windows
  10/11 x64；也面向 Linux / macOS 上的 Proton、Wine、CrossOver。mod 用字节特征码定位游戏函数，找不到时日志写
  “game functions missing, no station”，不做任何改动。
- 任意 ASI 加载器，例如 [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader)（`SDRadio.zip`
  里自带一份，作为 `dinput8.dll`）。Wine/Proton 下需要启动选项 `WINEDLLOVERRIDES="dinput8=n,b" %command%`。

### 下载

[Releases](https://github.com/aUsernameWoW/sleeping-dogs-custom-radio/releases) 里每个版本都有：

| 文件 | 内容 |
| --- | --- |
| `SDRadio.zip` | 解压到游戏目录：`dinput8.dll`（Ultimate ASI Loader）+ `plugins\SDRadio.asi` + 音乐文件夹 `plugins\SDRadio\` + 许可声明 |
| `SDRadio.asi` | 只有 mod 本体，放进已有加载器的 `plugins\` |
| `SDRadio.pdb` | 调试符号，只在分析崩溃转储时需要 |
| `THIRD-PARTY-NOTICES.md` | 第三方代码的许可证 |

`main` 上每次提交都会自动编译、测试并发布为预发布版 `build-<N>`（没有在游戏里测过）。在游戏里验证过的构建会被转为正式版；README 里的下载链接指向最新的正式版。Nexus Mods 上主文件 “SDRadio” 是正式版，“SDRadio Beta Build” 是每次的预发布版，都是同一个 `SDRadio.zip`。

2026 年 10 月以后的构建里，`SDRadio.zip`、`SDRadio.asi`、`SDRadio.pdb` 都附有 GitHub 签名的[构建来源证明](https://docs.github.com/zh/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations)（artifact attestation）。装了 [GitHub CLI](https://cli.github.com/) 的话，可以用 `gh attestation verify SDRadio.zip -R aUsernameWoW/sleeping-dogs-custom-radio` 确认下载到的文件确实是这个仓库的 CI 编译的，以及来自哪个提交。

已经有 ASI 加载器时，只需要把 `SDRadio.asi` 放进它加载插件的目录（通常是 `plugins\`）。`SDRadio.ini`、`SDRadio.log` 和默认的音乐文件夹 `SDRadio\` 都在 `.asi` 旁边。

### 设置（`SDRadio.ini`，UTF-8）

旧版本（2026-11-24 以前）的 ini 会在游戏启动时自动换成下面的写法，所有设置保留，原文件留作 `SDRadio.ini.bak`；缺少的键也会补上默认值。旧写法对应：`[Station] Name` / `MusicFolder` → `[Music] Name` / `Folder`；`Default` + `KeepLast` → `[Car] Station`（`Default = off` → `game`，否则 `KeepLast = 0` 时按 `Default`，`KeepLast = 1` 或没写时 → `last`）；`[Live] Enabled = 0` → `Source = off`；`Url` → `[Radio] Url`；`App` / `AppSound` / `PauseApp` → `[App] Program` / `Sound` / `Pause`；`Librespot` / `SpotifyName` → `[Spotify] Librespot` / `Device`。日志里有一行 `config:` 写明做了什么。

| 段 | 键 | 默认 | 作用 |
| --- | --- | --- | --- |
| `[Music]` | `Folder` | 空 | 音乐文件夹；空 = `.asi` 旁边的 `SDRadio`，相对路径相对于 `plugins`。每个子文件夹（连同里面的文件夹）是一个单独的电台，按名称排序；最多 33 个台（包括直播电台），每台最多 255 首 |
| `[Music]` | `Name` | `SDRADIO` | 直接放在音乐文件夹里的歌组成的那个台的台名，最多 63 字节（子文件夹的台用文件夹名） |
| `[Music]` | `CustomLogo` | 1 | 不在默认 ini 里，需要时自己加。HUD 图标：1 = 电台文件夹里的 `logo.png`，没有就用自带的「私家台」；0 = 借用下面的游戏图标 |
| `[Music]` | `TextureName`, `TexturePack` | `Logo_Softly`, `Radio_Softly_TexturePack` | 不在默认 ini 里。`CustomLogo = 0` 时借用的游戏电台图标：`Logo_<X>` / `Radio_<X>_TexturePack`，`<X>` 是 `H_Klub`、`WarpRecords`、`NinjaTune`、`RoadRunnerRecords`、`RealFM`、`Kerrang`、`Saggittarius`、`DaptoneRecords`、`Softly`、`BooseyHawkes` 之一 |
| `[Car]` | `Station` | `last` | 上车时放的台。`last` = 换上另一辆车时继续放你上次调到的电台（游戏自带的台也算；HKPD 不算），这一局还没调过台时放 SDRadio 排在最前面的音乐电台；`sdradio` = 每辆车都放 SDRadio 排在最前面的音乐电台（没有就放直播电台）；`live` = 每辆车都放直播电台（没有就放音乐电台）；`game` = 游戏原样，放这辆车自己的台。警车/救护车的 HKPD、回到刚下的车时恢复的电台、没有自己电台的车（继续放正在放的台）、任务和脚本指定的电台都不受影响 |
| `[Live]` | `Source`, `Name` | `off`, `SDRADIO LIVE` | 实验功能：再加一个播放实时音源的「直播」电台。`Source = test` 是测试信号（每秒一声提示音）；`Source = radio` 播放 `[Radio]` 的 `Url` 指向的网络电台：MP3 或 Ogg Vorbis 的流，或指向它的 .m3u / .pls（可以在 [radio-browser.info](https://www.radio-browser.info) 找台）。AAC、Opus、FLAC 的台暂不支持，日志里会写明。HUD 上显示当前歌名（还没有歌名时显示电台的域名），也写进日志。 `off` = 没有直播电台 |
| `[Radio]` | `Url` | 空 | `Source = radio` 时的网络电台地址（见上） |
| `[App]` | `Program`, `Sound`, `Pause` | `auto`, `auto`, 1 | `Source = app` 播放 `Program` 这个进程（例如 `AppleMusic.exe`、`cloudmusic.exe`）及其子进程的声音，需要 Windows 11；`Program = auto`（或留空）自动选：媒体会话（SMTC）正在播放的程序，没有的话是唯一在出声的程序；跟随的程序被玩家自己暂停、另一个程序开始播放时，就换到那个（mod 自己暂停的不算），一开始之后只有媒体会话能让它换程序，系统提示音之类的不会。`Sound`：`direct` = 直接听程序自己的声音，电台不出声，只跟着电台暂停/继续（不用设置，没有收音机效果）；`radio` = 通过电台听（带收音机效果，要把程序的输出设备改走）；`auto` = 程序在默认输出设备上就是 direct，在别的设备上就是 radio。direct 时程序的音量跟着游戏的电台走：下车熄火时淡出（0.5 秒，同时 1.5 秒降到 -96 dB），上车打火后 2.5 秒淡入，游戏设置里的电台音量，以及离车 85 米到 100 米渐渐减到约 -48 dB（和游戏电台一样）；mod 改的是音量合成器里程序的音量，离开时改回，游戏崩溃留下的会在下次启动时改回（原来的音量记在 `.asi` 旁边的 `SDRadio-app-volume.txt`）。切到这个台时，程序如果暂停着（auto 时：系统里只有它一个媒体会话），mod 会让它开始播放（Microsoft Store 版的程序如果实际是由同一个应用包里的另一个进程出声，就抓那个进程：Apple Music 的声音来自 `AMPLibraryAgent.exe`）：把这个程序的输出设备改成一个不用的设备（设置 → 系统 → 声音 → 音量合成器），或者把那个设备静音，就只会通过游戏电台听到它；不要在音量合成器里把程序本身静音，那样抓到的也是静音（日志里每 10 秒的电平会只有 -90 dBFS 左右）。mod 每 5 秒查一次这个程序在音量合成器里的会话：被静音、音量为 0，或者在默认输出设备上播放（会听到两份）时，日志里写一行 `WARNING`；被静音时 HUD 的歌名行也显示这条提示。HUD 上的歌名取自 Windows 的媒体会话（SMTC），网易云要在设置里勾选「SMTC」。`Pause = 1` 时，游戏里没在放这个台（换台、关电台、下车、暂停菜单）就让程序暂停，回来时继续（只恢复 mod 暂停的）。 |
| `[Spotify]` | `Device`, `Librespot` | `SDRadio`, 空 | `Source = spotify` 运行 `Librespot`（留空 = `.asi` 旁边的 `librespot.exe`），在 Spotify 的设备列表里显示为 `Device`；需要 Spotify Premium，登录凭据存在 `.asi` 旁边的 `SDRadio-spotify` 文件夹 |
| `[External]` | `Enabled`, `MediaSession`, `CaptureProcess`, `CaptureDevice` | 0, 空, 空, 空 | 实验功能（仅 `gpl/external-audio` 分支），目前只写日志：系统媒体会话、指定程序（或播放设备）的声音电平，以及该程序在音量合成器里的音量和是否静音；详见 ini 注释 |
| `[Debug]` | `Logging` | 1 | 写 `SDRadio.log`，出错时记录调用栈并写 `SDRadio-crash-<n>.dmp` |

### 自定义图标

把 PNG 命名为 `logo.png` 放进电台的文件夹（音乐文件夹本身，默认 `plugins\SDRadio`，或者某个子文件夹；直播电台用音乐文件夹本身的），重启游戏生效；删掉就回到自带的「私家台」。

- HUD 会把所有电台图标染成白色（原版的彩色图标也一样），所以只有**透明度**会显示：不透明的部分是白色，半透明的部分是半透明的白（可以做光晕），颜色会被忽略；
- 比例 2:1，推荐 512×256；其他尺寸会等比缩放进 512×256 并居中，不裁切（每边最多 16384 像素）；
- 没有透明背景的图会自动转成剪影：与图片边缘的明暗差越大越不透明，所以白纸上的黑色图案、黑底上的白色图案都可以；
- 可以参考自带图标 [`art/logo_512.png`](art/logo_512.png)，它由 [`art/neon.py`](art/neon.py) 生成。
- 日志里的 `logo:` 行写明用了哪张图、从透明度还是明暗得到的剪影，以及贴图包是否写好；
- `.asi` 必须在游戏文件夹里面（通常是 `plugins\`），而且路径只含英文字符，游戏才能读到贴图包；否则电台借用
  `[Music]` 的 `TextureName` / `TexturePack` 指定的游戏图标，日志里会说明原因。

### 编译

Visual Studio 2022（v143），Windows SDK 10.0.26100。项目需要放在工作区的 `mods\SDRadio`，工作区里还要有
`reference\minhook`（MinHook v1.3.4）、`reference\dr_libs` 和 `reference\stb`，它们的源码都随项目一起编译。

GitHub Actions 会对推送和 PR 按同样的布局编译（`-warnAsError`）并运行自动测试，依赖的确切版本见
`.github/reference.env`；同样的测试还会在 Linux 上用 Wine 再跑一遍（WineHQ 最新稳定版和 Ubuntu 24.04 自带的
Wine 9），Wine 报告的未实现函数汇总在运行摘要里。然后打包 `SDRadio.zip`，其中 Ultimate ASI Loader 的版本和
SHA-256 固定在 `.github/asi-loader.env`。推送到 `main` 且测试（包括 Wine 下的）通过的构建会发布为预发布版
`build-<N>`，并作为新版本上传到 Nexus Mods；在 GitHub 上把预发布版转为正式版，会把它上传到 Nexus 的主文件（`nexus-release.yml`）。`asi-loader.yml` 每月检查一次 Ultimate ASI Loader 的新版本，有新版时开 PR 更新 `asi-loader.env`；`reference.yml` 对编译所用的依赖做同样的检查，开 PR 更新 `reference.env`；Dependabot 每月更新 Actions 的版本。

### 致谢

这个 mod 用到或参考了下面这些人和项目的成果，在此致谢。

**研究资料**

- [SDmodding](https://github.com/SDmodding)，几乎全部出自 [sneakyevil](https://github.com/sneakyevil) 一人之手。这个 mod 用到了：
  - SDmodding 随 [SDK](https://github.com/SDmodding/SDK) 发布的 [Visual Studio 2022 项目模板](https://github.com/SDmodding/SDK/releases/tag/vs2022)：这个 mod 的 Visual Studio 工程源自这个模板，编译设置和以 `dllmain.cc` 为起点的源文件结构都来自它；
  - SDmodding 分享的游戏 v1.0 版 exe 和调试符号（PDB，Steam 首发版自带）：游戏的电台系统、Wwise 的文件读取和界面贴图包的结构都是从这里查到的；
  - [TheoryEngine](https://github.com/SDmodding/TheoryEngine)：电台图标贴图包的格式和游戏的字符串哈希；
  - [BigFileSystem](https://github.com/SDmodding/BigFileSystem)、[TheoryEngine](https://github.com/SDmodding/TheoryEngine)，以及 sneakyevil 的 [SD-BigFileExplorer](https://github.com/sneakyevil/SD-BigFileExplorer) 和 [Ekey](https://github.com/Ekey) 的 SDDEUnpacker 里的文件名列表：读取游戏资源包（`.big`）的工具是照着它们写的，电台列表 `Radios.xml`、电台 HUD 和横幅图参照的界面贴图都是用它找到的。
- Audiokinetic 的 [Wwise](https://www.audiokinetic.com)：游戏用的是 Wwise 2012.2。mod 生成的音频库（bank）格式是对游戏里的
  Wwise 逆向分析得到的，电台效果器的参数直接取自游戏自带的音频库。
- ID3、Vorbis comment 和 RIFF INFO 标签的格式规范：读取歌名和歌手。
- SHOUTcast / Icecast 的 ICY 元数据约定（流里每隔固定字节插入 `StreamTitle`）：网络电台的曲名。
- [radio-browser.info](https://www.radio-browser.info)（社区维护的网络电台目录）：ini 里推荐用它找台，测试网络电台时也用它找了 MP3 / Ogg 的台。
- [FH6 Universal Radio](https://github.com/g0ldyy/fh6-universal-radio)（g0ldyy，Forza Horizon 6 的电台 mod）：「把各种音源都转成 PCM，送进游戏自己的电台」「抓取其他程序的声音」和「用 librespot 接入 Spotify」这几个思路的参考；直播电台、网络电台、程序声音和 Spotify 的代码是独立编写的，没有用它的代码。
- Microsoft 的 [Application Loopback（按进程捕获）文档](https://learn.microsoft.com/windows/win32/api/audioclientactivationparams/ns-audioclientactivationparams-audioclient_activation_params)：抓取其他程序声音的代码照它编写。
- [librespot](https://github.com/librespot-org/librespot)（librespot 的开发者们，MIT）：开源的 Spotify Connect 客户端。选择 Spotify 音源时 mod 会运行它；它是单独的程序，不在 mod 里，也不在压缩包里。
- Scaleform（Autodesk）：游戏界面用的中间件，研究电台 HUD 时分析了它。

**mod 里包含的代码**（许可证全文见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)）

- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader)（ThirteenAG）：压缩包里的 `dinput8.dll`，让游戏加载 mod。它本身还包含 MinHook、[miniz](https://github.com/richgel999/miniz)（Rich Geldreich 等）和 [praydog](https://github.com/praydog) 的 FunctionHookMinHook。
- [MinHook](https://github.com/TsudaKageyu/minhook)（Tsuda Kageyu，内含 Vyacheslav Patkov 的 Hacker Disassembler Engine）：mod 靠它接入游戏。
- [dr_libs](https://github.com/mackron/dr_libs)（David Reid；dr_mp3 含 lieff 的 [minimp3](https://github.com/lieff/minimp3)）：解码 MP3、FLAC、WAV。
- [stb](https://github.com/nothings/stb)（Sean Barrett 等；stb_dxt 原作者 Fabian Giesen）：stb_vorbis 解码 OGG，stb_image、stb_dxt 处理 PNG 图标。
- [stb_image_resize](https://github.com/nothings/stb_image_resize)（Jeff Roberts 和 Jorge L Rodriguez）：缩放 PNG 图标。
- [C++/WinRT](https://github.com/microsoft/cppwinrt)（Microsoft）：读取系统媒体会话（SMTC），在 HUD 上显示其他程序正在放的歌名。
- Windows 的 Media Foundation（Microsoft，系统自带，不在 mod 里）：解码 M4A、WMA 等其他格式。
- [FH6 Universal Radio](https://github.com/g0ldyy/fh6-universal-radio)（g0ldyy，GPL-3.0）：仅限 `gpl/external-audio` 分支：分支上的实验功能（读取系统媒体会话、抓取其他程序的声音）的代码改编自它，所以这个分支的构建按 GPL-3.0 发布（见 [LICENSE](LICENSE)）。

**工具**

- [Wine](https://www.winehq.org)：自动测试也在 Linux 上的 Wine 里运行。
- [IDA Pro](https://hex-rays.com/ida-pro)（Hex-Rays）和 [ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp)（mrexodia）：分析游戏程序。
- [Pillow](https://python-pillow.org)：绘制「私家台」图标的脚本。
- [Claude Code](https://claude.com/claude-code)（Anthropic）：这个 mod 完全是用 Claude Fable 和 Opus vibe coding 写出来的，代码、文档和逆向分析都出自 Claude。
- 字体：「私家台」的灯管照 [Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC) Bold 的字形描出；横幅图和图标用了 [Noto Sans SC/TC](https://fonts.google.com/noto)、[Teko](https://fonts.google.com/specimen/Teko)、[Barlow Condensed](https://fonts.google.com/specimen/Barlow+Condensed) 和 Microsoft 的 Bahnschrift。

**游戏与商标**

《热血无赖：终极版》（Sleeping Dogs: Definitive Edition）由 United Front Games 开发、Square Enix 发行，游戏及其内容的版权归 Square Enix 所有。游戏里的电台、音乐和电台图标归各自的权利人所有（ini 注释里列出的是游戏自带电台的图标名）。横幅图和图标仿照游戏的菜单界面重新绘制，没有使用游戏原图。Wwise 是 Audiokinetic 的商标，Scaleform 是 Autodesk 的商标。

与 Square Enix、United Front Games、Audiokinetic、Autodesk 均无关联。

## English

### How it works

The game's radio is data-driven end to end, so the mod adds data and serves files; no game logic is patched:

1. **Station list**: the game reads `Radios.xml` from the XML cache in `Global.big`. The mod hooks that read
   and appends a `<Station>` for the music folder's own files and one for each subfolder, with one `<Track>`
   per music file. The HUD and station cycling follow by themselves. Station IDs stop at 44 (the game has 11):
   the Wwise IDs the mod generates were checked against the game's sound packages and don't clash through 44.
2. **Bank**: the mod generates the station's Wwise bank at runtime (per track a streamed Sound + Play event),
   under the car radio's own bus, effect and RTPCs, so volume, the car-radio sound, pausing and dialogue
   ducking behave like the original stations.
3. **Streams**: Wwise's low-level file I/O is hooked; our file IDs become virtual files: the bank, or each
   track decoded on the fly into a 16-bit stereo WAV.
4. At the end of a track the game's own logic picks the next one at random.
5. **Logo**: at startup the mod turns the logo into a UI texture pack in the game's format,
   `SDRadio-logo.perm.bin` and `.temp.bin` next to the `.asi`, and the station list names that pack by a
   relative path. No archive has that path, so the game reads the files from disk, just as it loads its own
   stations' logos: no hooks, and no other station's logo is touched. See [Custom logo](#custom-logo) below.
6. **Live station (experimental, `[Live]`)**: a second station playing a real-time source. Its tracks are
   WAVs that declare an hour; whatever position the game reads, the mod hands it the next audio from a 10 s
   ring, starting 5 s behind the newest as a cushion. Reads complete at once and never wait for the source
   (silence while it is late, then it rebuffers), since a pending read holds one of the game's audio I/O
   slots: waiting reads made the game hitch. Sources so far: a test signal, **another program's sound** (Windows 11 process
   loopback; see the settings below), **Spotify** (librespot run as a Spotify Connect device, its PCM read from
   a pipe) and **internet radio**: an MP3 or Ogg Vorbis stream fetched with WinHTTP (system proxy, .m3u / .pls followed), titles
   from ICY metadata or Vorbis comments, resampled to 48 kHz, fed in real time, reconnecting on errors.
   The HUD shows the current title (the station's host name until it names one); titles also go to the log.

Details and reverse-engineering notes: [CLAUDE.md](CLAUDE.md) and
[docs/radio-internals.md](docs/radio-internals.md).

**Formats**: MP3, FLAC, WAV and Ogg Vorbis are decoded by the mod itself (dr_libs, stb_vorbis), identical on
every platform; M4A/AAC, WMA and others go through Windows Media Foundation, which under Wine/Proton depends
on the build. Multichannel tracks (5.1, 7.1...) go to the game's audio engine (Wwise) in their own layout
instead of being folded to stereo by the mod: each channel plays on its speaker with surround speakers or
SDAtmos, and Wwise folds them into a stereo output itself (centre and surrounds at -3 dB, LFE dropped). Rare
layouts Wwise doesn't map (e.g. 6.1) are folded to stereo by the mod with the same coefficients; mono is still
played on both sides. Titles and artists come from ID3, Vorbis comments or RIFF INFO, else the file name; legacy GBK
Chinese tags are recognized. The log names the decoder used for each track.

Status: verified in game on Windows (FLAC); MP3/OGG/M4A and the game on Linux /
macOS (Proton, Wine, CrossOver) not yet tested (the automated tests pass under Wine 11 and Wine 9). The live
station and internet radio play in game on Windows; the HUD shows the current song title (Chinese
included, tested with the Chinese translation pack installed); occasional game
hitches (reads that waited for the source) and the radio sometimes sticking after switching between SDRadio's
two stations (a game HUD bug triggered by their shared logo) are fixed and confirmed in game. AAC, Opus and FLAC internet streams aren't supported yet.

### Requirements

- Both released builds of Sleeping Dogs: Definitive Edition (the current one verified in game; the signatures
  match uniquely in the legacy v1.0 too), Windows 10/11 x64; Proton, Wine and CrossOver on Linux/macOS are
  intended to work too. The mod finds the game's functions by byte signatures; if they aren't found, the log
  says "game functions missing, no station" and nothing is changed.
- Any ASI loader, e.g. [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader)
  (`SDRadio.zip` includes it as `dinput8.dll`). Under Wine/Proton it needs the launch option
  `WINEDLLOVERRIDES="dinput8=n,b" %command%`.

### Downloads

Every version on [Releases](https://github.com/aUsernameWoW/sleeping-dogs-custom-radio/releases) has:

| File | Contents |
| --- | --- |
| `SDRadio.zip` | Unpacks into the game folder: `dinput8.dll` (Ultimate ASI Loader) + `plugins\SDRadio.asi` + the music folder `plugins\SDRadio\` + notices |
| `SDRadio.asi` | The mod alone, for the `plugins\` folder of an existing loader |
| `SDRadio.pdb` | Debug symbols, only needed to read crash dumps |
| `THIRD-PARTY-NOTICES.md` | Licenses of the third-party code |

Every commit on `main` is built, tested and published as a prerelease `build-<N>` (not tested in game).
Builds verified in game are promoted to full releases; the README's download link points to the newest one.
On Nexus Mods the main file "SDRadio" is the full release and "SDRadio Beta Build" follows the
prereleases; both are the same `SDRadio.zip`.

Builds since October 2026 carry a signed [build provenance attestation](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations) for the
`.zip`, `.asi` and `.pdb`: with the [GitHub CLI](https://cli.github.com/),
`gh attestation verify SDRadio.zip -R aUsernameWoW/sleeping-dogs-custom-radio` checks that a downloaded file was built by
this repository's CI, and from which commit.

If you already have an ASI loader, just put `SDRadio.asi` where it loads plugins from (usually `plugins\`).
`SDRadio.ini`, `SDRadio.log` and the default music folder `SDRadio\` are next to the `.asi`.

### Settings (`SDRadio.ini`, UTF-8)

An ini from before 2026-11-24 is moved to this layout when the game starts, every setting kept and the old file
left as `SDRadio.ini.bak`; missing keys are added with their defaults. Old to new: `[Station] Name` / `MusicFolder`
-> `[Music] Name` / `Folder`; `Default` + `KeepLast` -> `[Car] Station` (`Default = off` -> `game`, else
`Default` with `KeepLast = 0`, `last` with `KeepLast = 1` or none); `[Live] Enabled = 0` -> `Source = off`; `Url` ->
`[Radio] Url`; `App` / `AppSound` / `PauseApp` -> `[App] Program` / `Sound` / `Pause`; `Librespot` / `SpotifyName`
-> `[Spotify] Librespot` / `Device`. A `config:` line in the log says what was done.

| Section | Key | Default | Effect |
| --- | --- | --- | --- |
| `[Music]` | `Folder` | empty | Music folder; empty = `SDRadio` next to the `.asi`, relative paths are relative to `plugins`. Each subfolder (with the folders inside it) is a station of its own, in name order; up to 33 stations (the live one included), 255 tracks each |
| `[Music]` | `Name` | `SDRADIO` | HUD name of the station made of the files right in the music folder, at most 63 bytes (a subfolder's station is named after the folder) |
| `[Music]` | `CustomLogo` | 1 | Not in the default ini; add it when needed. HUD logo: 1 = `logo.png` from the station's folder, else SDRadio's own (私家台); 0 = the game logo below |
| `[Music]` | `TextureName`, `TexturePack` | `Logo_Softly`, `Radio_Softly_TexturePack` | Not in the default ini. With `CustomLogo = 0`, the game station logo to borrow: `Logo_<X>` / `Radio_<X>_TexturePack`, `<X>` one of `H_Klub`, `WarpRecords`, `NinjaTune`, `RoadRunnerRecords`, `RealFM`, `Kerrang`, `Saggittarius`, `DaptoneRecords`, `Softly`, `BooseyHawkes` |
| `[Car]` | `Station` | `last` | The station when getting into a car. `last` = getting into another car, the radio stays on the station it was last tuned to (the game's own included, HKPD never), SDRadio's first music station before any has been tuned to in a session; `sdradio` = SDRadio's first music station in every car (else the live one); `live` = the live station in every car (else the first music one); `game` = as the game does, the car's own station. A police or emergency car's HKPD, the station restored in the car you just left, a car without a station of its own (what plays goes on) and stations set by missions or scripts stay as the game has them |
| `[Live]` | `Source`, `Name` | `off`, `SDRADIO LIVE` | Experimental: a second station playing a real-time source. `Source = test` is a test signal (a beep every second); `Source = radio` plays the internet radio at `[Radio] Url`: an MP3 or Ogg Vorbis stream, or an .m3u / .pls pointing at one (find stations at [radio-browser.info](https://www.radio-browser.info)). AAC, Opus and FLAC stations aren't supported yet (the log says so). The HUD shows the current song title (the host name until the station names one); titles also go to the log. `off` = no live station |
| `[Radio]` | `Url` | empty | The internet radio for `Source = radio` (above) |
| `[App]` | `Program`, `Sound`, `Pause` | `auto`, `auto`, 1 | `Source = app` plays the sound of the process `Program` (e.g. `AppleMusic.exe`, `cloudmusic.exe`) and its children; needs Windows 11; `Program = auto` (or empty) picks it: the program whose media session (SMTC) plays, else the only program making sound; when the player pauses the followed program and another starts playing, it moves there (a pause the mod made doesn't count), and after the first pick only a media session moves it, never a notification sound. `Sound`: `direct` = the program's own sound, the station stays silent and only pauses/resumes it (no setup, no radio effect); `radio` = through the station (the radio effect; send the program to another output device); `auto` = direct while it plays on the default output device, radio on another. While direct the program's volume follows the game's radio: the fade out as you get out and the engine stops (0.5 s, and 1.5 s down to -96 dB), the 2.5 s fade in as you start it, the radio volume setting, and a fade from 85 m to 100 m away from the car down to about -48 dB (as the game's radio does); the mod changes the program's volume mixer volume and puts it back when you leave, or at the next start after a crash (the original volume is kept in `SDRadio-app-volume.txt` next to the `.asi`). Tuning in starts the program if it's paused (with auto: if it's the only media session) (for a Microsoft Store app whose sound really comes from another process of its package, that process: Apple Music plays from `AMPLibraryAgent.exe`). Send that program to an output device you don't listen to (Settings > System > Sound > Volume mixer) or mute that device, and you hear it only through the game's radio; don't mute the program itself in the mixer, that silences the capture too (the log's 10-second level then stays around -90 dBFS). Every 5 s the mod reads the program's volume mixer sessions and logs a `WARNING` when one plays muted, at 0, or on the default output device (heard twice); while it's muted the HUD's song line says so too. The HUD's song comes from the program's Windows media session (SMTC); NetEase Cloud Music needs "SMTC" ticked in its settings. With `Pause = 1` the program is paused while the game doesn't play this station (another station, radio off, out of the car, the pause menu) and resumed when it does (only a pause the mod made). |
| `[Spotify]` | `Device`, `Librespot` | `SDRadio`, empty | `Source = spotify` runs `Librespot` (empty = `librespot.exe` next to the `.asi`), shown in Spotify's device list as `Device`; needs Spotify Premium; its credentials are kept in `SDRadio-spotify` next to the `.asi` |
| `[External]` | `Enabled`, `MediaSession`, `CaptureProcess`, `CaptureDevice` | 0, empty, empty, empty | Experimental (`gpl/external-audio` branch only), diagnostics for now: logs the media sessions, the audio level captured from a program (or a playback device) and that program's volume-mixer volume and mute; see the ini comments |
| `[Debug]` | `Logging` | 1 | Write `SDRadio.log`; on a crash, log the stack and write `SDRadio-crash-<n>.dmp` |

### Custom logo

Name a PNG `logo.png` and put it into the station's folder (the music folder itself, `plugins\SDRadio` by
default, or a subfolder; the live station uses the music folder's), then restart the game; delete it to get SDRadio's own logo (私家台) back.

- The HUD tints every station logo white (the game's colored ones too), so only **transparency** shows:
  opaque parts are white, translucent parts translucent white (a glow works), colors are ignored;
- 2:1, 512×256 recommended; other sizes are scaled into 512×256 and centered, never cropped (at most 16384
  pixels a side);
- a picture without transparency becomes a silhouette of what differs from its border in brightness, so
  black on white paper and white on black both work;
- SDRadio's own logo is [`art/logo_512.png`](art/logo_512.png), made by [`art/neon.py`](art/neon.py).
- The log's `logo:` lines name the picture used, whether the silhouette came from its transparency or its
  brightness, and whether the pack was written;
- the `.asi` must be inside the game folder (usually `plugins\`) in a path of English characters for the game
  to read the pack; otherwise the station borrows the game logo named by `[Music] TextureName` / `TexturePack`, and the
  log says why.

### Building

Visual Studio 2022 (v143), Windows SDK 10.0.26100. The project expects to sit at `mods\SDRadio` in a
workspace that also has `reference\minhook` (MinHook v1.3.4), `reference\dr_libs` and `reference\stb`, all
compiled from source with the project.

GitHub Actions builds pushes and pull requests in that same layout (with `-warnAsError`) and runs the
automated tests; `.github/reference.env` lists the exact dependency versions. The same tests then run again
on Linux under Wine (WineHQ's newest stable and Ubuntu 24.04's Wine 9), with the functions Wine reports as
unimplemented summarized in the run summary. It then packages `SDRadio.zip`, with the Ultimate ASI Loader
version and SHA-256 pinned in `.github/asi-loader.env`. Builds of `main` that pass (under Wine too) are
published as prereleases `build-<N>` and uploaded to Nexus Mods as a new version; promoting a prerelease to
a full release on GitHub uploads it to the Nexus main file (`nexus-release.yml`). `asi-loader.yml` checks
monthly for a new Ultimate ASI Loader release and opens a PR that updates `asi-loader.env`, `reference.yml` does the same for the
libraries the build compiles against (`reference.env`), and Dependabot updates the Actions monthly.

### Credits

This mod uses or builds on the work of these people and projects. Thank you.

**Research**

- [SDmodding](https://github.com/SDmodding), almost all of it the work of one person, [sneakyevil](https://github.com/sneakyevil). This mod used:
  - the [Visual Studio 2022 project template](https://github.com/SDmodding/SDK/releases/tag/vs2022) released with SDmodding's [SDK](https://github.com/SDmodding/SDK): the mod's Visual Studio project derives from it, including its build settings and the source layout that starts at `dllmain.cc`;
  - the game's v1.0 exe and its debug symbols (PDB, shipped with the original Steam release), shared by
    SDmodding: the game's radio system, Wwise's file I/O and the UI texture packs were worked out from them;
  - [TheoryEngine](https://github.com/SDmodding/TheoryEngine): the format of the station logo's texture pack and the game's string hash;
  - [BigFileSystem](https://github.com/SDmodding/BigFileSystem), [TheoryEngine](https://github.com/SDmodding/TheoryEngine), and the file name lists in sneakyevil's [SD-BigFileExplorer](https://github.com/sneakyevil/SD-BigFileExplorer) and in [Ekey](https://github.com/Ekey)'s
    SDDEUnpacker: the tool that reads the game's `.big` archives follows them; the station list `Radios.xml`, the radio HUD and the UI textures the banner is modelled on were
    found with it.
- Audiokinetic's [Wwise](https://www.audiokinetic.com): the game uses Wwise 2012.2. The format of the bank the mod
  generates was reverse-engineered from the game's Wwise, and the radio effect's parameters are copied from the
  game's own banks.
- The ID3, Vorbis comment and RIFF INFO tag specifications: reading titles and artists.
- The SHOUTcast / Icecast ICY metadata convention (`StreamTitle` blocks every N bytes of the stream): internet
  radio titles.
- [radio-browser.info](https://www.radio-browser.info) (a community-run directory of internet radio): suggested
  in the ini for finding stations, and used to find MP3 / Ogg stations for testing.
- [FH6 Universal Radio](https://github.com/g0ldyy/fh6-universal-radio) (g0ldyy, a radio mod for Forza Horizon 6):
  the ideas of turning every source into PCM fed to the game's own radio, of capturing another program's sound
  and of Spotify through librespot; the live station, internet radio, app capture and Spotify source were
  written independently, with none of its code.
- Microsoft's [application loopback (process loopback) documentation](https://learn.microsoft.com/windows/win32/api/audioclientactivationparams/ns-audioclientactivationparams-audioclient_activation_params):
  the app capture is written from it.
- [librespot](https://github.com/librespot-org/librespot) (the librespot contributors, MIT): the open-source Spotify
  Connect client the mod runs for the Spotify source; a separate program, in neither the mod nor the zip.
- Scaleform (Autodesk): the game's UI middleware, analyzed while studying the radio HUD.

**Code in the mod** (full license texts in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md))

- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) (ThirteenAG): the `dinput8.dll` in the zip, which makes the game load mods.
  It contains MinHook, [miniz](https://github.com/richgel999/miniz) (Rich Geldreich and others) and [praydog](https://github.com/praydog)'s FunctionHookMinHook.
- [MinHook](https://github.com/TsudaKageyu/minhook) (Tsuda Kageyu, with Vyacheslav Patkov's Hacker Disassembler Engine): how the mod hooks into the game.
- [dr_libs](https://github.com/mackron/dr_libs) (David Reid; dr_mp3 contains lieff's
  [minimp3](https://github.com/lieff/minimp3)): decoding MP3, FLAC and WAV.
- [stb](https://github.com/nothings/stb) (Sean Barrett and others; stb_dxt originally by Fabian Giesen):
  stb_vorbis decodes OGG; stb_image and stb_dxt handle the PNG logo.
- [stb_image_resize](https://github.com/nothings/stb_image_resize) (Jeff Roberts and Jorge L Rodriguez): resizes
  the PNG logo.
- [C++/WinRT](https://github.com/microsoft/cppwinrt) (Microsoft): reads the system media sessions (SMTC) for the
  song another program plays, shown on the HUD.
- Windows Media Foundation (Microsoft; part of Windows, not of the mod): decoding M4A, WMA and other formats.
- [FH6 Universal Radio](https://github.com/g0ldyy/fh6-universal-radio) (g0ldyy, GPL-3.0): only on the
  `gpl/external-audio` branch, whose experimental code (reading the system's media sessions, capturing another
  program's audio) is adapted from it; that branch's builds are therefore under the GPL-3.0 ([LICENSE](LICENSE)).

**Tools**

- [Wine](https://www.winehq.org): the automated tests also run under Wine on Linux.
- [IDA Pro](https://hex-rays.com/ida-pro) (Hex-Rays) and [ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) (mrexodia): analyzing the game's code.
- [Pillow](https://python-pillow.org): the script that draws the 私家台 logo.
- [Claude Code](https://claude.com/claude-code) (Anthropic): this mod was fully vibe-coded with Claude Fable and Opus; its code,
  documentation and reverse engineering are all Claude's.
- Fonts: the 私家台 tubes are traced over [Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC) Bold;
  the banner and the icon use [Noto Sans SC/TC](https://fonts.google.com/noto), [Teko](https://fonts.google.com/specimen/Teko), [Barlow Condensed](https://fonts.google.com/specimen/Barlow+Condensed) and Microsoft's Bahnschrift.

**The game and trademarks**

Sleeping Dogs: Definitive Edition was developed by United Front Games and published by Square Enix; the game
and its content are © Square Enix. The game's stations, music and station logos belong to their owners (the
ini's comments list the logo names of the game's stations). The banner and the icon redraw the look of the game's menus; no game art is used in them. Wwise is a trademark of Audiokinetic,
Scaleform a trademark of Autodesk.

Not affiliated with Square Enix, United Front Games, Audiokinetic or Autodesk.
