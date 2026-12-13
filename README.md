<p align="center"><img src="assets/decocosubs.svg" width="112" alt="DecocoSubs icon"></p>
<h1 align="center">DecocoSubs</h1>
<p align="center"><strong>Your subtitles. Inside Adobe Audition.</strong><br>Read dialogue, color actors and create markers without burning subtitles into video.</p>
<p align="center">
  <a href="https://github.com/BrainDeLook/DecocoSubs/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows_x64-0066ff?style=for-the-badge"></a>
  <a href="CHANGELOG.md"><img alt="Changelog" src="https://img.shields.io/badge/Read-Changelog-333333?style=for-the-badge"></a>
  <a href="BINARY-LICENSE.txt"><img alt="DecocoSubs Binary License 1.0" src="https://img.shields.io/badge/License-Binary--1.0-355d46?style=for-the-badge"></a>
</p>
<p align="center"><strong>English</strong> · <a href="README.ru.md">Русский</a> · <a href="#getting-started">Getting started</a> · <a href="#requirements-and-limitations">Requirements</a></p>
<p align="center">
  <a href="https://dalink.to/braindelook_"><img alt="Donate via DALink" src="https://img.shields.io/badge/DALink-Donate-F46436?style=for-the-badge"></a>
  <a href="https://pay.cloudtips.ru/p/e95232e0"><img alt="Donate via CloudTips" src="https://img.shields.io/badge/CloudTips-Donate-FFDD2D?style=for-the-badge"></a>
</p>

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

Open **Plugin settings → Panel language** to choose **Match Audition**, **Русский**, or **English**. The choice applies across sessions. Match Audition uses English when the Audition language has no translation.

1. Download the Windows installer from the [latest release](https://github.com/BrainDeLook/DecocoSubs/releases/latest).
2. Run the installer. It installs the extension for your Windows user, with documentation and an uninstaller.
3. For this unsigned local CEP extension, enable the installer's **PlayerDebugMode** option if your CEP configuration requires it. This is a shared Adobe CEP setting.
4. Open Audition, then **Window → Extensions → DecocoSubs**. After an upgrade, save your work and restart Audition if the panel has not refreshed.
5. Open DecocoSubs and start using it. Version 0.14.1 and later require no activation key.
6. Open or drop an **SRT/ASS** file, or drop a video to choose its embedded subtitles. Start playback in Audition.

The installer does **not** include Adobe Audition. Both the extension and the Windows installer are currently unsigned.

## Working with subtitles

**Actor profiles.** Load an ASS file with populated Name/Actor fields. Select the actors to recolor, then choose their colors. Matching ignores case and redundant whitespace, so a remembered actor can be recognized in another file. Use the HEX field beside each swatch to type, copy or paste a color such as `#12ABEF`. Text-editing shortcuts stay in focused panel editors; Audition shortcuts are released when you leave them. The remembered-actors list lets you edit or forget profiles even when they are absent from the current file. SRT and empty actor names do not provide actor-specific matching.

**Actor visibility.** Clear **On video** next to an actor in the loaded ASS to hide their cues and hints for this session.

**Next cue.** In **Display**, adjust **Hint duration** relative to the center position. Double-click to restore the default, or move all the way right to show the next cue during gaps. Turn on **Smooth transitions** to promote the hint into the current cue.

**Transfer actor colors.** Open the gear menu and select **Export colors…** to save the actor profiles to JSON. On the other computer, choose **Import colors…**. Matching actor profiles are updated; the other profiles are kept.

**Portable projects.** Move the saved SESX and its `DecocoSubs Media` folder together. DecocoSubs finds the linked subtitles from the project folder after a move. Open older projects once in this version before moving them to register their subtitle links. The panel highlights a missing subtitle file.

**Resume a session.** DecocoSubs restores the selected actor, **Show only this actor on video**, the preceding-cue hint, and the subtitle offset for each saved session. Click **Resume last cue** in **Cues** to jump to the last cue you selected.

**Playback.** Size and offset changes apply immediately, including while paused. The rendering helper belongs to the panel and its Audition process; closing either stops it. There is no Windows startup entry or standalone launcher.

## Markers, when you need them

**Add the video to the multitrack session before importing markers.** Click **Audition markers…** to open the import and export dialog. To show it when you open a subtitle file, enable **Offer to import markers when opening subtitles** under **Plugin settings**. Import starts after confirmation.

- Choose **All cues** or **Selected actors**. Actor filtering requires an ASS file with actor names.
- Set **Destination** to **In the multitrack session** or **In the clip’s source audio**. Select a clip for source-audio markers.
- Turn on **Range markers** to preserve cue durations. With the option off, the import creates point markers.
- Choose names, descriptions, and numbering under **Names and descriptions**. **Renumber from 1: Marker 1 (25)** puts the sequence number before the original cue number in parentheses.
- Click **Import** or use **Export CSV…** to save a tab-separated UTF-8 file. If a CSV already exists, DecocoSubs writes a new file.

Import skips exact duplicates and keeps existing markers. A confirmed import waits for playback to stop, and the dialog closes after success. A positive subtitle offset moves imported markers earlier. Use **Move markers…** when changes to the subtitle file call for updating matching session markers.

Source-audio import supports whole, untrimmed and unstretched clips, including clips moved along the timeline. Cues outside the clip are skipped and ranges are intersected with its bounds. Source markers belong to the linked audio and can appear in its other clips. **Saving SESX does not save source-audio metadata:** audio extracted from video may need to be saved separately, for example as WAV. DecocoSubs never overwrites the video automatically.

## Linked subtitle timing

Enable **Link ranges to subtitles** before importing range markers. Moving marker boundaries updates the corresponding subtitle cue. Shifting both boundaries preserves duration. This works with session markers and source-audio markers.

New linked markers carry a `[DecocoSubs:…]` ID in their descriptions. Keep that ID to preserve the link; renaming a marker is fine. Existing untagged markers are not automatically linked. Ambiguous copies are ignored, and deleting a marker does not delete its subtitle.

Timing overrides are stored locally per saved SESX and exact subtitle-file revision. Original SRT/ASS files are never rewritten. Unsaved-session links last until the panel closes. Disabling the option freezes the current edits. Audition itself controls native marker-drag gestures.

## Stereo downmix

**Convert to stereo** creates a stereo WAV through Audition and relinks the selected full audio clip while preserving its position and duration. **Automatically for new videos** is off by default. When enabled, it processes multichannel video clips in the active session and waits for audio import to finish. Mono and stereo are skipped. Keep the `DecocoSubs Media` folder with the session to retain the WAV copies.

Stereo conversion supports known surround layouts and full, unstretched clips. **Restore original** restores an unchanged converted clip until Audition restarts.

## Embedded video subtitles

Drop a local MKV, MP4 or another supported video into **DecocoSubs** to choose an embedded track by language, title and codec. ASS retains styling and actor names; other supported text tracks are extracted to SRT. Bitmap subtitles require OCR and are listed as unavailable. Videos with no subtitle tracks can still be inserted without subtitles.

Under **Video transcoding**, choose **Always** (the default), **Only when incompatible**, or **Never (original file)**. In automatic mode, standard H.264 MP4/MOV with one compatible audio stream opens directly. If only the audio needs preparation, DecocoSubs can copy the picture unchanged into a MOV. Choose the source stream under **Audio track** if the file has multiple audio streams. Original-file mode requires one audio stream and excludes HEVC to avoid known Audition crashes. Subtitle-only extraction skips video preparation.

Save the Audition session before converting video. Compatible MOV copies are stored and reused in the `DecocoSubs Media` folder next to the SESX. Keep that folder with your project. Older sessions can still reference copies in AppData.

During video import the footer shows the current stage and FFmpeg progress. If FFmpeg can encode a test frame with NVIDIA NVENC, **H.264 encoder** offers **CPU** and **NVIDIA NVENC**. DecocoSubs remembers your encoder choice.

Enable **Add video to multitrack** to insert the picture into Video Reference. Under **Audio destination**, choose **First available** or a specific empty track for its audio. DecocoSubs checks that the track is available before converting the video. Stop playback before importing. Audition may ask before replacing an existing video reference. Subtitles and the optional marker prompt appear after insertion completes.

If video playback stutters or goes black in an existing session, stop playback, save the session and select **Repair video…**. DecocoSubs creates an H.264 MOV in `DecocoSubs Media`, replaces the Video Reference clip's source and reopens the same SESX at the current playhead. Audio clips, markers and video placement stay intact. The folder also contains a backup of the SESX from before the replacement.

The extension looks for **FFmpeg** in Subtitle Edit, its own `bin` folder, and PATH. Use **Select FFmpeg…** if you need to locate `ffmpeg.exe` yourself. Save the session before extracting embedded subtitles so the extracted SRT and ASS files can be saved to `DecocoSubs Media` next to the SESX.

## Finding options

The file and **Audition markers…** button stay at the top. Use **Cues** for search and navigation, **Display** for subtitle appearance, **Actors and colors** for actor profiles, and **Audio** for stereo conversion. The marker dialog groups naming, opening behavior, and CSV settings into expandable sections.

## Requirements and limitations

- **Windows x64**, .NET Framework 4.8 and an Adobe Audition installation with CEP support.
- **FFmpeg** is required to extract embedded subtitles and prepare compatible audio; reuse an existing installation or select `ffmpeg.exe`. It is not bundled.
- Current preview geometry assumes **16:9 video**. Other aspect ratios and video-clip offsets need further work.
- Full-screen and multi-monitor support exists, but every display arrangement has not been validated.
- Copyright © 2026 BrainDeLook. Official builds are free for personal and professional use under the [DecocoSubs Binary License](BINARY-LICENSE.txt). DecocoSubs is developed privately.
- Independent project; not affiliated with or endorsed by Adobe.

### Compound actors

Enable **Split actor names joined by “+”** in **Actors and colors** to treat `ALEX + SAM` as individual actors in color lists and marker filters. Shared cues belong to every listed actor. Choosing several participants creates one marker per original cue. A leading label such as `[ALEX]` identifies the speaker for that cue. Otherwise, the first participant with an enabled custom color supplies the shared caption color. With no enabled color, ASS styling is retained. The setting is off by default and remembered across sessions.

## Settings and maintenance

| File | Location |
| --- | --- |
| Preferences and actor profiles | `%LOCALAPPDATA%\DecocoSubs\settings.json` |
| Renderer log | `%LOCALAPPDATA%\DecocoSubs\renderer.log` |

Updates preserve actor preferences. Uninstall through Windows **Installed apps**; preferences are retained. See the [changelog](CHANGELOG.md) for release history.

## Support the project

If DecocoSubs helps with your dubbing workflow, you can buy the author a coffee. Donations are optional.

[DALink](https://dalink.to/braindelook_) · [CloudTips (cards and SBP)](https://pay.cloudtips.ru/p/e95232e0)

<details>
<summary><strong>Build from source</strong></summary>

On Windows, install Python 3 with `zstandard`, Node.js, .NET Framework 4.8 and Inno Setup 6.

```powershell
python tools/fetch_native.py
./build.ps1 -InnoCompiler 'C:\path\to\Inno Setup 6\ISCC.exe'
Get-ChildItem tests/*-test.js | ForEach-Object { node $_.FullName }
```

Native downloads are pinned by SHA-256 in `native-lock.json`. Build output is in `dist/`. Generated dependencies, logs, binaries and owner-only tools are excluded from Git.

To regenerate the matching SVG, PNG and multi-resolution ICO, install Pillow and run `python tools/make_icon.py`. Icon formats share the same geometry.

</details>

<p align="center"><a href="BINARY-LICENSE.txt">Software license</a> · <a href="THIRD_PARTY.md">Third-party notices</a> · <a href="https://github.com/BrainDeLook/DecocoSubs/releases">All releases</a></p>
