# Changelog

## 0.14.8 — 2026-12-23 (stable)

- Исправлено экранирование кавычек, обратных слэшей, управляющих символов и разделителей строк при передаче путей и имён маркеров в ExtendScript: файлы и маркеры с такими символами в именах больше не ломают обновление оверлея и синхронизацию маркеров.
- Снижена нагрузка панели: пока аудио не открыто, опрос хоста замедляется, а перетаскивание ползунка размера субтитров применяет размер сразу, но сохраняет настройки только при отпускании.
- Удалён неиспользуемый код офлайн-лицензий; версия сборки теперь берётся из одного файла, установщик и манифест собираются с проверкой соответствия версии, а CI закрепляет версии Actions и запускает все тесты.

- Fixed escaping of quotes, backslashes, control characters and line separators when passing paths and marker names to ExtendScript, so files and markers with such characters no longer break overlay updates and marker sync.
- Reduced panel load: host polling slows down while no audio is open, and dragging the subtitle size slider applies the size immediately but saves settings only on release.
- Removed unused offline licensing code; the build version now comes from a single file, the installer and manifest are checked against it, and CI pins Actions versions and runs all tests.

## 0.14.7 — 2026-12-14 (stable)

- В отдельном разделе «Стиль ASS» доступны оформление из файла и предустановки «Компактный · Arial» и «Крупный · Tahoma». Они применяются к диалогам в предпросмотре, сохраняя надписи и исходный файл.
- Подложка следующей реплики теперь рассчитывается по видимым буквам, с одинаковыми отступами по краям.

- The new ASS style section offers the file's original style, Compact · Arial, and Large · Tahoma. Presets style dialogue in the preview while preserving signs and the source file.
- The next-cue background now fits the visible text with balanced side padding.

## 0.14.6 — 2026-12-14 (stable)

- Ползунок времени показа следующей реплики регулирует длительность относительно стандартного значения с шагом 0,1 с. Стандарт находится в середине, справа до упора — «Всегда». Двойной щелчок возвращает стандарт.
- Плавная смена работает и после пауз, когда следующая реплика видна к моменту перехода. У опции убрана пометка «эксперимент».
- Галочка «На видео» у каждого актёра в загруженном ASS сразу меняет видимость его реплик и подсказок. Настройки сохраняются отдельно для каждой сессии.
- Панель и диалоги уплотнены для маленьких окон. Подпункты визуально отделены от разделов, ползунки подсказки выровнены, а параметры подложки расположены под «ASS простым текстом».

- The next-cue duration slider adjusts the default display time in 0.1-second steps. The center restores the default, the far right means Always, and double-click resets the slider.
- Smooth transitions work after gaps when the next cue is visible at the transition. The experimental label has been removed.
- The On video checkbox next to each actor in a loaded ASS file immediately hides or shows their subtitles and hints. Visibility is remembered per session.
- The panel and dialogs are more compact in small windows. Subsections have clearer hierarchy, hint sliders align, and background settings are below the plain-text ASS option.


## 0.14.5 — 2026-12-13 (stable)

- В настройках плагина можно экспортировать и импортировать цвета актёров. JSON сохраняет имя, цвет и состояние раскраски каждого актёра. Импорт обновляет совпавшие профили и сохраняет остальные.
- Цвет актёра в подсказке следующей реплики можно включать и выключать независимо от запасного цвета. При включённом наследовании цвет актёра имеет приоритет.
- Подсказка и плавная смена работают в ASS, где реплики ссылаются на отсутствующий стиль, если стиль Default расположен внизу.

- Plugin settings can export and import actor colors. The JSON file stores each actor's name, color and enabled state. Import updates matching actors and keeps the remaining profiles.
- Actor color inheritance for next-cue hints can be toggled independently of the fallback color. When enabled, the actor color takes priority.
- Next-cue hints and carousel transitions work with undefined ASS styles when the Default style is bottom-aligned.


## 0.14.4 — 2026-12-03 (stable)

- Кнопка **Исправить видео…** готовит совместимый H.264 MOV и меняет только видеореференс в текущей сессии. Позиция и обрезка видео, звук и метки сохраняются. Резервная копия SESX остаётся в `DecocoSubs Media`.
- При импорте видео можно перекодировать всегда, только при несовместимости или никогда. В режиме «Только при несовместимости» доступен прямой импорт совместимых MKV с H.264 и AAC.
- У копий для Audition исправлена временная шкала видео и контейнера, которая могла вызывать чёрный экран во время воспроизведения.
- Подсказка следующей реплики поддерживает свой цвет. При плавной смене она постепенно принимает оформление основной реплики. Для ASS и SRT панель резервирует место снизу, когда подсказке его не хватает.

- **Repair video…** creates a compatible H.264 MOV and replaces the video reference in the same SESX. Placement, trims, audio and markers are preserved, with a session backup in `DecocoSubs Media`.
- Video import supports always converting, converting only when needed, and using the original. Compatible H.264/AAC MKV files can be imported directly when enabled.
- Corrected video and container timing in converted files to address black playback frames in Audition.
- The next-cue hint can use a custom color and gradually adopts the main cue style during the transition. ASS and SRT reserve room for the hint when needed.

## 0.14.3 — 2026-11-30 (stable)

- Общие настройки открываются кнопкой с шестерёнкой. Язык панели можно выбрать вручную или брать из Audition. Здесь же настраивается предложение импорта меток при открытии субтитров.
- Прозрачность подложки основной реплики ASS и SRT регулируется от 0 до 100%. Исходное значение — 50%.
- SESX можно переносить вместе с папкой `DecocoSubs Media`. Панель восстанавливает привязку субтитров, выбранного актёра, режим показа и смещение. Из списка реплик можно перейти к последней выбранной строке.
- При импорте видео можно указать конкретную пустую дорожку для звука или выбрать первую свободную. Наличие места проверяется до перекодирования.
- Окно выбора файла открывается на мониторе Audition, если Windows запомнила положение за его пределами. Английская документация и установщик обновлены.

- The gear button opens plugin settings, including panel language and the automatic marker prompt.
- The main subtitle background has adjustable transparency for ASS and SRT. The default stays at 50%.
- Saved projects can travel with their `DecocoSubs Media` folder. Actor selection, actor-only preview, subtitle offset and the last selected cue are remembered by session.
- Video import can use the first empty audio track or a specific empty track. The destination is checked before transcoding.

## 0.14.2 — 2026-11-29 (stable)

- В разделе «Отображение» одна настройка подложки для основной реплики SRT и ASS. У подсказки отдельная настройка.
- Опция «Показывать следующую реплику» выводит подсказку под текущей репликой SRT и ASS с отдельными ползунками размера и прозрачности (80% и 40% по умолчанию). Цвет актёра для подсказки можно отключить отдельно. Длинная подсказка занимает до двух строк и заканчивается многоточием. По умолчанию выключена.
- Подсказка крепится у нижнего края видео с небольшим отступом. При включённой карусели SRT использует отдельный отступ.
- Добавление видео в мультитрек через панель всегда готовит копию MOV (H.264 + PCM) рядом с сессией.
- Экспериментальная «Плавная смена» поднимает подсказку с началом её реплики. Предыдущая реплика затухает к своему концу. Размер и оформление меняются в движении, а следующая подсказка появляется у нижнего края. Рендерер обновляет только область субтитров во время перехода. По умолчанию выключена.
- При паузе между соседними репликами до секунды карусель удерживает подсказку на экране вплоть до начала её подъёма. Поддерживаются небольшие нахлёсты реплик одного актёра. Если внизу мало места, подсказка уменьшается, сохраняя позицию основной строки.
- При включённой карусели для SRT резервируется место под подсказку. Обычный режим SRT и расположение ASS используют прежние отступы.

## 0.14.1 — 2026-11-29 (stable)

- DecocoSubs доступен бесплатно. Удалена активация по ключу из панели и рендерера.

## 0.14.0 — 2026-11-26 (stable)

- При импорте видео HEVC в мультитрек готовится копия H.264 с выбранной аудиодорожкой в PCM. Это обходит сбой видеоимпортёра Audition на HEVC Main 10.
- Окно импорта показывает текущий этап и прогресс FFmpeg. При рабочем NVIDIA NVENC для H.264 можно выбрать видеокарту или процессор. Выбор запоминается.
- Совместимые MOV, извлечённые SRT и ASS и стереокопии WAV сохраняются в общей папке `DecocoSubs Media` рядом с SESX.

- «Обновить метки» показывает, какие метки можно передвинуть. После подтверждения Audition открывает тот же SESX с обновлёнными метками. Прежнее состояние файла сохраняется в папке Backup.
- Старые номерные метки можно включить в обновление, если номер и текст однозначно совпадают с репликой.
- После сохранения новых таймингов панель предлагает перенести метки. При переоткрытии сессии сохраняются привязка субтитров и позиция курсора.
- Повторный импорт распознаёт метки DecocoSubs по реплике даже после сдвига. Перенос удаляет совпадающие дубли и закрывает уведомление.
- Перенос открывается в отдельном окне. Если метки пока есть только в открытой сессии Audition, окно предлагает сохранить сессию и автоматически продолжает проверку.

- DecocoSubs автоматически перечитывает открытые SRT, ASS и SSA после сохранения. Если новая версия недоступна или не читается, продолжает показывать последнюю загруженную версию.

- В разделе «Реплики» можно искать по тексту и номеру. Для выбранного актёра можно ограничить субтитры на видео и включить предыдущую реплику для вступления.

- Browse SRT and ASS cues in the panel, filter by actor and jump to the cue in the current multitrack session. Navigation follows adjusted subtitle timing and is guarded during playback and recording.
- Раздел «Реплики» показывает текст и таймкоды. Можно выбрать актёра, перейти по клику или листать его реплики кнопками.

## 0.13.2 — 2026-11-12 (stable)

- Open subtitle/video and FFmpeg file dialogs with an explicit Audition window owner, preventing them from appearing behind the editor. Keep dialogs separate from the renderer and reject duplicate opening requests.
- Add an audio-track selector to video import, showing language, title, codec and channel layout. Prepare multi-audio sources with only the chosen track so Audition cannot silently substitute the first track; cache each selection separately.
- Добавлен выбор аудиодорожки при импорте видео. Выбранный звук загружается в мультитрек; видео не перекодируется, исходный файл сохраняется.
- Fix an omitted timing repair for 29.97 fps MKV sources whose initial decode timestamps are synthesized as -67/-34 ms. Keep the half-tick check for every presentation timestamp and all subsequent decode timestamps; allow one input tick only for the initial decode preroll.
- Preserve compressed video and decoded audio. Use a new cache generation so affected copies are rebuilt without removing files referenced by existing sessions.
- Исправлен пропуск нормализации тайминга у видео 29,97 кадра/с с округлёнными начальными DTS. Проверено на The Good Daughter после 25:13; изображение не перекодируется.

## 0.13.1 — 2026-11-11 (stable)

- Fix black playback after approximately 12:36 in compatible MOV copies with millisecond-rounded video timestamps. Inspect every video packet and restore an exact constant cadence only when all decode and presentation timestamps agree, including a rounded negative initial DTS.
- Preserve compressed video, PCM audio, frame order and audio/video alignment; leave genuine variable frame rates and discontinuities unchanged. Support both older and current FFmpeg setts behavior.
- Use a new cache generation without removing copies referenced by existing sessions. Existing sessions need their old video reference replaced with a newly prepared copy.
- Исправлен чёрный экран при воспроизведении совместимых MOV-копий: точные временные метки кадров восстанавливаются без перекодирования изображения. Проверено в Audition на 2-й и 10-й сериях Alicia’s Law после 12:36.

## 0.13.0 — 2026-11-09 (stable)

- Add a remembered option in video import to prepare unsupported audio as PCM 24-bit in a MOV copy, without re-encoding video or forcing stereo.
- Handle E-AC-3/AC-3, DTS, TrueHD/MLP, Opus and Vorbis before insertion; retry other codecs only on a native pre-insertion audio failure.
- Reuse compatible copies, preserve the source, cancel safely on session changes, and retain embedded subtitle extraction from the original file.
- В привычном окне импорта видео добавлено автоматическое преобразование несовместимого звука. Исходный файл и видеопоток сохраняются; число каналов не меняется.

## 0.12.2 — 2026-11-03 (stable)

- Add the optional **Разделять актёров через «+»** setting in **Актёры и цвета**. Compound ASS actors become individual entries for colors and marker selection; the setting is remembered and off by default.
- Reuse individual actor profiles without rewriting the ASS. A shared cue can be included for any participant; selecting several participants produces one marker per source cue, including CSV.
- Honor a leading `[ACTOR]` label matching a participant, including labels after ASS override tags. Separately labeled cues with the same compound actor field are colored and filtered for their named speaker. Truly shared cues retain collective behavior and the first enabled member color.
- Preserve original compound profiles when the option is disabled. Send and replay the setting to the renderer on reconnection.
- Fix actor-group and marker-engine startup in CEP mixed Node/browser contexts. Register an early drop guard so a dropped subtitle cannot replace the panel with a text document.
- Add regression tests for compound filters, per-cue coloring, reconnect state and mixed-context startup.

### По-русски

- Составные актёры вроде `БРЕЙН + РЫБА + САНЯ` опционально распределяются по отдельным участникам. Цвета запоминаются, общая реплика не дублируется в метках и CSV.
- Если текст начинается с `[ФИЛЯ]` или `[ДАНЯ]`, цвет и отбор определяются по конкретному участнику, даже когда поле актёра у строк одинаковое — `ФИЛЯ + ДАНЯ`.
- Исправлены запуск панели и drag-and-drop после добавления составных актёров. ASS больше не открывается в панели как исходный текст.
- Опция находится в «Актёры и цвета», выключена по умолчанию и запоминается. Исходный файл субтитров не меняется.

The unreleased local 0.12.0 / 0.12.1 changes are included in this stable release.

## 0.11.1 — 2026-11-03 (stable)

- Replace the native multiple-selection actor list with checkboxes to prevent scroll jumps when selecting actors.
- Update remembered actor colors in place instead of rebuilding the list on every toggle; retain scroll when the list changes.
- Remove the ellipsis and persistence footnote from the marker dialog.
- Исправлены скачки прокрутки при выборе актёров; троеточие и сноска в окне меток удалены.

## 0.11.0 — 2026-10-30 (stable)

### Interface

- Compact Audition-style panel: file and marker actions stay at the top; appearance, actor colors and stereo audio have separate sections.
- Keep all marker preferences in one dialog, with secondary naming and CSV options in expandable sections. Dialog actions stay visible while settings scroll.
- Compact video import and activation dialogs; consistent spacing, labels and buttons. Open/closed sections are remembered.

### Embedded subtitles and video

- Drop a video into the panel to choose an embedded subtitle track by language, title and format.
- Preserve ASS styling and actors; convert other supported text tracks to SRT. Bitmap subtitles require OCR.
- Optionally insert Video Reference and audio at the start of the first empty audio track in an active multitrack session. Wait for insertion before offering markers.
- Reuse installed FFmpeg (including Subtitle Edit) or select ffmpeg.exe once. Cache extracted tracks without changing or re-encoding the video. FFmpeg is not bundled.
- Use Audition's native file dialog to avoid CEP restarts when typing paths; retain choices across helper reconnection. Cancel stale requests when the session changes.

### Multichannel audio

- One-click native Audition downmix to stereo WAV and relink the selected full audio clip without moving it or re-encoding video.
- Opt-in automatic downmix for multichannel video audio, including clips still loading. Mono and stereo are skipped.
- Restore the original source until Audition restarts; native API relinking is not a separate Undo step.
- Preserve original media and source metadata, avoid overwriting output, and reject unknown layouts, trimmed/stretched clips, playback and changed-session conflicts.

### По-русски

- Компактный интерфейс в стиле Audition: файл и метки сверху, отдельные разделы отображения, актёров и звука. Все настройки меток — в одном окне; блоки запоминают положение, кнопки доступны при прокрутке.
- Выбор встроенных субтитров из видео; ASS сохраняет оформление и актёров. По желанию видео и звук добавляются в начало свободной первой дорожки мультитрека. Для извлечения нужен отдельно установленный FFmpeg.
- Ручное и автоматическое сведение многоканального аудио в стерео средствами Audition. Моно и стерео пропускаются; исходники сохраняются, созданный WAV нужно переносить вместе с сессией.
- Исправлено открытие файлов через диалог Audition и восстановление выбора после переподключения панели.

The unreleased local 0.9.x and 0.10.0 changes are included in this stable release.

## 0.8.0 — 2026-10-28 (stable)

- Add editable HEX color fields for actors and scope CEP keyboard shortcuts to focused editors so Audition does not steal typing or clipboard commands.
- Restore marker catalogs on repeated subtitle loads even when timing overrides have not changed.
- Optionally link newly imported range markers to subtitle cues; marker moves and boundary edits update preview timing.
- Store timing edits per saved session without rewriting subtitle files; support session and source-audio markers.
- Keep stable link IDs in marker descriptions; skip missing or ambiguous marker copies and isolate late replies across sessions.
- Select actors with individual clicks without Ctrl and compact the marker-dialog heading.
- Move the license button beside playback status, with owner and expiry available in its tooltip and dialog.

## 0.7.2 — 2026-10-28 (stable)

- Replace the app icon with the minimal blue subtitle mark on a white rounded tile.
- Apply the icon to the renderer, installer, uninstaller, Start menu entries, CEP panel and license issuer.
- Generate matching SVG, PNG and multi-resolution ICO assets from one shared geometry.
- Redesign English and Russian READMEs with download links, feature overview, setup guide and current limitations.

## 0.7.1 — 2026-10-28 (stable)

- Add independent session/source-audio destination and point/range options, with an explicit audio-clip picker.
- Convert session positions to source marker times, skip outside cues, and refuse changed or trimmed/stretched clips.
- Collapse the persistence explanation under a centered ellipsis, closed by default.
- Reduce action-area spacing without reducing the ellipsis size; keep status and buttons visible on small panels.

## 0.7.0 — included in 0.7.1

- Add a session/source-audio destination selector and an explicit audio-clip picker to the shared marker dialog.
- Support point and range source markers, convert session times to source sample rates, skip cues outside the clip and intersect ranges with its bounds.
- Bind imports to the exact clip/source/timing snapshot and refuse changed, trimmed or stretched clips.
- Explain source-marker persistence for embedded video audio; never overwrite media automatically.

## 0.6.2 — 2026-10-27 (stable)

- Replace the inline marker section with a button opening one shared manual/automatic import dialog, with all filters, marker options and CSV export.
- Use compact Audition-style rounded buttons, blue primary actions, a scrolling settings area and persistent action footer.
- Close the dialog automatically after successful import; keep errors and deferred imports visible.
- Hide activation until license verification completes; remember the actor section expanded/collapsed state.
- Keep the reminder to add video to the multitrack session before importing markers.

## 0.6.1 — included in 0.6.2

- Apply compact rounded Audition-style outline buttons across the panel and dialogs; use blue for primary activation/import actions and muted outlines for disabled controls.
- Adapt button contrast to the host light/dark theme and package the shared stylesheet in the installer.

## 0.6.0 — included in 0.6.2

- Replace the inline marker section with a single button opening one shared manual/automatic import dialog.
- Keep actor selection, range markers, names, descriptions, numbering and CSV options in readable groups; show the filtered cue count and import progress.
- Use a scrolling settings area and persistent action footer for narrow/short Audition panels.

## 0.5.2 — included in 0.6.2

- Add a small italic reminder in the marker import prompt and marker settings to add video to the multitrack session before importing markers.

- Collapse actor colors by default and remember whether the section was expanded or collapsed between panel/Audition launches.

## 0.5.1 — included in 0.6.2

- Keep the activation dialog hidden while the saved license is being checked. Show it only after a missing or invalid license is confirmed; active licenses open the panel without a dialog flash.

## 0.5.0 — 2026-10-27 (stable)

- Offline named perpetual licenses with RSA-3072/SHA-256 signatures.
- Activation dialog before subtitle loading, rendering and marker use; activation is remembered.
- Owner-only license issuer and password-encrypted signing-key backup; never included in the installer.
- Includes 0.4.5–0.4.7 panel improvements: marker import prompt toggle, remembered actor profiles, and removal of the background button.


## 0.4.7 — 2026-10-27 (included in 0.5.0)

- Add a remembered actor list with persistent display names, colors, enabled state and per-actor forget actions, including actors absent from the current file.
- Match remembered color profiles across files without case or redundant whitespace differences; migrate existing saved palettes and keep current-file and saved-list controls synchronized.

## 0.4.6 — 2026-10-27 (included in 0.5.0)

- Remove the background button, panel-hiding command and temporary tray icon. The extension uses normal Audition workspace docking.
- Preserve normal panel/host shutdown behavior and update installer guidance.

## 0.4.5 — 2026-10-27 (included in 0.5.0)

- Move the marker import question toggle out of the collapsed marker settings into the main panel, next to subtitle loading.
- Label it «Предлагать импорт маркеров при открытии субтитров». Keep it off by default and remember the user’s choice. With the toggle off, subtitles open without a marker question or marker creation.

## 0.4.4 — 2026-10-27 (stable)

- Add a remembered 50–200% subtitle size control with a 100% reset, applied immediately on paused frames and fullscreen preview.
- Remember a separate subtitle file per saved Audition session. New sessions start empty; switching sessions clears the previous subtitle and marker catalog. Unsaved selections stay in memory only.
- Replace unattended marker import with a question on explicit subtitle open/drop: Yes imports all cues, No returns to settings, and By actor imports only selected actors. Restoring sessions or editing settings never starts an import.
- Remove selected-row filtering from the panel. Keep all-cue and actor filters, point/range markers, names/descriptions, renumbering and CSV export.
- Render SRT with bold white text, a black outline and a translucent background box.
- Lower bottom dialogue by 20 pixels at 1080p while keeping safe padding and preserving top/positioned ASS captions.
- Keep source subtitle files and marker timings unchanged by display controls.
- When upgrading from 0.4.0, select the subtitle file once per session: the old global preference cannot be safely assigned to a session.

## 0.4.0 — 2026-10-27 (stable)

- Add optional automatic subtitle import into Audition multitrack session markers.
- Support all cues, selected actors or rows, point/range markers, text names/descriptions and filtered numbering such as «Маркер 1 (25)».
- Remember marker options and actor selection across sessions.
- Preserve exact SRT millisecond timing and apply the preview offset consistently.
- Skip exact duplicates; leave existing markers untouched. Wait for transport to stop and validate the active session between batches.
- Export compatible UTF-8 Audition CSV without overwriting earlier exports.
- Verify direct session marker creation and duplicate skipping in installed Audition 2026.

## 0.3.4 — 2026-10-27 (stable)

- Replace missing-subtitle modal dialogs with a red filename and «файл не найден» inline message.
- Clear the warning after opening a valid file; ignore stale load-result messages.
- Report other subtitle loading errors inline and clear stale rendered subtitles after a failed load.

## 0.3.3 — 2026-10-27 (stable)

- Release the 0.3.2 feature set as stable, with matching installer and documentation versions.
- Keep Audition-style UI, remembered actor colors, temporary panel hiding and Audition-bound renderer lifetime.
- No functional changes from the validated 0.3.2 preview.

## 0.3.2 — 2026-10-27 (preview)

- Restore «В фон» as a panel-hiding action, keeping synchronization active.
- Show a temporary restore icon only while hidden; host/panel shutdown still disposes it.
- Restyle the compact panel to match Adobe Audition, including host-theme colors.
- Simplify the panel into file loading, visibility, timing offset and actor colors.
- Add clickable actor labels, compact status and clear saved-color controls.
- Keep the strict Audition-owned process lifetime introduced in 0.3.1.

## 0.3.1 — 2026-10-27 (preview)

- Make DecocoSubs extension-only: remove the tray, standalone launcher and background action.
- Verify CEP process ancestry and bind the renderer to its owning Audition process.
- Shut down on host exit, panel close, pipe disconnect or missing heartbeat.
- Gate helper startup on a successful live Audition script call.
- Remove obsolete desktop shortcuts and launcher during upgrade; keep actor settings.
- Add process ownership, termination and reconnect regression checks.

## 0.3.0 — 2026-10-26 (preview)

- Rename the application, Audition menu, tray and executable branding to **DecocoSubs**.
- Add a custom multi-resolution icon and per-user Windows setup/uninstaller.
- Add a launcher with Audition detection, connection status and SRT/ASS drag and drop.
- Persist actor colors and selections outside CEP caches; migrate prototype settings.
- Preserve disabled actors' palette entries and replay selected colors across sessions.
- Add a floating-panel background action and tray restoration.
- Pin native dependencies and package third-party license notices.

## Prototype 0.1–0.2

- libass rendering over Audition Video and full-screen mirror targets.
- SRT conversion, ASS actors, sample-clock bridge, reconnect and duplicate-load fixes.
