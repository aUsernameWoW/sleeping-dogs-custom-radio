# Sleeping Dogs: Definitive Edition — custom radio station (SDRadio)

![SDRadio: 私家台 in magenta neon tubes beside a music folder whose songs become a station on the game's radio HUD](assets/banner.png)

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

## 中文

给《热血无赖：终极版》的车载电台加上新电台，播放你自己的音乐（每个文件夹一个台）。它们和游戏自带的电台完全一样：切台时显示台名、图标和“歌手 - 歌名”，一首放完自动换下一首（随机，避开刚放过的），音量、车内收音机的音效、暂停和对话时自动压低也都和原版电台一致。

状态：Windows 上已在游戏内验证（FLAC）；Linux / Steam Deck / macOS 还没测试。

> 适用于**任何版本**的《热血无赖：终极版》，Windows 10/11 64 位。想了解原理、自己编译，或已经装过其他 mod，请看 [ADVANCED.md](ADVANCED.md)。

### 安装（大约三分钟）

**第 1 步：下载**

点这里下载 **[SDRadio.zip](https://github.com/aUsernameWoW/sleeping-dogs-custom-radio/releases/latest/download/SDRadio.zip)**。也可以在 [Nexus Mods](https://www.nexusmods.com/sleepingdogsdefinitiveedition/mods/175?tab=files) 的 Files
页面下载主文件 “SDRadio”，内容相同。

压缩包里只有这些：

```text
dinput8.dll                  ← Ultimate ASI Loader：让游戏加载 mod 的“加载器”
plugins\
    SDRadio.asi              ← mod 本体
    SDRadio-THIRD-PARTY-NOTICES.md
    SDRadio\                 ← 你的音乐放在这里
        PUT-YOUR-MUSIC-HERE.txt
```

**第 2 步：打开游戏文件夹**

1. 打开 Steam，进入「库」。
2. 在左侧列表里右键点「Sleeping Dogs: Definitive Edition」→「管理」→「浏览本地文件」。
3. 弹出来的就是游戏文件夹，里面有 `sdhdship.exe`（如果电脑不显示扩展名，就是一个叫 `sdhdship` 的程序）。

**第 3 步：把文件放进去**

1. 双击打开下载的 `SDRadio.zip`。
2. 选中里面的 `dinput8.dll` 和 `plugins` 文件夹，一起拖进游戏文件夹。
3. 如果 Windows 弹出「替换或跳过文件」，说明游戏文件夹里已经有 `dinput8.dll` 了（你以前装过别的 mod，加载器已经在了），选「跳过该文件」。已有的 `plugins` 文件夹会自动合并，不用管。

**第 4 步：放入音乐**

把你的音乐文件复制到游戏文件夹里的 `plugins\SDRadio`。放好后应该是这样（只列出相关的部分）：

```text
SleepingDogsDefinitiveEdition\
    sdhdship.exe
    dinput8.dll
    plugins\
        SDRadio.asi
        SDRadio\
            歌曲1.mp3
            流行\
                01 歌曲2.flac
            摇滚\
                某张专辑\
                    01 歌曲3.flac
```

- 支持 MP3、FLAC、WAV、OGG，也支持 M4A/AAC、WMA；
- 直接放在 `SDRadio` 里的歌组成一个电台，台名默认是 “SDRADIO”；
- **每个子文件夹是一个单独的电台**，台名就是文件夹名（上面的例子是「流行」和「摇滚」两个台）。子文件夹里面再分的文件夹都算进这个台；
- 每个电台最多 255 首，最多可以有 33 个电台；
- 歌名和歌手从音乐文件自带的信息里读取，没有的话就用文件名。

**第 5 步：在游戏里收听**

照常从 Steam 启动游戏，上一辆车，像平时一样切换电台。新电台排在所有电台的**最后**，图标是霓虹灯风格的「私家台」。换上一辆新车时，收音机默认就会直接放 SDRadio 的第一个电台（警车里的警方频道、任务指定的电台除外）。

### 常见问题

**切台时找不到新电台**

- 看看 `plugins` 里有没有出现 `SDRadio.ini` 和 `SDRadio.log`。没有的话说明 mod 没被加载：检查 `dinput8.dll`
  是否和 `sdhdship.exe` 在同一层（不要多套一层文件夹），杀毒软件有没有删掉它（ASI 加载器偶尔会被误报，可以从隔离区还原并把游戏文件夹加入排除项）；如果第 3 步跳过了原有的 `dinput8.dll`，那个文件可能不是 ASI 加载器，备份后换成压缩包里的；
- 确认 `plugins\SDRadio` 里有音乐文件。改动音乐文件夹后要重启游戏；
- 还是不行的话，按下面的方法反馈，并附上 `plugins\SDRadio.log`。

**有的歌放不出来**

M4A/AAC、WMA 这类格式靠 Windows 自带的解码器，个别文件可能不行。换成 MP3 或 FLAC 最稳。放不出来的歌会在 `plugins\SDRadio.log` 里留一行 `skipping ...`；一个文件夹里一首能放的都没有时，这个台不会出现。

杜比（Dolby Digital / Dolby Digital Plus，也叫 AC-3 / E-AC-3）编码的歌是常见的一种：例如 Apple Music 下载的杜比全景声版本，它们也是 `.m4a`。新装的 Windows 11 不再自带这个解码器（Apple Music 能放是因为它用自己的解码器）。可以从 Microsoft Store 免费安装杜比官方的「Dolby Digital Plus decoder for PC OEMs」（页面上写着给电脑厂商预装用，但个人也能直接安装），或者在命令行运行 `winget install --id 9NVJQJBDKN97 --source msstore`，装完重启游戏即可。另外，杜比全景声版本的混音通常比普通版本小声很多（我们测的一首比普通版本的歌低了约 12 dB），这是歌曲本身的音量，不是 mod 的问题。

**想改台名或者换音乐文件夹**

子文件夹电台的台名就是文件夹名，改文件夹名即可。直接放在 `SDRadio` 里的那个台，用记事本打开 `plugins\SDRadio.ini` 改 `[Music]` 里的 `Name`，改完保存，重启游戏。每一项都有中文说明。旧版本的 ini 会在游戏启动时自动换成新的写法，设置不变，原文件留作 `SDRadio.ini.bak`。台名最多约 21 个汉字。

**上车时放哪个台**

默认（`[Car]` 里的 `Station = last`）：换上另一辆车时继续放你上次听的电台，游戏自带的台也算，不用每次切回来；这一局的第一辆车放 SDRadio。改成 `sdradio` 就每辆车都放 SDRadio 排在最前面的音乐电台，`live` 每辆车都放直播电台，`game` 和原版游戏一样放这辆车自己的台。警车/救护车里的 HKPD 不算「上次的电台」。

**想换成自己画的电台图标**

1. 画一张比例 2:1 的图（推荐 512×256），背景透明，存成 PNG；
2. 命名为 `logo.png`，放进这个电台的文件夹：`plugins\SDRadio` 里的就给 SDRADIO 台用，放进某个子文件夹就给那个台用；
3. 重启游戏。

游戏会把所有电台图标显示成白色，所以显示出来的是图案的形状，不是颜色。删掉 `logo.png` 就回到自带的图标。

**想在车里听网络电台（实验功能）**

用记事本打开 `plugins\SDRadio.ini`，在 `[Live]` 那一段里把 `Source` 改成 `radio`，再在 `[Radio]` 里的 `Url` 填上电台的流地址（例如 `https://stream.radioparadise.com/mp3-128`），保存后重启游戏。切台时会多出一个「SDRADIO LIVE」，连上后几秒内出声。目前只支持 MP3 和 Ogg Vorbis 格式的电台，可以在 [radio-browser.info](https://www.radio-browser.info) 按格式（codec）找台。HUD 上显示电台正在放的歌名（电台还没报歌名时显示它的网址）。

**想在车里听 Apple Music、Spotify、网易云音乐等程序放的歌（实验功能，需要 Windows 11）**

用记事本打开 `plugins\SDRadio.ini`，在 `[Live]` 那一段里把 `Source` 改成 `app`，`[App]` 里的 `Program` 保持 `auto`（或者留空），保存后重启游戏。`auto` 会自动找正在放歌的程序：Windows 媒体浮窗里显示正在播放的那个，没有的话就是唯一一个正在出声的程序；你换了个播放器放歌，它也会跟过去。想固定某个程序，就把 `Program` 改成它的进程名，例如 `AppleMusic.exe`（Microsoft Store 里的 Apple Music）、`Spotify.exe` 或 `cloudmusic.exe`（网易云音乐）（进程名可以在任务管理器的「详细信息」页找）。切到「SDRADIO LIVE」，程序就开始放歌（它暂停着也没关系，只要 Windows 媒体浮窗里只有它一个）；切走、关电台或打开暂停菜单时它会暂停。什么都不用设置：你听到的是程序自己的声音，电台本身不出声（`[App]` 里的 `Sound = auto`）。它的音量跟着游戏的电台走：下车熄火时和游戏电台一样淡出，上车打火后淡入，打开/关闭暂停菜单时淡出暂停、淡入继续，游戏设置里的电台音量对它也有效。mod 是通过音量合成器里这个程序的音量来做的，离开时会改回你原来的音量。想让歌声完整地走游戏的电台混音（慢动作时的效果、血量低时变闷等）：打开 Windows 的 设置 → 系统 → 声音 → 音量合成器，把这个程序的输出设备改成一个你不用的设备（例如显示器的扬声器、Steam Streaming Speakers），或者把那个设备静音，mod 发现程序不在默认设备上，就会改为通过电台播放它。**网易云音乐不听 Windows 的这个设置**，要在网易云自己的设置里把音频输出设备改成那个设备（例如「WASAPI: Steam Streaming Speakers」）。**不要在音量合成器里把程序本身静音**，那样游戏里也听不到了：程序的声音本来就只该从游戏里听到，改完输出设备后程序那边「没声音」是正常的。如果程序被静音了，`plugins\SDRadio.log` 里会写一行 `WARNING` 提醒你；被静音时 HUD 的歌名那一行也会直接显示「AppleMusic.exe is muted in the volume mixer」。HUD 上会显示程序正在放的歌名（取自 Windows 的媒体信息，也就是按音量键时弹出的那个浮窗里的内容）；Apple Music 和 Spotify 默认就有，网易云音乐需要在它的设置里勾选「SMTC」才会提供歌名。同样借助 SMTC，换到别的台、关掉电台、下车或打开暂停菜单时，程序会自动暂停，回到这个台时继续播放（只恢复 mod 暂停的；不想要这个功能就在 ini 的 `[App]` 里把 `Pause` 改成 `0`）。

**想在车里听 Spotify（实验功能，需要 Spotify Premium）**

mod 可以运行 [librespot](https://github.com/librespot-org/librespot)（一个开源的 Spotify Connect 客户端），把游戏变成一个 Spotify 的播放设备。librespot 不在压缩包里，需要自己准备 `librespot.exe` 放到 `plugins` 文件夹（装了 Rust 的话可以用 `cargo install librespot` 编译）。然后用记事本打开 `plugins\SDRadio.ini`，在 `[Live]` 那一段里把 `Source` 改成 `spotify`，保存后重启游戏。切到「SDRADIO LIVE」后，在同一网络里的手机或电脑上打开 Spotify，从「设备」列表里选「SDRadio」，歌就会从游戏电台里放出来，HUD 上显示歌名。第一次运行时 Windows 防火墙可能会询问是否允许 librespot 访问网络，需要允许，Spotify 才能找到它。离开这个台时音乐会停在原处，回来时继续。注意：librespot 是非官方客户端，使用它不符合 Spotify 的服务条款，请自行斟酌。

**更新**

下载新的 `SDRadio.zip`，只把里面的 `plugins` 文件夹拖进游戏文件夹，Windows 询问时选「替换目标中的文件」。你的音乐和 `SDRadio.ini` 不会受影响。

**卸载**

删掉 `plugins` 里所有名字以 `SDRadio` 开头的文件，以及 `SDRadio` 文件夹（里面是你自己的音乐，需要的话先移走）。如果 `plugins` 里已经没有其他 `.asi` 文件了，`dinput8.dll` 也可以删掉。

**Linux / Steam Deck**

还没测试。按上面的步骤装好后，在 Steam 里右键游戏 →「属性」→「启动选项」，填入
`WINEDLLOVERRIDES="dinput8=n,b" %command%`，否则 Proton 不会加载 `dinput8.dll`。M4A/AAC、WMA 在 Proton 下不一定能播放，建议用 MP3、FLAC 或 OGG。

**遇到问题怎么反馈**

在 [GitHub Issues](https://github.com/aUsernameWoW/sleeping-dogs-custom-radio/issues) 或 Nexus Mods 页面的
Bugs 标签里说明情况，并附上 `plugins\SDRadio.log`。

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

Adds stations to the car radio that play your own music, one per folder. They work just like the game's own
stations: the name, logo and "artist - title" on screen when you switch to it, the next track starts by itself (random,
avoiding recent ones), and volume, the car-radio sound, pausing and turning down for dialogue behave like the
original stations.

Status: verified in game on Windows (FLAC); Linux / Steam Deck / macOS not yet tested.

> Works with **any version** of Sleeping Dogs: Definitive Edition, Windows 10/11 64-bit. For how it works,
> building it, or adding it to an existing mod setup, see [ADVANCED.md](ADVANCED.md).

### Installing (about three minutes)

**Step 1: download**

Download **[SDRadio.zip](https://github.com/aUsernameWoW/sleeping-dogs-custom-radio/releases/latest/download/SDRadio.zip)**.
The main file "SDRadio" on the Files tab of [Nexus Mods](https://www.nexusmods.com/sleepingdogsdefinitiveedition/mods/175?tab=files)
is the same thing.

The zip holds only this:

```text
dinput8.dll                  ← Ultimate ASI Loader: the "loader" that makes the game load mods
plugins\
    SDRadio.asi              ← the mod itself
    SDRadio-THIRD-PARTY-NOTICES.md
    SDRadio\                 ← your music goes here
        PUT-YOUR-MUSIC-HERE.txt
```

**Step 2: open the game folder**

1. Open Steam and go to your Library.
2. Right-click "Sleeping Dogs: Definitive Edition" in the list on the left → Manage → Browse local files.
3. The folder that opens is the game folder. It contains `sdhdship.exe` (shown as just `sdhdship` if
   Windows hides file extensions).

**Step 3: copy the files in**

1. Double-click the downloaded `SDRadio.zip` to open it.
2. Select `dinput8.dll` and the `plugins` folder inside and drag both into the game folder.
3. If Windows shows "Replace or Skip Files", the game folder already has a `dinput8.dll` (you already have a
   loader from another mod): choose "Skip this file". An existing `plugins` folder is merged automatically.

**Step 4: add your music**

Copy your music files into `plugins\SDRadio` in the game folder. It should then look like this (only the
relevant parts):

```text
SleepingDogsDefinitiveEdition\
    sdhdship.exe
    dinput8.dll
    plugins\
        SDRadio.asi
        SDRadio\
            Song 1.mp3
            Pop\
                01 Song 2.flac
            Rock\
                Some Album\
                    01 Song 3.flac
```

- MP3, FLAC, WAV and OGG work, and so do M4A/AAC and WMA;
- the files right in `SDRadio` make one station, named "SDRADIO" by default;
- **each subfolder is a station of its own**, named after the folder ("Pop" and "Rock" above); folders inside it
  belong to that station;
- up to 255 tracks per station and up to 33 stations;
- titles and artists come from the music files' own tags, or else the file name.

**Step 5: listen in game**

Start the game from Steam as usual, get into a car and switch radio stations as you normally would. The new
stations come **last**, with a neon 私家台 ("private station") logo. Getting into another car, the radio plays
SDRadio's first station straight away (except a police car's scanner and stations set by missions).

### FAQ

**The new station doesn't show up**

- Check whether `SDRadio.ini` and `SDRadio.log` appeared in `plugins`. If not, the mod wasn't loaded: check
  that `dinput8.dll` is next to `sdhdship.exe` (no extra folder level) and that your antivirus didn't remove it
  (ASI loaders are sometimes flagged by mistake; restore it from quarantine and exclude the game folder). If
  you skipped an existing `dinput8.dll` in step 3, that file may not be an ASI loader; move it somewhere safe
  and use the one from the zip;
- make sure there is music in `plugins\SDRadio`. Restart the game after changing the music folder;
- if it still doesn't work, report it as described below and attach `plugins\SDRadio.log`.

**Some tracks don't play**

M4A/AAC, WMA and similar formats go through Windows' own decoders, and the odd file may not work. MP3 or FLAC
is the safest. A track that can't play leaves a `skipping ...` line in `plugins\SDRadio.log`; a folder with no
playable track at all gives no station.

A common case is Dolby audio (Dolby Digital / Dolby Digital Plus, also called AC-3 / E-AC-3), e.g. Apple Music's
Dolby Atmos downloads, which are `.m4a` files too. Fresh Windows 11 installs no longer include that decoder (Apple
Music plays them with its own). Dolby's official "Dolby Digital Plus decoder for PC OEMs" is free in the Microsoft
Store (its page says it's meant for PC makers to preinstall, but anyone can install it), or run
`winget install --id 9NVJQJBDKN97 --source msstore`; restart the game afterwards. Dolby Atmos mixes are also
usually much quieter than the regular versions (the one we measured was about 12 dB quieter): that's the track
itself, not the mod.

**Changing the station name or the music folder**

A subfolder station is named after its folder: rename the folder. For the station of the files right in
`SDRadio`, open `plugins\SDRadio.ini` in Notepad and change `Name` under `[Music]`, save and restart the game. Every
setting is explained in the file. An ini from an older version is moved to the new layout when the game starts,
with your settings kept and the old file left as `SDRadio.ini.bak`. A name can be up to 63 bytes.

**Which station plays when you get into a car**

By default (`Station = last` under `[Car]`), getting into another car keeps the station you last listened to,
the game's own included, so you don't have to switch back each time; the first car of a session plays SDRadio.
`sdradio` plays SDRadio's first music station in every car, `live` the live station, and `game` the car's own
station as in the original game. A police or emergency car's HKPD doesn't count as your last station.

**Using your own logo**

1. Draw a 2:1 picture (512×256 recommended) with a transparent background and save it as PNG;
2. name it `logo.png` and put it into the station's folder: right in `plugins\SDRadio` for SDRADIO, or into a
   subfolder for that station;
3. restart the game.

The game shows every station logo in white, so what you see is your picture's shape, not its colors. Delete
`logo.png` to get the original logo back.

**Listening to internet radio in the car (experimental)**

Open `plugins\SDRadio.ini` in Notepad; set `Source` to `radio` under `[Live]` and `Url` under `[Radio]` to the
station's stream address (e.g. `https://stream.radioparadise.com/mp3-128`), save and restart the game. A station "SDRADIO LIVE" joins the cycle and starts a few seconds after you tune in. Only MP3 and
Ogg Vorbis stations work so far (search [radio-browser.info](https://www.radio-browser.info) by codec). The HUD
shows the song the station is playing (its address until the station names one).

**Listening to Apple Music, Spotify, NetEase Cloud Music or another program in the car (experimental, Windows 11)**

Open `plugins\SDRadio.ini` in Notepad; set `Source` to `app` under `[Live]`, leave `Program` under `[App]` at
`auto` (or empty), save and restart the game. `auto` finds the program playing music: the one Windows' media
pop-up shows as playing, else the only program making sound; start music in another player and it follows. To stick
to one program, set `Program` to its process name instead, e.g. `AppleMusic.exe` (Apple Music from the Microsoft Store),
`Spotify.exe` or `cloudmusic.exe` (NetEase Cloud Music) (Task Manager's Details tab lists them). Tune to "SDRADIO
LIVE" and the program plays (even if it was paused, as long as it's the only one in Windows' media pop-up); it
pauses when you switch away, turn the radio off or open the pause menu. Nothing to set up: you hear the program's
own sound and the station itself stays silent (`Sound = auto` under `[App]`). Its volume follows the game's radio: it
fades out as you get out of the car and in as you start it again, fades out and pauses in the pause menu and fades
back in after it, like the game's stations, and the game's radio volume setting applies to it. The mod does this with the program's volume in the volume mixer and puts your volume back when you leave.
For everything the game's radio mix does (its slow-motion effect, muffling at low health...): in Windows
Settings > System > Sound > Volume mixer, set the program's output device to one you don't listen to (a monitor's
speakers, Steam Streaming Speakers...), or mute that device; seeing the program off the default device, the mod
plays it through the station instead. **NetEase Cloud Music ignores that Windows setting**: choose the device in
its own settings instead (e.g. "WASAPI: Steam Streaming Speakers"). **Don't mute the program itself in the mixer**: the game would hear silence too. Once its output device is
changed, the program sounding silent on its own is expected; you hear it in the game. If the program is muted,
`plugins\SDRadio.log` has a `WARNING` line saying so;
while it's muted the HUD's song line says "AppleMusic.exe is muted in the volume mixer" too. The HUD shows the song
the program plays (from Windows' media info, what the volume keys' pop-up shows); Apple Music and Spotify always
provide it, NetEase Cloud Music only with "SMTC" ticked in its settings. Through SMTC too, the program pauses when you
switch to another station, turn the radio off, leave the car or open the pause menu, and resumes when you're
back (only a pause the mod made; set `Pause = 0` under `[App]` to turn this off).

**Listening to Spotify in the car (experimental, Spotify Premium)**

The mod can run [librespot](https://github.com/librespot-org/librespot) (an open-source Spotify Connect client),
which makes the game a Spotify playback device. librespot isn't in the zip: put a `librespot.exe` into the
`plugins` folder (with Rust installed, `cargo install librespot` builds one). Then open `plugins\SDRadio.ini` in
Notepad, set `Source` to `spotify` in the `[Live]` section, save and restart the game. Tune
to "SDRADIO LIVE", open Spotify on a phone or computer on the same network and pick "SDRadio" in its device
list: the music plays through the game's radio, with the song on the HUD. On the first run Windows Firewall may
ask whether librespot may use the network: allow it, or Spotify won't find it. Leaving the station holds the
music where it is; it goes on when you come back. Note that librespot is an unofficial client: using it is
against Spotify's terms of service; your call.

**Updating**

Download the new `SDRadio.zip` and drag only its `plugins` folder into the game folder; when Windows asks,
choose "Replace the files in the destination". Your music and `SDRadio.ini` are left alone.

**Uninstalling**

Delete every file in `plugins` whose name starts with `SDRadio`, and the `SDRadio` folder (that's your own
music, so move it out first if you want to keep it). If no other `.asi` files are left in `plugins`, you can
delete `dinput8.dll` too.

**Linux / Steam Deck**

Not tested yet. After installing as above, right-click the game in Steam → Properties → Launch Options and
enter `WINEDLLOVERRIDES="dinput8=n,b" %command%`, or Proton won't load `dinput8.dll`. M4A/AAC and WMA may not
play under Proton; use MP3, FLAC or OGG.

**Reporting a problem**

Describe it in [GitHub Issues](https://github.com/aUsernameWoW/sleeping-dogs-custom-radio/issues) or on the Bugs
tab of the Nexus Mods page, and attach `plugins\SDRadio.log`.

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
