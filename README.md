<p align="center"><img src="assets/decocosubs.svg" width="112" alt="DecocoSubs icon"></p>
<h1 align="center">DecocoSubs</h1>
<p align="center"><strong>Your subtitles. Inside Adobe Audition.</strong><br>Read dialogue, color actors and create markers without burning subtitles into video.</p>
<p align="center">
  <a href="https://github.com/BrainDeLook/DecocoSubs/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows_x64-0066ff?style=for-the-badge"></a>
  <a href="CHANGELOG.md"><img alt="Changelog" src="https://img.shields.io/badge/Read-Changelog-333333?style=for-the-badge"></a>
  <a href="BINARY-LICENSE.txt"><img alt="DecocoSubs Binary License 1.0" src="https://img.shields.io/badge/License-Binary--1.0-355d46?style=for-the-badge"></a>
</p>
<p align="center"><strong>English</strong> · <a href="README.ru.md">Русский</a> · <a href="#getting-started">Getting started</a> · <a href="#requirements-and-limitations">Requirements</a></p>

## Made for voice-over work

DecocoSubs is an independent **Adobe Audition CEP extension** for people recording dialogue, dubbing or editing audio against a script. Load an SRT or ASS file and read synchronized subtitles over Audition's Video preview, including its full-screen mirror. No intermediate hard-subbed video, encoding queue or separate subtitle player.

It installs as an Audition panel: **Window → Extensions → DecocoSubs**. Dock it in your workspace and use Audition's playback controls as usual. Video and subtitle files remain unchanged.

## What you get

| Feature | How it helps |
| --- | --- |
| **SRT and ASS preview** | Bold SRT captions with an outline and translucent background; ASS styling and positioned captions are preserved. |
| **Full-screen subtitles** | Read captions in the full-screen Video mirror as well as the docked preview. See the viewport limitations below. |
| **Next-line preview** | See the next SRT or ASS line below the current one. Optional carousel animation promotes it at its cue time. |
| **Actor colors** | Recolor selected ASS actors and reuse remembered profiles across subtitle files. |
| **Session memory** | Each saved SESX remembers its own subtitle file; a new session starts empty. |
| **Size and offset** | Adjust subtitle size from 50–200% and fine-tune synchronization without editing the file. |
| **Audition markers** | Import all dialogue or selected actors as point or range markers, into the session or a clip's source audio. |
| **CSV export** | Save compatible marker files using the same format as [Audition Markers for Subtitle Edit](https://github.com/BrainDeLook/subtitleedit-audition-markers). |
| **Embedded video subtitles** | Choose a text track, retain ASS actors and styling, and optionally insert the video into the multitrack session. |
| **Stereo conversion** | Downmix multichannel video audio manually or automatically; mono and stereo stay unchanged. |
| **Local operation** | Rendering and settings work locally. No cloud account, paid API or model downloads. |

## Getting started

1. Download **DecocoSubs-Setup-0.14.2.exe** from the [latest release](https://github.com/BrainDeLook/DecocoSubs/releases/latest).
2. Run the installer. It installs the extension for your Windows user, with documentation and an uninstaller.
3. For this unsigned local CEP extension, enable the installer's **PlayerDebugMode** option if your CEP configuration requires it. This is a shared Adobe CEP setting.
4. Open Audition, then **Window → Extensions → DecocoSubs**. After an upgrade, save your work and restart Audition if the panel has not refreshed.
5. Open DecocoSubs and start using it. Version 0.14.1 and later require no activation key.
6. Open or drop an **SRT/ASS** file, or drop a video to choose its embedded subtitles. Start playback in Audition.

The installer does **not** include Adobe Audition. Both the extension and the Windows installer are currently unsigned.

## Working with subtitles

**Actor profiles.** Load an ASS file with populated Name/Actor fields. Select the actors to recolor, then choose their colors. Matching ignores case and redundant whitespace, so a remembered actor can be recognized in another file. Use the HEX field beside each swatch to type, copy or paste a color such as `#12ABEF`. Text-editing shortcuts stay in focused panel editors; Audition shortcuts are released when you leave them. The remembered-actors list lets you edit or forget profiles even when they are absent from the current file. SRT and empty actor names do not provide actor-specific matching.

**Session memory.** Saved SESX sessions keep separate subtitle paths. Switching sessions clears the old preview before restoring the current session's file. Unsaved-session selections last until Audition closes. A missing file is highlighted in the panel without an intrusive error dialog.

**Playback.** Size and offset changes apply immediately, including while paused. The rendering helper belongs to the panel and its Audition process; closing either stops it. There is no Windows startup entry or standalone launcher.

## Markers, when you need them

**Add the video to the multitrack session before importing markers.** Click **Метки Audition…** to open the shared import/export dialog. In **Дополнительно: импорт и CSV**, an optional checkbox also offers this dialog when you load subtitles; loading subtitles alone never forces an import.

- Choose **all cues** or **selected ASS actors**.
- Choose **session markers** or **source-audio markers** for an explicitly selected clip.
- Independently enable **range markers** to preserve cue durations; otherwise create point markers.
- Configure names, descriptions and numbering, including **Маркер 1 (25)**: filtered number followed by the original cue number.
- Import directly or save a tab-separated UTF-8 CSV. Existing CSV files are not overwritten.

Exact marker duplicates are skipped. Existing markers are never removed; this is a one-way import. A confirmed import waits for playback to stop, and the dialog closes after success. Preview offset also affects marker timing: a positive offset moves markers earlier.

Source-audio import supports whole, untrimmed and unstretched clips, including clips moved along the timeline. Cues outside the clip are skipped and ranges are intersected with its bounds. Source markers belong to the linked audio and can appear in its other clips. **Saving SESX does not save source-audio metadata:** audio extracted from video may need to be saved separately, for example as WAV. DecocoSubs never overwrites the video automatically.

## Linked subtitle timing

Enable **Связать интервалы с субтитрами** (link range markers to subtitles). Enable it **before importing range markers**. Moving marker boundaries updates the corresponding subtitle cue; shifting both boundaries preserves duration. Session and source-audio markers are supported.

New linked markers carry a `[DecocoSubs:…]` ID in their descriptions. Keep that ID to preserve the link; renaming a marker is fine. Existing untagged markers are not automatically linked. Ambiguous copies are ignored, and deleting a marker does not delete its subtitle.

Timing overrides are stored locally per saved SESX and exact subtitle-file revision. Original SRT/ASS files are never rewritten. Unsaved-session links last until the panel closes. Disabling the option freezes the current edits. Audition itself controls native marker-drag gestures.

## Stereo downmix

**В стерео** creates a stereo WAV through Audition and relinks the selected full audio clip while preserving its position and duration. Optional **Автоматически для новых видео** is off by default and processes multichannel video clips in the active session, including video already loaded when enabled; it waits for audio import to finish. Mono and stereo are skipped. Copies live in `DecocoSubs Media` beside the session (beside the source for an unsaved session); move this folder with the project. Original video stays unchanged.

Only known surround layouts and full, unstretched clips are supported. **Вернуть исходный** restores an unchanged converted clip until Audition restarts. API relinking is not a separate Ctrl+Z history step.

## Embedded video subtitles

Drop a local MKV, MP4 or another supported video into **DecocoSubs** to choose an embedded track by language, title and codec. ASS retains styling and actor names; other supported text tracks are extracted to SRT. Bitmap subtitles require OCR and are listed as unavailable. Videos with no subtitle tracks can still be inserted without subtitles.

**Prepare a compatible copy** is enabled by default and remembered in the video import dialog. For HEVC, it prepares H.264 with PCM 24-bit audio before opening the video in Audition. For other video codecs, it copies the picture and converts E-AC-3, AC-3, DTS, TrueHD/MLP, Opus and Vorbis audio to PCM. A single track in another audio format can be retried as PCM if the original fails to open. Choose the audio track in the dialog. The copy preserves the selected track's channel count and sample rate. Conversion runs only when adding video to Multitrack.

When the picture is copied, DecocoSubs checks all video timestamps. Millisecond-rounded constant frame rates are restored to an exact cadence; genuine variable frame rates and gaps are retained. This fixes black playback seen after about 12:36 in affected copies. Updates create fresh copies; existing sessions keep their current video references until you replace them.

Save the Audition session before converting video. Compatible MOV copies are stored and reused in the `DecocoSubs Media` folder next to the SESX. Keep that folder with your project. Older sessions can still reference copies in AppData.

During video import the footer shows the current stage and FFmpeg progress. If the selected FFmpeg can encode a test frame with NVIDIA NVENC, HEVC conversion offers **CPU** and **NVIDIA NVENC**. The choice is remembered. NVENC accelerates H.264 encoding.

Optional **Добавить видео в мультитрек** inserts Video Reference and audio at the start of the first empty audio track. An active, stopped multitrack session is required; Waveform is never treated as a session with tracks. Audition may ask before replacing an existing video reference. Subtitles and the optional marker prompt are loaded after insertion completes. Automatic stereo downmix remains a separate option.

An existing **FFmpeg** is required: the extension checks Subtitle Edit, its own `bin` and PATH, or lets you select `ffmpeg.exe` once. FFmpeg is not bundled in the installer. Save the session before extracting embedded subtitles. The extracted SRT and ASS files are stored and reused in the `DecocoSubs Media` folder next to the SESX. Container font attachments are not installed. Original media is never modified or re-encoded.

## Finding options

The file and marker button stay at the top. Appearance, actor colors and stereo conversion have their own sections. All marker preferences live in one dialog, with naming, opening behavior and CSV options in expandable sections. Section state is remembered, and dialog actions stay visible while settings scroll.

## Requirements and limitations

- **Windows x64**, .NET Framework 4.8 and an Adobe Audition installation with CEP support.
- **FFmpeg** is required to extract embedded subtitles and prepare compatible audio; reuse an existing installation or select `ffmpeg.exe`. It is not bundled.
- Current preview geometry assumes **16:9 video**. Other aspect ratios and video-clip offsets need further work.
- Full-screen and multi-monitor support exists, but every display arrangement has not been validated.
- User-facing panel controls are currently in Russian. This README is available in English and Russian.
- Copyright © 2026 BrainDeLook. Official builds are free for personal and professional use under the [DecocoSubs Binary License](BINARY-LICENSE.txt). DecocoSubs is developed privately.
- Independent project; not affiliated with or endorsed by Adobe.

### Compound actors

The optional **Разделять актёров через «+»** checkbox in **Актёры и цвета** treats `БРЕЙН + РЫБА + САНЯ` as individual actors in color lists and marker filters. A shared cue belongs to each participant; choosing multiple participants creates only one marker per original cue, including CSV. A leading `[ACTOR]` label matching a participant identifies the speaker for that specific cue, so separately labeled lines with the same compound actor field are colored and filtered independently. Remembered individual colors are reused; the first participant with an enabled color supplies the shared caption color. With no enabled color, ASS styling is retained. The setting is off by default and remembered across sessions. Disabling it restores literal group names and preserved group profiles. The subtitle file is never rewritten.

## Settings and maintenance

| File | Location |
| --- | --- |
| Preferences and actor profiles | `%LOCALAPPDATA%\DecocoSubs\settings.json` |
| Renderer log | `%LOCALAPPDATA%\DecocoSubs\renderer.log` |

Updates preserve actor preferences. Uninstall through Windows **Installed apps**; preferences are retained. See the [changelog](CHANGELOG.md) for release history.

<p align="center"><a href="BINARY-LICENSE.txt">Software license</a> · <a href="THIRD_PARTY.md">Third-party notices</a> · <a href="https://github.com/BrainDeLook/DecocoSubs/releases">All releases</a></p>
