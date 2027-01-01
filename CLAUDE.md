# SDRadio

Goal: a new car-radio station in Sleeping Dogs DE that plays the user's own music from a folder, and that
behaves like the game's stations in every way the player can notice: appears in the station cycle with a
HUD logo and name, shows "artist - title", advances to the next track by itself, goes through the car radio's
bus/effect/volume RTPCs, pauses/ducks with the game. Started 2026-09-24 ("route B": inside Wwise, not a
separate audio output). Long-form reverse-engineering notes are in `docs/radio-internals.md`.

**Must also run under Wine/Proton/CrossOver** (Linux, macOS; the user tests on both): no Windows-only
service on the main path. Decoding is bundled (dr_libs, stb_vorbis), tags are parsed by hand; Media
Foundation and the shell property store are only a fallback for formats nothing bundled handles, and the
log names the backend of each track.

Status (2026-09-24): **works in game on Windows** (user: "works as expected"). First test log (two FLACs,
48 and 44.1 kHz): all hooks found in the installed build, bank loads with result 1 (default pool -1) on every
switch to the station, events play, a whole 3.5-min FLAC decodes in ~110 ms, longest read wait 47 ms (only
at stream start), tracks alternate on end-of-track, and resuming the station starts mid-track (the game's
`SeekMS(m_currentTrackTimer)`: the station "kept playing" meanwhile) without trouble. Not yet tried: MP3/OGG/
M4A in game, Linux (Proton) and macOS (CrossOver/Wine). Chinese titles show on the HUD (2026-10-23, live
station, "G.E.M.邓紫棋 - 自由的你") with the Chinese translation pack's SDCNLoc.asi installed; without it,
unknown (the glyphs may come from the pack's font).

Since 2026-10-23 also a **live station** (`[Live]`, off by default) that plays a real-time source: a test
signal or **internet radio** (MP3 / Ogg Vorbis over WinHTTP). Both play in game on Windows, with the
current song title on the HUD. Two bugs found in game on 2026-10-23 are fixed and confirmed there: game hitches
(reads that waited for the source) and the radio sticking after a switch between our two stations (a game HUD
bug our shared logo triggers). See "Live station" and "Internet radio" below. Since 2026-10-23 the live station can also play
**another app's sound** (`Source = app`, own code on `main`, Windows 11; works in game): see "App audio".
`main` is 0BSD (`LICENSE`, since 2026-11-15). The older GPL experiment is parked on branch `gpl/external-audio` (GPL,
not to be merged without the user's licensing decision; its CLAUDE.md has the details).

## Branch `gpl/external-audio` (2026-10-22)

Experimental external audio: another app's sound (Spotify, a browser...) and its media session, meant to become a
station later (PCM into the same virtual-file streams). Its code is adapted from
[FH6 Universal Radio](https://github.com/g0ldyy/fh6-universal-radio) (GPL-3.0), so this branch carries the GPL
(`LICENSE`, THIRD-PARTY-NOTICES, credits) and **must not be merged into `main`** until the user decides on the
licensing (merging makes `main`'s builds GPL; the alternative is rewriting the adapted files). `main` has no license.

- Keep it current: after pushing `main`, rebase this branch onto it **locally** (`git rebase main`, then
  `git push --force-with-lease`), so the commits stay signed. Not in CI: GitHub's rebase drops signatures, and
  `GITHUB_TOKEN` can't push the workflow changes Dependabot brings to `main`. A draft PR into `main` runs CI on
  every push and shows when the branch falls behind (pushes to other branches don't trigger `build.yml`; PRs
  build and package but never publish).
- So far diagnostics only (`core/external.*`, `[External] Enabled = 1`): logs the SMTC sessions and the current
  track, captures `CaptureProcess` (process loopback, Windows 10 20348+) or a playback device (endpoint
  loopback), and every 5 s logs the captured level next to that app's volume-mixer volume/mute. Question it
  answers: can an app muted in the mixer still be captured (then no virtual cable is needed)?
- `core/media_session.*` (C++/WinRT, `runtimeobject.lib`; the two WinRT API sets are delay-loaded and checked
  by `media::Open`, Wine has no Windows.Media.Control), `core/pcm.*` (pure: formats, resampler to 48 kHz
  stereo, level meter; `pcm_test`), `core/capture.*` (`ActivateAudioInterfaceAsync` looked up at run time).
- The session manager is leaked on purpose: released as a static in `DLL_PROCESS_DETACH` (a COM call after the
  other threads are gone) it left `external_test` unable to exit for minutes, its last thread waiting for an LPC
  reply, and the system's media sessions unresponsive meanwhile (`RequestAsync` didn't complete in 10 s).
- `external_test` captures a child `ping.exe`, deletes the old log first (a stuck earlier run holding it would
  let a stale log pass).
- **Answered 2026-10-22 (Windows 11, no game): muting the app's session kills its process loopback capture.** A
  test player (`-40 dBFS` sine, its own session muted with `ISimpleAudioVolume::SetMute`, which is what the volume
  mixer does) captured at -96.7 dBFS while muted, -40 dBFS peak once unmuted. Process loopback taps the stream
  after the session volume, so "capture the app, mute it in the mixer" doesn't avoid hearing it twice. Untested
  way out without a virtual cable: send the app to a spare output device (per-app output in Windows settings)
  and mute that device; process loopback isn't tied to an endpoint, so it might survive the endpoint's mute.
- CI (first run): Windows Server runner: process loopback activates, SMTC opens (0 sessions). Wine 9 and 11:
  SMTC `0x80040154` (class not registered), process loopback `0x80070002`; both just logged.

## How it works

The game's radio is data-driven end to end, so the mod adds data and serves files; no game logic is patched.

1. **Station list** — `UFG::Radio::LoadRadioStationData` parses `Data\Audio\Radios.xml`, which lives
   LZ-compressed in `Global.big` → `data\global\xmlcache\XML_CacheList.bin` and is handed out by
   `SimpleXML::XMLCache::ExtractFromCache` (hooked). The hook appends a `<Station>` (id = max + 1 = 12,
   chanceTrack 100, no ads/DJs, our logo pack, see 5) with one `<Track>` per music file and returns a buffer from
   the game's own `qMalloc` (pugixml frees it). The HUD widget and station cycling follow automatically.
2. **Bank** — `RadioStation` loads `mus_radio_station_<id>` (FNV-1 ID) and `Radio::Update` waits for
   `SoundBankManager::BankLoaded` before playing. The bank is generated at runtime (`core/bank.cc`) and
   served by the I/O hooks: per track a streamed PCM Sound + Play action + event
   `play_station_<id>_track_<k>` (what `TrackAsset` posts), under an actor-mixer that repeats the radio's
   shared top node (music switch 992991330 in every station bank) field for field: effect 287224143 (copied
   verbatim), bus `radio_car` 3551958221, priority, 2D, advanced settings, three RTPCs.
3. **Streams** — `UFG::LowLevelIODispatcher::Open` (by file ID), `WwiseDefaultIOHookDeferred::Read` and
   `WwiseFilePackageLowLevelIO::Close` are hooked; our IDs get a virtual file (`core/stream_io.cc`): the
   bank bytes, or a RIFF/WAVE_FORMAT_EXTENSIBLE 16-bit stereo image of the track at its own rate, decoded on
   a thread per open file. Reads are queued and completed from a completion thread once the decoder has the
   bytes (the transfer callback must not run inside Read: `CAkLowLevelTransferDeferred::Execute` sets a
   flag on the transfer after Read returns).
4. `TrackFinishCallback` (end of event) starts the next track; `GetNextTrack` picks randomly, avoiding
   recently played ones. Nothing mod-side.
5. **Logo** (`CustomLogo = 1`, default; 2026-09-26) — a UI texture pack of our own. At startup a thread
   (`logo.cc`) takes `logo.png` from the music folder, else the built-in `art/logo_512.png` (resource
   `LOGO`, `SDRadio.rc`), makes the silhouette the HUD shows (`logo_image.cc`: alpha, or luminance against
   the border for opaque pictures; 512×256 BC3, 7 mips) and writes it as `SDRadio-logo.perm.bin` /
   `.temp.bin` next to the .asi (`logo_pack.cc`, only if changed). Radios.xml names texture `Logo_SDRadio`
   in pack `..\..\plugins\SDRadio-logo` (the .asi folder relative to the game folder), so the widget loads
   `Data\UI\..\..\plugins\SDRadio-logo.perm.bin`: no archive has that path, so the game reads the loose
   files (see Facts). No hooks at all. With `CustomLogo = 0`, or if the pack can't be written (the .asi
   outside the game folder or in a non-ASCII path, a write error), the station borrows `TextureName` /
   `TexturePack` (a game station's logo).

## Files

- `dllmain.cc` — config, log, starts the library scan (thread), `hooks::Install()`.
- `core/hooks.*` — signatures + hooks (ExtractFromCache, qMalloc via its call site, dispatcher Open,
  deferred Read, package Close) and diagnostic hooks (BankLoadCallback, CreateAndPlayEvent: log only for
  our bank/events). Learns the streaming device ID from the first successful open.
- `core/radios.*` — Radios.xml: next station ID, append the station (escaping, name ≤ 63 bytes).
- `core/bank.*` — the generated bank (IDs, object layouts, top-node parameters). Pure.
- `core/library.*` — scan the music folder into stations (its own files, each subfolder; sorted, ≤ 255 tracks
  each: `TrackAsset` index is a byte), probe
  each file (format, exact length, tags).
- `core/decoder.*` — bundled backends (dr_mp3/dr_flac/dr_wav/stb_vorbis, Vorbis reordered to WAVE order);
  `core/decoder_mf.cc` — Media Foundation fallback (delay-loaded) with shell-property tags; logs once
  whether it started (under Wine it may be missing, or start but open nothing without GStreamer plugins).
  Fresh Windows 11 installs lack the Dolby (AC-3 / E-AC-3) decoder MFT, so Apple Music's Dolby Atmos `.m4a`
  downloads fail with `0xC00D36B4` (2026-11-04, user's machine; only the IEC-61937 passthrough converter is
  registered). Dolby's free Store package "Dolby Digital Plus decoder for PC OEMs" (`9NVJQJBDKN97`) adds it:
  then 5.1 48 kHz comes out (mask 0x3F; asked for 7.1 it pads two silent channels: the Atmos objects aren't
  rendered, only the 5.1 core). That track's surrounds are silent in the verses and carry elements of their
  own in the choruses (~-11..-15 dB under the fronts, uncorrelated with them): the old fold to stereo, which
  dropped them, lost real content. Such Atmos mixes measure ~-19 LUFS vs ~-7.5 for the FLACs beside them:
  quieter on the station. README's FAQ tells players.
- `core/layout.*` — channel layouts (2026-11-04, see "Multichannel tracks"): which go to Wwise as they are
  (`ForWwise`), conversion to the stream's layout (`Convert`), Vorbis order. Pure.
- `core/tags.*` — ID3v2.2-2.4/ID3v1, Vorbis comments, RIFF INFO; legacy text: UTF-8, else GBK, else Latin-1.
- `core/stream_io.*` — virtual files, decoder threads, completion thread. `core/live.*` — the live station's
  ring, reader and sources (see "Live station"). `core/app_audio.*`, `core/now_playing.*` — another app's sound and its song title (see "App audio").
  `core/spotify.*` — Spotify through librespot (see "Spotify").
  `core/netradio.*`, `core/icy.*`, `core/stream_decoder.*`,
  `core/pacer.*` — internet radio (see "Internet radio").
- `core/crash.*` — vectored exception handler (installed with logging on): logs the first 4 access
  violations as `crash: access violation (read/write/execute 0x…) at <module>+0x…` plus the stack as
  module+offset frames, and writes the first 2 as `SDRadio-crash-<n>.dmp` next to the .asi (open with
  `tools\dump.ps1`, needs the .pdb of that exact build). Observes only; handlers after it still run. It also
  catches the game's pre-existing exit crash (see the workspace CLAUDE.md), so one `crash:` block at exit is
  expected. Came from the shelved `abandoned/cover-art` branch, where it pinned a fault in one round.
- `core/logo.*` — which picture (music folder's `logo.png`, else the `LOGO` resource), the pack's path
  relative to the game folder, writing the pack; a thread from DllMain, which the Radios.xml hook waits for
  (≤ 10 s). `core/logo_image.*` — PNG → silhouette → 512×256 BC3 mip chain. `core/logo_pack.*` — the
  perm.bin/temp.bin bytes, the game's name hash and resource-file UID. Both pure. `SDRadio.rc` embeds
  `art/logo_512.png`.
- `core/third_party.c` — dr_libs and stb_image (PNG only) / stb_image_resize2 / stb_dxt implementations
  (C, warnings off); `stb_vorbis.c` is compiled directly.
- `core/ak.hh` — Wwise low-level I/O structs (legacy PDB layouts). `core/scan.*`, `core/log.*` from SDAtmos.
- `core/config.*` — `SDRadio.ini`, parsed as UTF-8 by hand (GetPrivateProfileString would read a BOM-less
  file as ANSI and mangle a Chinese station name or path). Layout since 2026-11-24 (the user found the old one
  too complex): `[Music] Folder, Name`, `[Car] Station = last | sdradio | live | game` (was `[Station] Default` +
  `KeepLast`), `[Live] Source = off | radio | app | spotify | test, Name` (`off` was `Enabled = 0`), `[Radio] Url`,
  `[App] Program, Sound, Pause`, `[Spotify] Device, Librespot`, `[Debug] Logging`; the borrowed logo
  (`[Music] CustomLogo, TextureName, TexturePack`) is read but left out of the default file. The default file is a
  template: `Render` writes the player's values into it, keys it lacks go to the end of their section.
  `Load` migrates an old file itself (`Migrate`: old keys moved, the borrowed logo only when not its default), and
  rewrites it in the current layout when it had old keys or lacks a current one, after copying it to
  `SDRadio.ini.bak` (through a `.tmp` + MoveFileEx); the player's own comments go (the user: no consequence worth
  keeping the old layout for). Logged as `config: ...` (the ini is read before the log opens). Every old key in
  the history sections below means its new one. `config_test` covers the migration, rendering and Load.
- Tests: `bank_test` (reads the bank back with ported Wwise readers; mixer params byte-identical to the
  game's top node; writes `station12.bnk`), `radios_test`, `tags_test`, `load_test` (also: the pack is
  written, one folder down from the test's "game folder"), `logo_test` (the `LOGO` resource of the built
  .asi decodes to 7 BC3 levels whose alpha matches the PNG; the pack's fields; the UID functions against
  5 game packs; opaque pictures, fitting; includes stb by relative path since tests get no include paths),
  `library_test` (the .asi with music already in its folder: a Chinese subfolder and file name, WAV INFO tags
  in GBK and UTF-8, mono, 5.1 with side surrounds and 6.1 (logged as passed on as 5.1 and folded to stereo), a
  broken `.m4a` that the Media Foundation fallback must reject, a `.txt` to ignore; written for the Wine run
  below), `layout_test` (layouts, the side/back relabel, fold coefficients, mono, Vorbis order), `live_test` (the live ring and reader: preroll start, padding, rebuffering,
  jumps, frame phase), `icy_test` and `pacer_test` (internet radio's pure parts, see there), and
  `netradio_manual` (compiled only: a real station with Wwise's reads emulated; needs the network).
- `.github/workflows/build.yml` — CI like SDIMEFix's (documented in `mods\SDIMEFix\CLAUDE.md`), including
  its last job, `nexus` (each prerelease → the "SDRadio Beta Build" file on Nexus). The
  `package` job builds `SDRadio.zip` for players: Ultimate ASI Loader as `dinput8.dll` (pinned in
  `.github/asi-loader.env`, `asi-loader.yml` opens a PR for a new release), `plugins\SDRadio.asi`, notices,
  and the music folder `plugins\SDRadio\` with `.github/PUT-YOUR-MUSIC-HERE.txt` (ignored by the scan: not
  an audio extension). Prereleases attach it under its plain name for README.md's
  `releases/latest/download/SDRadio.zip` link. `reference.yml` (also SDIMEFix's) proposes newer pins in
  `.github/reference.env`: MinHook by release tag, dr_libs, stb and stb_image_resize (its own repository since
  November 2026) by commits that change the files we compile
  (the decoders read player-supplied files, so their fixes matter). The `reference\` cache key includes the
  hash of `reference.env`, so adding a file to a `_FILES` list (and to the sparse checkout) refetches.
  The `wine` job (2026-09-27) reruns the built `*_test.exe` on `ubuntu-24.04` under WineHQ's stable Wine
  (11.0) and Ubuntu's Wine 9, each test next to its own `.asi` copy as on Windows; the prerelease waits for
  it. Wine's `fixme:`/`err:` lines go to the job summary per test (the CRT's `AppPolicyGet*` fixmes are
  dropped). Its Wine has no GStreamer plugins, so Media Foundation starts but opens nothing
  (`0xC00D36BB`): a real M4A test would need `gstreamer1.0-plugins-base/good` + `gstreamer1.0-libav` and a
  fixture. No X server: fine while no test creates a window (bank_test's first start logs explorer's
  `nodrv_CreateWindow` errors, harmless); a window-creating test needs `xvfb-run`.
  First run: all 6 tests pass on both; the scan, GBK (code page 936), Chinese paths and the logo pack behave
  as on Windows.
- `.github/workflows/nexus-release.yml` — a GitHub **release** (a `build-<N>` prerelease un-ticked as
  prerelease) goes to the main file on [Nexus Mods](https://www.nexusmods.com/sleepingdogsdefinitiveedition/mods/175)
  (page published 2026-09-27). Both Nexus jobs are copies of SDIMEFix's, which documents how they work; keep
  them in step with SDIMEFix's and SDAtmos's (only the names differ). File descriptions write paths with `/`
  (the Files tab drops backslashes) and stay at most 255 characters like the other mods' (Nexus' limit is
  unverified; naming the music folder too would make the CI one 274). Settings: repo
  variables `NEXUS_MOD_ID`, `NEXUS_CI_FILE_ID`, `NEXUS_RELEASE_FILE_ID` (v3 IDs from a file's "Advanced"
  dialog, not the `175` in the URL) and secret `NEXUSMODS_API_KEY`. Current values: mod `14933601288367`,
  release file `8038689` (uploaded by hand with build-12 as "SDRadio build 12 (1414af9)"; the first release
  through the workflow renames it "SDRadio"), CI file `8298555` (created 2026-11-02 by hand with build-75
  as version "75"; the job then uploaded "build-75" over it, so later builds dedupe normally). The public GraphQL API (`api.nexusmods.com/v2/graphql`, no key) lists a mod's
  files (`modFiles(modId: 175, gameId: 3477)`) when the site sits behind a bot check.
- `art/` — the station logo **私家台** (neon tubes; 私家 as in 私家車, the player's own car and music), final
  2026-09-26; `logo_512.png` is embedded as the default logo, so rerun `neon.py` before building after a
  change to it. `neon.py` generates `logo.svg` from tube skeletons (traced over Noto Sans SC
  Bold; straight glass with fixed-radius bends; ends marked 'S'/'E' stop a GAP short of the tube in front,
  branches and crossings join; equal letter gaps; reports hairline slits, keep that empty) and renders it
  through `render.py`: `logo_512.png`, `logo_128.png` (black RGB, alpha = coverage, the game's logo
  convention: the HUD tints logos white, so only alpha shows; the glow is a soft alpha fringe) and
  `build\logo_preview.png` (the logo at 3x plus a mock of the RadioStations widget, with the metal backing
  from the workspace's `extracted\` if present). `neon.py debug` overlays each character on the Noto glyph.
  Needs Pillow and Edge/Chrome (headless screenshots): `..\..\tools\extract\build\venv\Scripts\python.exe
  art\neon.py` from the mod folder.
- `assets/` — `banner.png` (README header and the GitHub social preview, 1280×640, keep under 1 MB) and
  `icon.png` (512×512, transparent corners), both rendered from `assets/branding/logo.html` like SDIMEFix's
  and SDAtmos's (`?export=banner` / `?export=icon` in headless Edge with an absolute `--screenshot` path,
  `--window-size=W,H --default-background-color=00000000 --virtual-time-budget=10000`; the output is
  byte-identical run to run). Same family look with neon magenta. The title is `art/logo.svg` itself, an
  `<img>` lit by an SVG filter (thresholds away the logo's alpha halo, then glass, eroded core, glows);
  the icon is its 台 alone, cropped by a window computed from `neon.py`'s layout (the numbers are in the
  page: redo them if the lettering or letter gaps change). Re-render both after any logo change. The right
  side is the music folder feeding the RadioStations widget (backing redrawn in CSS, logo tinted white);
  its song title stays Latin until Chinese titles are verified on the HUD. Chosen 2026-09-27 over a
  spectrum, a font title and green neon.
- `README.md` — for players with no modding experience (step-by-step install, where the music goes, FAQ incl.
  the Proton launch option); keep build/internals out of it. `ADVANCED.md` — everything else (how it works,
  formats/backends, downloads, settings table, building, CI). Both bilingual (Chinese first).

## Live station (2026-10-22, `[Live] Enabled = 1`; works in game since 2026-10-23)

The path every real-time source (internet radio next, then Jellyfin, another app's audio) will share, so far
fed by a test signal (`Source = test`: a 0.15 s beep each second, 880 Hz on every fourth, -12 dBFS).

- A second station appended after the music one (id max + 1 if there's no music), same logo, **two tracks** on
  the same stream: `GetNextTrack` avoids recently played tracks and might find none with one. `BuildStations`
  /`AddStation` in hooks.cc; `streamio::Register` now takes one call per station (banks by ID).
- `core/live.*`: the source pushes 48 kHz 16-bit stereo into a 10 s `Ring` (absolute byte positions). A live
  track's WAV header declares an hour of data (`live::kFrames`, see why there). Wwise's reads
  ignore the file position and take the next ring bytes (`Reader`), starting 5 s behind the newest audio
  (`kPrerollMs`: Wwise's opening burst takes ~3.4 s, leaving ~1.6 s for the steady reads). **Reads never wait**
  (see "Hitches and a stuck station" below): one the ring can't fill gets what there is plus silence, and the
  reader rebuffers (silence) until 2 s (`kResumeMs`) are there, then goes on where it stopped (the cursor
  moves only over real audio); a fresh source reads as silence until 2 s have arrived, then starts at its
  oldest audio; a reader more than 8 s behind jumps back to the preroll distance; after a seek (the game's
  resume `SeekMS`) the cursor takes the position's frame phase. Live reads complete in issue order per file
  (the completer fills them under its lock, logs after unlocking). Each open logs its first 20
  requests/reads, every 100th, and every underrun or jump; close logs reads, padded silence, underruns,
  jumps and seeks.
- The source runs while a live file is open and stops 10 s after the last close (station switches and track
  starts reopen it); `Ring::Reset` on start. `live_test` covers ring and reader.
- **In game (2026-10-23, Windows)**: the first build declared ~4 GB (~6.2 h) of data and played a looping,
  dial-up-like noise; Wwise read only 9 times in 87 s. With one hour it plays clean beeps through the radio
  effect, switching away and back works. How Wwise reads: 128 KB (682 ms) per read; the header (position 0),
  then a seek to the game's track timer, a burst of 4 reads (~2.7 s), then one every ~0.69 s, each issued
  while ~2 s are still buffered; 0 ms padded in steady state, ~2.7 s at each start (the source starts with
  the open, so the burst finds an empty ring). With the old 250 ms wait every steady-state read waited it out
  and just made it, hence 1.5 s now. Station 13's file IDs weren't checked against SFX.pck (12's were).
- **Stutter with internet radio (2026-10-23)**: the preroll was 1 s, and a source that starts with the open
  had nothing for Wwise's burst anyway, so the stream ran at the live edge: every steady-state read waited a
  whole chunk (671-704 ms), Wwise had ~no cushion, and playback stuttered (no pacer underruns: the network was
  fine). The test signal had hidden it: its first reads padded ~2.7 s of silence, which became the cushion.
  First fixed by a 3 s preroll the first read waited for, plus the pacer handing its first 3 s over at once;
  that didn't hold (next item).
- **Hitches (2026-10-23)**: the user reported the game hitching now and then and, after listening a while, the
  station not switching (that turned out to be something else: next item). The log showed the 3 s preroll
  eaten by the burst (reads 2-4 at once), then every steady read waiting ~0.4 s at the live edge again. Waiting itself was the bug: the game's
  streaming device is a `CAkDeviceDeferredLinedUp` shared by every game stream and bank load (ours included),
  and each pending transfer holds one of its `uMaxConcurrentIO` slots (`CAkIOThread::IncrementIOCount` resets
  the max-IO gate event, which `IOSchedThread` waits on before scheduling anything). So a read waiting 0.4 s
  (10 s at a start, 1.5 s each while the network is down, with Wwise queueing more) delays the game's own
  streams; enough of them could even keep the next station's bank from loading (`Radio::Update` waits for
  it), which was first taken for the stuck switch, wrongly. Now reads complete
  at once and the cushion lives in the ring. The pacer keeps 1 s (`kRebufferMs`) of its own when it starts, so
  the first late packet isn't an underrun. A stopped source's feeder no longer pushes while it winds down
  (it could mix into the next source's ring after a quick switch back). `netradio_manual` with Radio
  Paradise, 40 s: no wait, no underrun, no jump, lowest Wwise buffer 2.7 s; ~4 s of silence at a cold start
  (connecting + 2 s), none when the source is already running. In game afterwards: 0 ms waits, ~2.2 s behind
  live, no underruns, no hitches (user). One expected edge: back on the station within a second or two of its
  source starting (12 -> 13 -> 1 -> 13 quickly), the ring holds less than the preroll, Wwise's burst takes all
  of it and the next read rebuffers once (~0.4 s of silence, logged as "source late: rebuffering").
- **Stuck after switching between our stations (2026-10-23, fix confirmed in game)**: the radio sometimes
  wouldn't leave the live station; the user heard the click on every press, and re-entering the car fixed it. Station-switch logging
  (hooks on `Radio::NextStation` / `PrevStation` / `SetStation`, every station's bank callback) showed only a few
  presses reaching NextStation/PrevStation. `Radio::HandleInputs` switches only while the HUD widget is active
  (`IsActive`: state not 0 or fading out); on a hidden widget a press plays the click and calls
  `UIHKRadioStationWidget::ChangeStation(id)` to show it, which calls `LoadTextures(mCurrentStation, id - 1)`.
  When the new station's texture pack equals the loaded one, LoadTextures activates the widget only if the new
  index already is `mCurrentStation`, else does nothing and leaves `mCurrentStation` behind. Every game station
  has its own pack; ours share one (our logo pack, or the borrowed `TexturePack`), so after a switch between
  them (12 <-> 13) the widget never activated again until the car was re-entered. hooks.cc hooks LoadTextures:
  unless a pack load is in flight (`mWaitingForTexture`, whose callback matches its index against
  `mCurrentStation`) it sets `mCurrentStation` to the new index first; with a different pack the game sets it
  anyway, so game stations are unaffected. The switch logging stays (diagnostics). Lesson: the first
  explanation (waiting reads) was inferred without the log and sounded right; the switch log disproved it in one
  round. Log first, then conclude. Details of switching and the widget: docs/radio-internals.md.

## Internet radio (2026-10-23, `[Live] Source = radio`, `Url = ...`; plays in game on Windows)

In game (2026-10-23, Radio Paradise MP3): plays and switches fine, but stuttered now and then, then made the
game hitch and the station stick; the causes and the fix (not yet confirmed in game) are under "Live station". README's FAQ explains the ini for players.

The live station's first real source. All own code (no GPL), works under Wine as far as WinHTTP does.

- `core/netradio.*`: WinHTTP GET with `Icy-MetaData: 1` (system proxy via `WINHTTP_ACCESS_TYPE_AUTOMATIC_PROXY`,
  falling back to the default; 10 s timeouts bound every blocking call), playlists followed (≤ 3 hops), then
  ICY demux → decoder → resampler → `Pacer`. A feeder thread empties the pacer into the live ring every 10 ms by
  the clock. The network side stops reading while 15 s are queued. Reconnects with backoff (2 s doubling to
  30 s, reset after a connection that decoded); an unsupported format gives up for good.
- `core/icy.*` (pure, `icy_test`): ICY metadata demux, `StreamTitle` (to UTF-8 via `tags::LegacyToUtf8`: Latin-1
  and GBK titles exist), M3U/PLS, format detection (Ogg's first page tells Vorbis from Opus / FLAC).
- `core/stream_decoder.*`: MP3 through dr_mp3's low-level push API (`drmp3dec_decode_frame`, 16 KB before the
  first sync), Ogg Vorbis through stb_vorbis pushdata (reopened at each new logical stream's BOS page, where
  Icecast puts the next song's comments: the title for Ogg). A decoder that hasn't produced a sample after
  256 KB refuses the stream. `Resampler`: linear, to 48 kHz. Its own `ToStereo` (no decoder.cc in tests).
- `core/pacer.*` (pure, `pacer_test`, also the resampler and junk refusal): starts after 3 s buffered (1 s
  after an underrun) and hands over all but 1 s, up to the live preroll, at once (servers burst on connect, so
  a fresh reader's 2 s are there ~1 s after connecting), then by the clock; titles are marked at the audio
  position where they arrived and released when that audio goes out (up to 15 s queued, so ICY titles would
  otherwise be early).
- **HUD song title** (2026-10-23, works in game): Radios.xml fixes each track's title at startup (the live
  tracks': the URL's host). `UIHKRadioStationWidget::Flash_SetSongTitle` shows
  `LocalizeText(RadioFullyControlled::GetCurrentlyPlayingSong(sm_playerRadio))` (the current asset's name,
  `RadioStation::m_currentlyPlayingAssetName`) and invokes `mc_RadioStations.SetSongTitle`; hooks.cc hooks the
  getter (reached through Flash_SetSongTitle's first call; `m_curStation` +0x148 read from its first
  instruction, which is checked) and returns `live::NowPlaying()` on the live station (`RadioStation::m_id`
  +0x24), else the original. The widget refreshes its texts in `Update` only while `mChanged` (+4) is set and
  `mVisible` (+5); the game sets it from `Radio::DoStartTrack` via `HandleNewSong`. A hook on `Update` sets it
  when the title's generation changed while visible. So, as for game stations, a new song shows if the widget is
  up (it fades 4 s after the last input) or the next time it opens; it doesn't pop up by itself. The title is
  UTF-8 from ICY/Vorbis or the media session; Chinese shows (with SDCNLoc installed, see the top). Log:
  `hud: song title`.
- `tests/netradio_manual.cc <url> [s]` (compiled, not run; needs the network): plays a station into the ring and
  prints the log and the fill rate, with Wwise emulated as the game reads (128 KB, one at a time, ~2.7 s kept):
  reads, waits, padded silence, starvation, the lowest buffer. After the stutter fix, Radio Paradise for 40 s:
  first audio after 1.3 s, no silence, no starvation, never under 2.3 s buffered. 2026-10-23 on Windows: Radio
  Paradise MP3 128k (44.1 kHz, ICY titles), Radio
  Paradise Ogg Vorbis 192k (title from the comments), NPO Radio 1 MP3 (HTTP/1.0, 48 kHz), Chinese Music World
  Ogg: all at rate 1.000 ± 0.004; a walmradio Opus stream says Opus isn't supported and stops. Run it outside the
  Bash tool's sandbox: inside it direct connections fail (the tool's proxy is in env vars, which WinHTTP doesn't
  read). SomaFM refused this machine (403 / redirect to an alert MP3, its exit IP behind the user's proxy).
- Not supported yet: AAC (many stations), Opus, Ogg FLAC; SHOUTcast 1's `ICY 200 OK` reply (not HTTP, WinHTTP
  rejects it; would need a raw socket).

## App audio (2026-10-23, `[Live] Source = app`, `App = <process name>`; works in game)

The sound of another program (NetEase Cloud Music, Spotify, a browser) on the live station. The user chose
(2026-10-23) to write it on `main` as own code rather than merge the GPL branch, which stays parked. Someday
probably also a Spotify Connect receiver like FH6's, through librespot (MIT; needs Spotify Premium, and is an
unofficial client, against Spotify's terms: weigh that then).

- `core/app_audio.*`, written from Microsoft's documentation of the API only (not from the GPL branch's code):
  `FindProcess` takes the root of the process tree with that exe name (a same-named process whose parent isn't
  one; Electron apps play from a child); `Capture` activates process loopback
  (`ActivateAudioInterfaceAsync(VIRTUAL_AUDIO_DEVICE_PROCESS_LOOPBACK)` with `AUDIOCLIENT_ACTIVATION_PARAMS`,
  include the target's tree; the function looked up in mmdevapi.dll at run time, the handler agile) and
  initializes it shared, loopback + event + autoconvert, asking for 48 kHz 16-bit stereo (process loopback has
  no mix format of its own), 200 ms buffer; `Run` (the live source) waits for the program (retries every 2 s,
  5 s after a failed capture), captures until it exits or the capture fails, and pads silence by the clock
  once no packet has come for 200 ms (packets only come while the app renders). Every 10 s the log has the
  captured ms, peak dBFS and padded silence.
- **HUD title** (`core/now_playing.*`, 2026-10-23): a thread started by `appaudio::Run` polls the system media
  sessions every 2 s (`GlobalSystemMediaTransportControlsSessionManager`, C++/WinRT from the Windows SDK, MIT,
  in THIRD-PARTY-NOTICES), takes the session whose `SourceAppUserModelId` contains the process name without
  `.exe` (case-insensitive; one that plays wins), and sets `live::SetNowPlaying("Artist - Title")`, which the
  HUD hooks already show; no match leaves the process name. Every async call waits at most 5 s (a broken
  media service has hung `RequestAsync`); `REGDB_E_CLASSNOTREG` (Wine, pre-1809) ends the thread after one log
  line. The sessions are logged when they change; no matching one logs a hint about NetEase's "SMTC" setting
  (off by default there; Spotify and browsers always publish). The manager is released on that thread before
  `CoUninitialize` (the GPL branch saw a hang releasing one at DLL detach). `.asi`: `runtimeobject.lib`, and
  `api-ms-win-core-winrt-l1-1-0` / `-winrt-error-l1-1-1` delay-loaded (dumpbin: the only WinRT API sets it
  imports; `now_playing` checks both load before any WinRT call). Tests link `oleaut32.lib` too (C++/WinRT's
  error info) and delay-load the same. Offline with NetEase (SMTC on): "G.E.M.邓紫棋 - 自由的你"
  (`app_audio_manual titles cloudmusic.exe`); in game the same on the HUD, Chinese included (2026-10-23).
- **NetEase Cloud Music ignores Windows' per-app output device** (2026-10-23, user): it plays to the device
  chosen in its own settings, so it had to be set there to "WASAPI: Steam Streaming Speakers"; the volume
  mixer's choice alone didn't move it. Other apps (Spotify, browsers) follow the mixer's choice as far as
  known. So setting the device from the mod (policy config, tried below) wouldn't help NetEase either.
- **Requirement: Windows 10 build 20348+** (`AUDIOCLIENT_ACTIVATION_PARAMS`), so in practice Windows 11 (or
  Server 2022+). Wine: activation fails (the GPL branch's CI saw `0x80070002`); logged, the station stays silent.
- **The mute question, answered 2026-10-23 on Windows 11 (`tests/app_audio_manual.cc`, no game)**: a child
  playing a -20 dBFS sine on a spare output device (Steam Streaming Speakers) was captured at -20.0 dBFS, and
  still at -20.0 with that **device muted** (`IAudioEndpointVolume::SetMute`, restored after). Process loopback
  taps after the app's session volume (the GPL branch found a muted session captures silence) but before the
  endpoint. So players send the app to an unused output device (Settings > System > Sound > Volume mixer, the
  app's output device), or mute that device, and hear it only through the game's radio. Don't mute the app.
  `app_audio_manual list` shows the output devices, `<index> mute` reruns the experiment.
- **In game (2026-10-23, Windows 11, NetEase Cloud Music sent to Steam Streaming Speakers)**: plays through
  the radio, 79 reads in a row without padded silence; the quick-return rebuffer edge as for internet radio.
  The first try was silent because the user, unsure which of the two outputs they heard, had muted
  cloudmusic in the volume mixer: the log then shows a capture at ~-90 dBFS (no padded silence: the app keeps
  rendering, just muted). The docs now say it louder; a log/HUD warning when the app's session is muted
  (`IAudioSessionManager2` -> the process's `ISimpleAudioVolume::GetMute`) would catch it at once.
- `tests/app_audio_test.cc`: `FindProcess` (its own exe, case-insensitive; a missing one), and a capture that
  opens and reads or fails with a reason (Wine). On Windows 11 a silent process still delivers a packet.
- **Pausing the app while the station isn't played** (`[Live] PauseApp`, default 1; 2026-10-23, not yet tried
  in game; FH6 Universal Radio's idea): `live::Listening(3 s)` (a live file open and opened or read within
  3 s; `stream_io` calls `live::NoteRead` per live read; the pause menu stops reads but keeps the file open,
  as a 55 s gap in a log showed) drives `nowplaying`'s `Control`, every 250 ms on the session kept between
  refreshes: not listening for 1.5 s while the app plays -> `TryPauseAsync`, flag `gPausedByUs` (a static:
  the source run stops 10 s after the station is left, the next run must resume); listening again with the
  flag set -> clear it, and `TryPlayAsync` if still paused. A pause the player made is never undone; an app
  the player restarted meanwhile isn't paused again until the station is left again. The session's playback
  status is logged on change (4 playing, 5 paused). `app_audio_manual control <exe>`: 5 s not listening, 5 s
  listening (offline, NetEase was paused, so nothing to do: verify with it playing).
- **Volume mixer warnings** (2026-10-27): every 5 s while capturing, `appaudio::Sessions(pid)` reads the sessions of
  the process tree on every active render device (`IAudioSessionManager2`, `IAudioSessionControl2::GetProcessId`,
  `ISimpleAudioVolume`; default device = `eConsole`) and logs them when they change; `Warnings` flags an *active*
  session that is muted or at 0 (`kWarnMuted`) or on the default device (`kWarnDefaultDevice`), logged once as
  `app: WARNING: ...` until cleared. Idle sessions are ignored (Windows keeps one per device the app ever used).
  `app_audio_manual <index> sessions` (2026-10-27, Steam Streaming Speakers): the child's session active without
  a warning and captured at -20.0 dBFS; muted through `ISimpleAudioVolume` it warns and captures -90.3 dBFS, the
  level of the in-game log of the first try. The mute warning also goes on the HUD: `live::SetWarning` replaces
  the song line (`live::HudText`, which `CurrentSongHook` shows) and bumps the title generation so the widget
  refreshes; cleared when unmuted, when the capture ends and when a source starts. The default-device warning
  stays in the log. Neither seen in game yet.
- **Apple Music for Windows** (Microsoft Store, `AppleInc.AppleMusicWin_nzyj5cx40ttqa` 1.1540; 2026-10-27, offline
  with it playing): the UI is `AppleMusic.exe`, but the sound comes from `AMPLibraryAgent.exe`, which COM
  starts outside its tree (parent: a svchost), so capturing `AppleMusic.exe` gave -90 dBFS. `AudioProcess`:
  when the named tree has no audio session and the process is packaged (`GetPackageFamilyName`), capture the
  same-family process that has one (active first); rechecked every 5 s while the tree stays sessionless.
  Restarted (2026-10-28), `AppleMusic.exe` had an idle session of its own on the default device while the agent
  played, which kept the capture on it (-90 dBFS): now only an *active* session keeps the named tree, and every
  5 s a capture whose process renders nothing moves to the package's process that does (-7.8 dBFS); only to one
  that renders: paused ~8 s, the agent's session goes idle too, and the capture fell back to the silent UI process
  (in game, 2026-10-28).
  `App = AppleMusic.exe` then captured `AMPLibraryAgent.exe` at -19.5 dBFS. Its media session
  (`AppleInc.AppleMusicWin_nzyj5cx40ttqa!App`) matches `applemusic` as before; it sends "Artist — Album" as the
  artist with an empty AlbumTitle, so for it `AppleMusicArtist` cuts at the first " — " (HUD "Olivia Rodrigo -
  the cure"). Pause/resume (`control AppleMusic.exe`) works: paused 1.8 s after the start, resumed. **Works in game**
  (2026-10-28, user: "working as expected"): the volume mixer's output device (Steam Streaming Speakers, set for
  both "Apple Music" entries, then Apple Music restarted: it only moves on a new stream, see below), capture
  -8.5..-9 dBFS without padded silence, HUD title, three pauses/resumes on leaving and returning. The user
  uses Apple Music, not NetEase (2026-10-27): the docs lead with it. `app_audio_manual probe <exe>` shows all of
  this for a program.
- **Setting the app's output device from the mod: tried, not adopted** (2026-10-28, the user asked why it has to be
  done by hand). `core/app_device.*` (not in the .asi) calls the undocumented WinRT class
  `Windows.Media.Internal.AudioPolicyConfig` (`IAudioPolicyConfigFactory`, IID `ab3d4648-...` since 21H2, else
  `2a59116d-...`; `Set/GetPersistedDefaultAudioEndpoint` with the device ID wrapped as
  `\\?\SWD#MMDEVAPI#<id>#{e6327cad-...}`, both roles), as EarTrumpet does. Get and Set work on Windows 11 and the
  setting is the volume mixer's. But it only decides where a program's *next* stream opens:
  `app_audio_manual follow` (a child on the default device via `GetDefaultAudioEndpoint`) stayed where it was;
  `move AppleMusic.exe 0 reopen|seek` (AMPLibraryAgent.exe playing): no move on the setting, on pause + resume, on
  a seek or on skipping back; one skip forward moved it (a new stream, probably a track of another format), the
  next skip didn't. Apple Music keeps its stream open (and the session active) while paused; SMTC
  `TryStopAsync` closes it, but then its media session empties and `TryPlayAsync` doesn't start it again. So the
  mod could only take effect once Apple Music restarts, and moving it back after the game the same way (a wrong
  restore leaves the player's music playing into an unheard device): not worth it. `app_audio_manual media <exe>
  play|pause|stop|next|previous` prints the sessions after each.
- **`App = auto`** (2026-11-02, the default in a new ini; an empty `App` means it too): no process name to look up.
  The user found the setup too fiddly for players ("like OBS would be nicer"); OBS's application audio capture is
  the same process loopback, so the capture was never the hard part: naming the app, and the doubled sound
  (still open: a direct mode without capture was proposed). `nowplaying::AutoChoose` picks the SMTC session: the
  followed one while it exists, unless it stopped playing, we didn't pause it and another plays; else the first
  that plays. `ChosenApp()` publishes its app ID; `appaudio::Renderers()` lists every process but the game with an
  *active* session, `MatchRenderer` finds the followed app's: package family before the `!` first (Apple Music's
  agent), then the exe's name as a **whole word** of the ID (`Spotify.exe`, `Chrome`, `VideoLAN.VLC`, `...!Spotify`;
  a substring as in the named mode let `x.exe` match inside Apple Music's ID: these names are whatever runs).
  Without a matching session (no SMTC, NetEase's default; Firefox's ID is a hash) the only renderer is taken, but
  only for the first pick: while capturing, every 5 s only the SMTC choice can move the capture to another
  process, so a notification sound can't take the station over. `app_audio_manual auto [s]` runs it (2026-11-02,
  nothing playing: waits; the sine child alone on Steam Streaming Speakers: captured it).
  In game (2026-11-02, Apple Music): followed its session, captured `AMPLibraryAgent.exe` (-10.6 dBFS, no padded
  silence), paused it on leaving; but **resumed only when back within 10 s**: the source run stops 10 s after the
  station is left, and the next run cleared the choice, found nothing playing (paused by us) and so had no session to
  resume. The choice now outlives runs like `gPausedByUs`; auto rechecks every 0.5 s while waiting so the capture
  starts soon after the resume. Apple Music was on the default device that time (the log's WARNING), and the user
  felt the station was "just a remote": the direct sound, louder and earlier, masks the radio copy. That is the
  direct mode in effect, doubled, which led to the next item.
- **`AppSound`** (2026-11-02, `auto` default): `direct` = the app's own sound, the station plays silence (the capture
  goes on for the log's levels) and `PauseApp` makes the station a remote; `radio` = through the station as before;
  `auto` (`appaudio::Direct`) = direct while a *rendering* session is on the default device (`eConsole`), radio once
  one renders elsewhere (the player set up routing), the last choice while nothing renders. Zero setup by default,
  the radio effect for those who route; the default-device warning only applies to radio.
  `app_audio_manual auto` with the sine child on Steam Streaming Speakers: radio. Not yet in game.
- **Direct mode follows the game's radio volume** (2026-11-02; the user asked for "the crossfade when getting out
  and in, like the game's stations"; the scope is the car radio, not a Walkman). What the game does is in
  docs/radio-internals.md, "The radio's volume outside the car": the engine stopping turns the radio off
  (`ms_player_radio` = `radio_off`: 1.5 s to -96 dB, plus the track's 0.5 s stop fade), starting it turns it on
  (2.5 s fade in); `distance` (0 dB up to 85 m, S-curve to ≈ -48 dB at 100 m) and the radio volume option
  (`master_radio_volume`) also apply; a `health` LPF and maybe occlusion a volume can't or doesn't follow. A first
  version followed only distance and the option, read `on_foot` (nothing on radio_car) as "no fade on getting
  out", and missed the crossfades: the user corrected it. `AK::SoundEngine::SetState` is hooked for
  `ms_player_radio` (`live::SetRadioOn`, `RadioStateGain`: in dB, from where a fade had got to); `radio: turned
  on/off` and `radio: player in a vehicle / on foot` in the log. The follower applies every 30 ms while the gain
  moves. In auto mode the capture also attaches to the followed app while it's paused (an idle session), so the
  volume is down before tuning in resumes it: getting in, it fades in with the radio instead of starting loud. hooks.cc hooks `UFG::WwiseInterface::SetWwiseRtpcValue`
  (every RTPC passes it) and keeps those two for the radio's game object (the `AudioEntity*` our events play on,
  from `CreateAndPlayEvent`; the option also comes as a global value at startup) in `live::SetRadio*`;
  `live::GameRadioGain` is the curves. `appaudio::VolumeFollower` sets the app's sessions' mixer volume to the
  player's volume × gain while direct (on a change or every 2 s), takes a slider the player moved as their new
  volume (`FollowVolume`), and restores on leaving direct, on a capture's end and at the source's stop. Windows keeps
  a program's mixer volume, so the player's value goes to `SDRadio-app-volume.txt` next to the .asi before the first
  change; a run that finds one (a crash) puts it back by session identifier first (kept for a program not running).
  `app_audio_manual gain 0` (sine child on Steam Streaming Speakers): 100% -> 50% -> file left by a "crash" -> 100%
  -> 25% -> 100%. Diagnostics: `radio: distance` in 5 m steps, `radio: radio volume option`, and
  `AK::SoundEngine::SetObjectObstructionAndOcclusion` hooked to log `radio: obstruction` for the radio (does the car
  occlude it?). Not yet in game; ducking under dialogue not covered.
- **Leaving the station pauses at once** (2026-11-02; in game the crossfades felt right, but switching stations the
  app played on for ~2 s over the next station: Control paused only after 3 s without Wwise reads plus 1.5 s grace,
  at full volume meanwhile). The station-switch hooks (`NoteTuned` after Next/Prev/SetStation) tell
  `live::SetLiveTuned` whether the radio's station is the live one; leaving it, `RadioGain` follows the game's
  `StopTrack(500)` (0.5 s linear), and `live::LeftFor(500)` (also true 0.5 s after `radio_off`) has Control pause
  right then. Listening for Control and for the tune-in edge is `Listening(3 s) && !LeftFor(0)`, or the reads of
  the last 3 s would resume the app straight after the pause. Not yet in game.
- **The pause menu** (2026-11-02; switching felt right, but Esc didn't pause the app; wanted: a crossfaded pause and
  resume like the game's stations): the game posts `pause_game` (Pause All Except a UI sound, 1 s linear fade) and
  `resume_game` / `resume_all` (docs/radio-internals.md). The `CreateAndPlayEvent` hook sees them
  (`live::SetGamePaused`, `PauseGain`: 1 s out, 1 s back in, from where a fade had got to), `LeftFor` counts the
  pause, and Control pauses on `live::FadedOut()` (each cause's own fade over: 0.5 s for another station or the
  radio off, 1 s for the pause menu) instead of a fixed 0.5 s. Resuming calls `NoteRead`, so Listening is true at
  once instead of after Wwise's next read. Not yet in game.
- **Tuning in starts the app** (2026-11-02): `nowplaying::Run` sees the not-listening -> listening edge and, at the
  next refresh (done at once), plays the followed session if it's paused and not paused by us (Control resumes
  those); in auto mode with nothing playing, the only media session there is gets chosen for it (several: logged,
  the player presses play). Every tune-in, like a radio; a pause made while on the station still stays.
- Next: maybe next/previous track from the radio (SMTC `TrySkipNextAsync`...).

## Spotify (2026-10-23, `[Live] Source = spotify`; not yet tried with an account)

librespot (MIT, https://github.com/librespot-org/librespot) as a Spotify Connect device, the way FH6 Universal
Radio does it (the idea; the code is ours). Asked for by the user on 2026-10-23 ("wire librespot in"), done
while they slept, so only tested with a stand-in.

- **Binary**: librespot publishes no binaries. Built here as FH6's CI does:
  `cargo install librespot --version 0.8.0 --no-default-features --features "rustls-tls-webpki-roots,with-libmdns"
  --locked --root build/librespot` (~3 min, 14.9 MB, the workspace's Rust 1.98) and copied to the game's
  `plugins\librespot.exe` (the default path). Not in the zip (yet): bundling would need notices for its few
  hundred Rust crates (e.g. `cargo about`) and a CI job; the user decides. Players are told to bring their own.
- `core/spotify.*`: `Start` runs it with stdout/stderr on pipes (64 KB), stdin NUL, `CREATE_NO_WINDOW |
  CREATE_SUSPENDED`, in a `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` job (ends with the game), environment ours plus
  `RUST_LOG=libmdns=info,librespot=info,librespot::player_event_handler=debug`, and
  `--name <SpotifyName> --backend pipe --format S16 --bitrate 320 --initial-volume 100 --volume-ctrl fixed
  --disable-audio-cache --cache <.asi dir>\SDRadio-spotify --onevent "cmd /c rem"` (all accepted by 0.8.0).
- Audio: the pipe sink writes 44.1 kHz S16 stereo to stdout with blocking writes, so it runs as fast as it's read.
  `ReadAudio` resamples (`streamdec::Resampler`) into a queue and stops reading at 2.5 s queued; the feeder
  (10 ms) hands 2 s at once when the game starts playing the station (`live::Listening(3 s)`; the reader's
  2 s resume lead), then by the QueryPerformanceCounter clock, padding silence after 200 ms without data
  (Spotify paused). While not listening it takes nothing: librespot blocks and the music holds. Delay from the
  Spotify app to the ear ~2.5 s queue + ring lag + Wwise's buffer (several seconds). Known: coming back replays
  up to ~3 s (the new reader starts 5 s behind the ring's end, which still holds the audio from before).
- Titles: librespot 0.8's `player_event_handler` runs `--onevent` (split on whitespace, env vars `PLAYER_EVENT`,
  `NAME`, `ARTISTS` one per line, `ALBUM`, ...) and first logs `debug!("Running {onevent} with environment
  variables:\n{env_vars:#?}")`. `EventParser` reads that block from stderr (Rust Debug escapes, `Unescape`);
  `track_changed` sets the HUD title "Artist A, Artist B - Name". `cmd /c rem` does nothing and, being a console
  program started from librespot's hidden console, shows no window. Other INFO/WARN/ERROR lines are logged as
  `spotify: ...`.
- **Persistent source** (`live::SetSource(..., persistent)`): the live manager doesn't stop it 10 s after the
  station is left (that would drop the phone's Connect session); it holds instead (above). librespot restarts
  5 s after exiting; a missing librespot.exe is logged once and leaves the station silent.
- `tests/spotify_test.cc`: parsing, and the whole source with `tests/librespot_fake_manual.exe` (compiled, not
  run by itself) as librespot: arguments and RUST_LOG checked by the fake, the title (UTF-8, escapes, two
  artists), 4.6 s in the ring after 3 s (2 s head + real time), nothing fed while not listening. Under Wine
  (CI copies only the tests) the fake is missing and that part is skipped.
- Untested: a real Spotify account, discovery through Windows Firewall (likely a prompt on first run), how
  quickly librespot reacts after being held for minutes (its connection may time out), the replay on return.

## Default station (2026-11-02, `[Station] Default = music | live | off`, default music; asked for by players)

- How the game picks the station on getting in (legacy IDA; the installed build's database failed to open with
  "internal error 1228" that day, after its `.i64` had been rewritten at a close): `VehicleAudioComponent::Init`,
  for the player as driver (radio enabled), takes `RadioFullyControlled::sm_playerRadio`; back in the last car
  (`sm_lastPlayerVehicleAudioComponent`) it sets `sm_playerRadioStationSetInLastVehicle` (saved by `Shutdown` from
  the radio's current station); in another car it sets the audio subtype's RadioStation (float at +49*4 of its
  property image) when > 0, then 11 in a police or emergency car. A car without one leaves the radio on the
  player's last station. `VehicleInteractTask::Begin` sets the scene object's `RadioStation` property (mission
  cars) straight through `Radio::SetStation`; Skookum `set_radio_station` goes through `SetRadioStation`.
- The user chose (2026-11-02) to replace only the car model's pick: `VehicleAudioInitHook` marks the thread inside
  Init, and `SetStationHook` turns a station change there to anything but 11 into `DefaultStation()` (music, else
  live; or live, else music). The restore equals the current station, HKPD is 11, and mission/script stations
  come from outside Init, so all of those stay. Alternatives offered and not taken: every car entry; once per
  session. Logged as `radio: default station: X instead of the car's own station Y`. Not yet in game.
- **`[Station] KeepLast`** (2026-11-24, default 1; a Nexus player asked to always get the station last heard,
  which `Default = music` only half did; the user wanted it as a switch): the model's pick becomes the station the
  player's radio was last tuned to (`gLastStation`, set by `NoteTuned` after Next/Prev/SetStation, any station but
  HKPD 11), `DefaultStation()` only while there is none. Only the player's radio counts (`gPlayerRadio`: the radio
  of a SetStation inside Init or of the station buttons), in case other radios go through SetStation. A car without
  a preferred station still leaves whatever plays (after a police car, possibly HKPD: the game's behavior). Logged
  as `radio: last station: ...`; the setting at startup as `hook: getting into another car: ...`. Not yet in game.
  The same day both keys became `[Car] Station` (`last` = KeepLast 1 with Default music, `sdradio`, `live`,
  `game` = Default off; see `core/config.*`).

## Several stations, one per folder (2026-11-03; not yet in game)

Asked for on Nexus by two players (2026-10-01: one channel per folder, genre stations like the game's; 2026-10-30:
several add-on stations without merging them into one folder); the user answered there that it comes in a major
update. Built 2026-11-03 as the user chose: the music folder's own files stay one station (`[Station] Name`), each
top-level subfolder with everything below it is a station named after the folder (no name file), in name order
(`library::Station`); `[Station] Default = music` is the lowest-id one. The live station stays last. IDs stop at
`kMaxStationId` 44 (hooks.cc; one kept for the live station). Logos: the music folder's station keeps
`SDRadio-logo`, subfolder stations get `SDRadio-logo-<n>` (n-th subfolder station; the folder's `logo.png`, else the
built-in), the live one `SDRadio-logo-live` (the music folder's picture), texture `Logo_SDRadio_<suffix>`; packs of
suffixes no longer used are deleted at startup (`logo::RemoveOtherStationPacks`). Research behind it (legacy IDA +
the installed PCKs):

- **No station limit in the game.** `LoadRadioStationData` appends every `<Station>` to the `sm_stationList` qList
  and counts `sm_numStations`; the HUD's `ReadStationList` grows a `qArray<UIHKRadioStationData>`. Stations must
  keep ids 1..N in file order (the widget indexes `mStationData` by id - 1, `SetStation` walks the list id - 1
  steps), which appending max + 1 per station does.
- **Memory**: `RadioStation` (0x170) and every `TrackAsset` (0x40, plus its strings) come from
  `g_AudioComponentPool` (`InitAudioMemPool`: 896 KiB, overflowing into `gMainMemoryPool` with a warning, not
  failing). 255 tracks are ~16 KB of assets plus their strings, so even 30 full stations stay around 1 MB; the Main Pool's ~50 MiB of
  headroom (workspace CLAUDE.md) isn't at risk. Only the current station's bank is loaded.
- **IDs**: every ID SDRadio generates (bank, mixer, sound/action/file per track, the game's `play_station_*` event
  and ident names) checked for stations 12-99 x tracks 1-255 against all 87k IDs in SFX.pck + English(US).pck
  (bank/stream tables, HIRC objects, DIDX) and against each other: **clean through station 44**; the first clashes
  are 45 (`play_station_45_track_124`), 87, 97. So cap our stations at id 44 (33 stations after the game's 11),
  or check more IDs before raising it.
- **`Radio::SetStation(index)` with an index past the end** walks to the list head and makes it the current
  station (a bogus pointer). Harmless as long as the station count is fixed for the session: the player's last
  station (`sm_playerRadioStationSetInLastVehicle`) lives only in memory (Init / Shutdown), not in saves, and
  scripts only name the game's stations.
- **Logos**: one texture pack per station (each folder's `logo.png`, else the built-in one), with its own file
  and texture name (`img://` resolves by name hash): the widget's same-pack bug (Live station, "Stuck after
  switching") then can't happen, though the LoadTextures hook would cover it anyway.
- **Per-folder limits that stay**: 255 tracks per station (`SetupTrackAsset`'s index is a byte), names <= 63 bytes.
- **Scan time** grows with the library: `Probe` takes an MP3's exact length with `drmp3_get_pcm_frame_count`
  (decodes every frame), and the Radios.xml hook gives the scan 30 s. A big multi-folder library may need a
  length cache (path + size + mtime) or stations built from whatever finished.
- Open: existing players with subfolders now get several stations (documented, no switch); cycling through 11 + N
  stations gets long.

## Multichannel tracks (2026-11-04; not yet in game)

The user's Dolby Atmos `.m4a` (E-AC-3 JOC, 5.1 core + 15 objects) played folded to stereo, and its surrounds
held content of their own. The user: passthrough is the better default, stereo or surround. So a track's
channels go to Wwise as they are, and Wwise does the rest. Research (legacy IDA, Wwise 2012.2):

- `CAkSrcFilePCM::ParseHeader` takes any `dwChannelMask` into the voice's `AkAudioFormat`.
- The radio is 2D without the panner, so `CAkVPLSrcCbxNodeBase::ComputeSpeakerMatrix2D` →
  `CAkSpeakerPan::GetSpeakerVolumes2DPan` gives each input channel unity gain on its own speaker (internal order
  FL FR C BL BR SL SR, LFE apart): for a 0x37/0x3F input the back pair goes to SL/SR when the output is 7.x
  (`(out & ~LFE) - 0x633` is 0 or 4), else to BL/BR. It only handles base masks (LFE aside) 0x3, 0x7, 0x33,
  0x37, 0x633, 0x637 (and mono); any other mask (e.g. 0x607/0x60F, side 5.x) leaves the volumes unset.
- The voice is mixed into its bus by `CAkMixer::Mix3D`, which turns that matrix into the bus's layout with
  `AkDownmix::ComputeVolumes`: into stereo FL + 0.707 C + 0.707 BL + 0.707 SL (right likewise), into 5.1 sides
  added to backs, into 7.1 as is; LFE only to an output with LFE.
- `radio_car` and `master_music` are mixing buses in the output's layout: SDAtmos's log shows both at 0x63F
  (no channel config of their own forcing stereo).
- The radio's effect (`287224143`, plugin 0x00820003 = Time Stretch, for slow motion) sizes its phase vocoder
  by the input's channel count (`CAkTimeStretchFX::Init`), so it handles 6 or 8 channels.

`layout::ForWwise` keeps those layouts (side 5.x relabelled as back: same channel order, and Wwise sends a 5.1
back pair to the sides of a 7.1 output anyway), folds the rest to stereo with the same coefficients, and keeps
mono duplicated to stereo (0 dB both sides, as before). Memory: a track is decoded whole, so 5.1 is 3× stereo
(~170 MB for 5 min). Live sources stay stereo. Open: hearing it in game, with SDAtmos (5.1 into its bed) and
on stereo (Wwise's fold); playing the Atmos objects themselves would need a JOC decoder (Cavern, C#, its own
non-commercial-leaning licence) and SDAtmos's object path, bypassing Wwise: shelved by the user.

## Design decisions (don't undo without reason)

- **Inside Wwise via files, not voices**: serving a bank + PCM streams keeps every game behavior (bus,
  effects, RTPCs, pause, ducking, end-of-track callback, SDAtmos routing) without touching the render path.
- **Actor-mixer + Sounds, not interactive music**: music segments need their duration in the bank; plain
  streamed Sounds take it from the WAV header. Music nodes can't parent Sounds, hence our own mixer with the
  top node's parameters instead of reusing 992991330.
- **Object order** in HIRC: effect, sounds, mixer, actions, events (children before parents, actions before
  events), as the bank generator does. A node's override bus must exist at load time (radio_car is in
  Init.bnk); a missing parent is skipped silently.
- **Exact lengths**: the WAV header (and so the stream size Wwise knows) is written at Open from the scanned
  length; dr_mp3's frame count matches its decode exactly. Short decode → silence, long → cut.
- **Memory**: a track is one `new[]` of its PCM size (~42 MB for 4 min), committed as the decoder writes;
  freed when Wwise closes the stream.
- The original Radios.xml buffer is leaked once (~20 KB): its free isn't reachable from the hook.
- IDs: bank `mus_radio_station_<id>`, files/sounds/actions `sdradio_station_%02u_*` (FNV-1); none collide with
  the 45k IDs in SFX.pck + English(US).pck (checked for station 12, tracks 1-255).
- **Logo as a texture pack of our own, not a borrowed slot**: a first version (2026-09-26, worked in game)
  swapped the HKPD scanner's logo texture in `ID3D11Device::CreateTexture2D`, but the HKPD station is a
  regular choice in any police car (and players get one from the story), so it showed our logo too. The
  pack needs no hooks at all and borrows nothing. Don't go back to a D3D swap.
- **Pack files next to the .asi, reached with `..\..\`**, not in the game's `Data\UI`: the mod's files stay
  in `plugins\`. Rewritten only when their bytes change.
- **Silhouette only, no color**: the holder's white tint is in RadioStations.swf's PlaceObject; untinting it
  through Scaleform's Value API crashed on the cover-art branch. The user chose white-only (2026-09-26).
- **Bigger texture than the slot**: `onLoadInit` sets the holder to 128×64 whatever the image size, and
  Scaleform takes the size from the D3D texture, so 512×256 just renders sharper.

## Facts established (legacy addresses; see docs/radio-internals.md)

- Stations: `RadioStation` 0x170 bytes, `m_name` char[64] (qSPrintf, unbounded → we cut to 63), `m_id` +0x24,
  `m_bankId` +0x118 (`mus_radio_station_%d`), `m_bIsCopScannerStation` +0x169 (HKPD, id 11: selectable in police cars).
- Asset kinds: track (`play_station_%02u_track_%02u`), DJ, ad, ident (`play_station_%02u_ident`);
  `DetermineAssetType` returns track whenever rand(100) ≤ chanceTrack.
- HUD: `UIHKRadioStationWidget::ReadStationList` → `img://<TextureName>`, `Data\UI\<TexturePack>.perm.bin`;
  station name and song title go through `UI::LocalizeText` (unknown strings expected to pass through).
  Logos are 128×64 DXT5, black on transparent; RadioStations.swf places the holder clip with a color
  transform mult (0,0,0,1) add (255,255,255,0), so they show white. The widget sits on
  `Backing_9Slice_Metal_1`: logo at (0,0), name at (140,6), title at (140,30.4); it fades out 4 s after the
  last input. `tools\extract.ps1 gfx 'Screens.RadioStations'` shows the placements and cxforms.
- UI texture packs (legacy names): `UIHKRadioStationWidget::LoadTextures` → `UIScreenTextureManager::
  QueueTexturePackLoad("Data\UI\<pack>.perm.bin")` → `DataStreamer::QueueStream` → `OpenFiles` opens it and
  the `temp.bin` of the same name through `StreamFileWrapper::Open`: `BigFileSystem::GetFileInfoFromBigFile`
  (hash of the path), else `qOpen` → `PCFileDevice::FileOpen` → `CreateFileA` (loose file, relative to the
  game folder). `LoadStreamResources` registers the loaded temp.bin under `GenerateResourceFileUID(Texture,
  path)` = CRC-upper of the path from its last `data\` without slashes, seeded with the hash of
  `Illusion:Texture:`; `TexturePlat::OnLoad` finds the pixels by the texture's `mTextureDataHandle` UID
  (+0xB0) and `mImageDataPosition`. `img://<name>` resolves by `qStringHashUpper32(name)` (case-insensitive).
  Every UI texture has 1 mip, alpha state `A3833FDE`, and the same constant words (`logo_pack.cc`);
  mipmapped game textures pack levels tightly down to a 4-pixel side. `logo_test` has the verified UIDs.
- Wwise bank format v88 details (LoadSource, SetNodeBaseParams, action/event layouts) are in the bank.hh
  header comment and docs; streamed PCM requires `wFormatTag == 0xFFFE` (`CAkSrcFilePCM::ParseHeader`).
- The game's banks declare feedback data (BKHD +12 = 1), so every node ends with a feedback-bus u32.
- External sources exist only in dialogue banks (`dlg_external`); not used.
- Signatures are unique in both builds (installed: ExtractFromCache +0x8A920, dispatcher Open +0x149B10,
  deferred Read +0xA36270, package Close +0x143B60, BankLoadCallback +0x143190, CreateAndPlayEvent +0x143EE0).

## Plan

1. First in-game test — **passed** 2026-09-24 (Windows).
2. Own HUD logo (5) — **passed** 2026-09-26 (Windows, with FileRedirector.asi installed: no conflict): 私家台
   on our station, HKPD keeps its own. A player `logo.png` in game not yet tried (the code path is tested).
3. Next: Linux/macOS runs in game (the user has both; Wine/Proton/CrossOver; the tests already pass under
   Wine in CI), Chinese titles on the HUD without SDCNLoc,
   long-track seek behavior (`SeekMS` on resume reads far ahead: decode-to-position latency).
4. Several stations, one per folder (promised to players on Nexus; built 2026-11-03, see "Several stations";
   test in game), shuffle/order option, M3U playlists.
5. Live station / internet radio (2026-10-23, see their sections; hitches, stuck switch and HUD title done and
   confirmed in game): next AAC streams
   (many stations; needs a decoder: Media Foundation can't take a byte stream as simply, a bundled one would
   need a license check), several stations or a station list, SHOUTcast 1's `ICY 200 OK` (raw socket). A
   browser dashboard was discussed (2026-10-22, like FH6 Universal Radio's): own code, localhost by default
   with a token and a Host check, LAN only as an option, no API that sets paths or starts programs (FH6's
   allows any origin and sets executable paths); `ShellExecute` to open it (Wine hands that to the Linux
   browser). WebView2: not needed, and it doesn't run under Wine.
6. Another app's audio: own code on `main` since 2026-10-23, works in game (see "App audio"); the HUD title
   from its media session too; a log warning when the app is muted or on the default device (2026-10-27). The GPL branch `gpl/external-audio` (code from FH6 Universal Radio) is parked;
   keep rebasing it. Spotify through librespot since 2026-10-23 (see "Spotify"): try it with an account; decide
   whether to build and bundle librespot in CI (notices for its crates).
