**English** | [日本語](README.ja.md)

# Zoyacdeck

A small button panel for Windows — a software stream deck you can keep anywhere on screen.
Open programs and websites, control music, mute your mic, switch audio devices, record the screen and more, with one click.

English · 한국어 · 日本語

## Download

Get `Zoyacdeck-<version>.zip` from **[the latest release](https://github.com/koishilab514/zoyacdeck/releases/latest)**, unzip it and run `Zoyacdeck.exe`. No installation needed.

- Windows 10 / 11 (64-bit)
- If Windows shows "Windows protected your PC" on first launch, click **More info → Run anyway**. It appears because this is an unsigned personal project.
- Virus scan: **[VirusTotal report for v1.0.5](https://www.virustotal.com/gui/file/b92630e11feff453e26f94568b91d87dab7f6b09152d261321c1b8b1f3cae65f)** as an example. Microsoft Defender, Kaspersky, Norton, Avast, Bitdefender and other major antivirus products report it clean. A few lesser-known engines flag it, which is common for small unsigned programs. To check the version you downloaded, upload the zip or exe to [virustotal.com](https://www.virustotal.com/).

## What it does

- **Open**: programs, folders, installed apps and websites. Drag desktop shortcuts or a browser address onto an empty slot.
- **Music**: previous / play-pause / next, plus a media bar with the track name and volume.
- **Sound**: output device and per-program volume panel, one-click device switching, mute a single program, mute your mic.
- **Record**: record the whole monitor, an area or a window, with just that program's sound if you like. GPU encoding keeps games smooth.
- **Capture**: area or window screenshots, saved as PNG and copied to the clipboard.
- **Shortcuts**: a button that presses a keyboard shortcut (Ctrl+S, Ctrl+Z, F5 and so on) in the window you're using. Handy for editing and document programs.
- **Widgets**: clocks, date, CPU / GPU / RAM usage, wireless device battery, Caps Lock and input language indicators, timer and stopwatch, scheduled PC shutdown, a memo calendar and monitor brightness.
- **Video**: play your own video files in a tile, on repeat.
- **Customize**: 6 color themes, your own pictures or animated GIFs on buttons, a background picture, up to 3 pages.
- **Button styles** let you customize individual buttons or the entire panel with skins, motion, sounds and PNG/GIF stickers. Save designs as themes.
- **File basket** collects files from multiple folders for copying or moving.

## Good to know

- Zoyacdeck presses keys in other programs only when you click a Shortcut button you added.
- The panel shows over windowed and borderless-fullscreen programs, not exclusive fullscreen.
- Recording needs the free tool ffmpeg. Settings > Record > "Get ffmpeg" downloads it from the official source.
- Language: follows your Windows language. Change it in Settings > General > Language.
- To quit: right-click the tray icon (four teal squares) in the bottom-right of the taskbar → Exit.
- Zoyacdeck checks for new versions once a day and updates with one click.
- See `README.txt` in the zip for full instructions.

## Support

Zoyacdeck is free. If it helps you, you can buy me a coffee ☕

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/koishi514)

## Contact

- Made by koishi514
- Questions and bug reports: [Issues](https://github.com/koishilab514/zoyacdeck/issues) or koishilab514@naver.com

## Copyright

Copyright © 2026 koishi514. All rights reserved.  
Zoyacdeck is free to use. Do not copy, modify, redistribute or sell it, or decompile it to reuse its code, without permission.

## Changelog

### 2.3.3 (2027-01-02)

- **Turn off button slots** you don't use: right-click a slot and choose **Turn off this slot**. Its background and + sign disappear, and only the panel background shows. The button is kept as it was. To bring it back, right-click the same spot or go to Settings → **Panel** → **Manage active buttons**.
- **Fixed**: with the **Matte black** app color, it was hard to tell whether a switch in Settings was on or off. Switches now fill in brightly when on and look hollow when off.
- **Highlight recording**: you can now pick a game **before it's open**. The list shows apps open now and **games you played recently**, or you can type an .exe name. Games with a separate lobby, such as League of Legends, start recording when the match window appears. Change it from right-click on the button or in Settings under **Record**.
- **Highlight recording**: after a game closes, you can still save its last moments for **3 minutes**. The button shows the time left.
- **Fixed**: highlight recording could pick a small helper window instead of the game itself.

### 2.3.2 (2027-01-01)

- **Output device buttons** now mark the device in use with a **short line** and a brighter icon instead of a music note. Buttons that cycle through several devices show the current device's icon, without a line.
- Each music card can now show or hide its **playback progress bar**. When it's off, the visualizer grows to fill the space. Change it in the button editor. The media bar stays the same.
- **Fixed**: the number that tells similar devices apart could stick out of small buttons or downloaded themes, or cover the button name.
- **Fixed**: with a downloaded preset, the top of Settings could show **Above the Clouds**. It now shows that preset's name, and the official downloads tab marks it **In use**.
- **Digital clock**: you can now hide the **backing and border** behind the clock in the common area, even on light backgrounds. Change **Clock backing** in the common area window or in theme parts.
- **Timer, stopwatch and CPU·GPU·RAM**: you can now show just the numbers, without the ring or bars. Change it in theme parts under **Clock, timer and status**.
- Fixed text and icons being hard to see in the button editor **preview** when the theme and app colors differ in brightness.
- Fixed the **preview** for applying a whole official preset. It now matches what you get on the panel.
- Support for new official presets that use these features (format 6). You need this version to download upcoming format 6 presets.

### 2.3.1 (2026-12-31)

- **Button transparency**: set it from 0 to 100% for the whole panel in **Style all buttons**, or for one button in **Style this button**. **Original value** goes back to the skin's own setting.
- The skin list in both windows now also shows **buttons from other themes** and **from presets you downloaded**.
- Button icons, page numbers and timers are now centered properly.
- Rounded frame corners look smoother, without jagged edges.
- Support for an **outside media bar** that sits below the panel as a separate piece. It appears with official presets that use it. If Button size is set to **Custom**, drag the bottom edge of the media bar to resize the buttons.
- **Info widgets** such as clocks, weather and hardware usage can have their own shape and spacing when an official preset includes them.
- Support for new official presets that use these features (format 5). You need this version to download upcoming format 5 presets.

### 2.3.0 (2026-12-31)

- The recommended presets window has a new **Official downloads** tab. Pick only the new presets you want and download them separately. Cherry Blossom Day, Graphite, Starfall and Above the Clouds stay built in.
- The first downloadable preset will be **Quiet Aquarium**. It isn't included in the app. It will appear in this tab once it's released, and you can download it then.
- Downloading a preset doesn't change your panel. **Apply the design only** keeps your buttons, their places, shortcuts, program paths, timers and alarms. **Apply everything** also replaces buttons and layout, and asks you first.
- Downloaded presets work offline. You can update them when a new version comes out, or delete and download them again.
- Use the background, buttons, media bar and decorations of a downloaded preset in other themes. Pick them one by one in **Theme parts**.
- **The common area is remembered separately for each downloaded preset.** A clock or picture you added is still there when you come back to that preset.
- **Moving backgrounds**: creatures, bubbles and sunlight can move behind your buttons. To keep them still, turn on **Turn off background motion** in Settings → Style. Motion also stops while the panel is hidden.
- **Drag the left or right edge of the panel** to change the number of columns (5–10). The six-dot handle on the right is gone.
- A **wider media bar** has a seek bar and 10-second skip buttons together. Official presets can also set their own panel margins and media bar position.
- New click effect **Bubbles** and new sound **Bubbles · Two pops**.
- The sound "Glass · Chime" is now the clearer **Glass · Touch**. If you were using it, you hear the new sound without changing anything.
- Fixed: previews with Keep my buttons turned on showed solid buttons over presets that have their own background picture.
- Other small fixes and stability improvements.

### 2.2.4 (2026-12-30)

- New button **Caps Lock indicator** (Tools): shows at a glance whether Caps Lock is on, handy if your keyboard has no Caps Lock light. Pressing it does nothing.
- New button **Input language indicator** (Tools): shows the input language of the window you're using, including whether a Korean, Japanese or Chinese input method is on. For programs running as administrator, only the language is shown.
- The Wireless battery button editor now has **Get HaloBattery**. It opens the official download page in your browser, with setup steps below it.
- Fixed: right after you turned off always on top, the panel could stay in front of the window you were using.
- Fixed: the panel could stay in front of programs running as administrator, such as Task Manager.
- Fixed: in **Cherry Blossom Day** and **Graphite**, the volume mixer button showed a speaker icon. It now shows sliders, like in the other themes.

### 2.2.3 (2026-12-28)

- Two new presets, **Cherry Blossom Day** and **Graphite**. Their media bars show the playback position, and you can drag it to seek when the player supports it.
- When you choose a recommended preset, you can now **keep your buttons and change only the look**. This is on by default. Turn it off to replace the buttons too, as before.
- **Theme parts**: mix the background, outer frame, media bar, volume track and knob, music cover, decorations, platform and spirit of the official themes one by one. Open it in Settings → Style → Open theme parts. Only the preview changes until you press Apply, and your buttons stay where they are.
- **12 photo frames** for pictures and GIFs in the common area. Choose Image / GIF in the common area window, then Photo frame. You can zoom and move the photo inside its frame.
- A **digital clock** for the common area. It works with every theme.
- New app color **Matte black**, and new button skins **Hanji** and **Graphite**.
- Themes that use the new skins, the digital clock or a photo frame open only in 2.2.3 or later.
- New option in Settings → General: **Double-click the tray icon to open Settings**. Turn it off if you don't want a double-click to open Settings. It is on by default.

### 2.2.2 (2026-12-28)

- New button **Wireless battery** (Tools): shows how much battery your wireless mouse, keyboard or headset has left. It turns red at 20% or less and shows a bolt while charging. See several devices in one slot, or pick one to show it larger.
- Some wireless mice are read directly. For other devices, run the free app [HaloBattery](https://github.com/HeyOkay/HaloBattery) (2.0 or newer) and turn on **Status file for other apps** in its **Settings > Advanced**.

### 2.2.1 (2026-12-27)

- **Program volume is remembered for each output device**: set it once on your earphones, headset and speakers, and each one keeps its own level when you switch back.
- **Fixed**: after switching output devices and back, a program's volume could show as 100, and changing it on one device also changed it on the others.
- The **Sound panel** is now called **Volume mixer** everywhere.

### 2.2.0 (2026-12-25)

- **Redesigned Settings and button editor**: Settings are grouped into clear boxes, with a new **Themes** menu for presets, your themes and backups. In the button editor, pick a type by its picture and watch the preview as you make changes.
- **The smaller windows match the new design too**: My themes, button styles, the image editor, the file basket, clipboard history, sound, the calendar and confirmation messages now look like the settings window.
- **Recommended presets window**: compare all five presets side by side with a large preview, and choose whether to keep your app color before applying.
- **Open folders inside the deck**: turn on **Open inside the deck** when editing a Folder button. The folder opens in a small window that matches your deck theme, as icons or as a list, sorted by name or newest first.
- **Folder window background**: put your own picture or a screen capture behind folder windows in **Settings → Style → Folder window background**.
- **Windows remember where you put them**: Settings, the button editor, themes, sound, calendar and other deck windows reopen where you last dragged them, even after a restart. Reset them in **Settings → General → Window positions**.
- **Deck windows stay with the panel**: windows you open from the deck now move in front of or behind other programs together with the panel.
- **Fixed**: some program and folder icons had oddly colored edges.
- **Fixed**: button icons looked jagged in the Above the Clouds preset.
- **Fixed**: the clipboard history, button style, theme and other windows had white fields and scroll bars that ignored your app color. Text on disabled buttons is easier to read too.

### 2.1.1 (2026-12-24)

- **New GIF maker**: cut out just the part you want from a recording, a highlight or any video file, and save it as a GIF or a short MP4. Choose the size, smoothness and speed, or let it stay under 10 MB automatically. You can also cover names or chat with a mosaic, and save any frame as a full-size PNG.
- **Fixed**: the **Video** button couldn't play files when the file or folder name had non-English characters.
- **Mosaic and stickers in the Image editor**: drag over a name to hide it, or add built-in stickers and your own pictures, then resize and rotate them.
- **Highlight recording is easier to turn off**: hold the button for about a second, or use the new switch in **Settings → Record**.
- **A sound plays when a highlight is saved.** Turn it off with **Play a sound when saved** in **Settings → Record**.
- **Save folder in the button editor**: open or change it right where you edit Record, Highlight recording and Screen capture buttons.

### 2.1.0 (2026-12-24)

- **Two new presets, Starfall and Above the Clouds**: a purple night sky and a bright blue sky, each with its own frame, decorations and media bar. An animated star or cloud spirit sits beside your buttons. Choose them in **Settings → Style → Recommended presets**. Applying a preset replaces your panel after an automatic backup.
- **Make them yours**: in **Settings → Style → Common area settings…**, swap the spirit for your own picture or GIF, move the space to the right, or hide and move the decorations. Each preset remembers its own changes, and your regular common area stays as it is.
- **Night glass**: a new dark see-through skin in **Style all buttons** and **Style this button**. The original Glass is unchanged.
- **Ring gauge for timers**: edit a timer button and set **Timer display** to **Ring gauge**. The ring shrinks with the time left, and you can pick from five colors.
- The three earlier presets and your current panel look the same after updating.
- Themes and presets that use the new presets or Night glass open only in 2.1.0 or later.

### 2.0.1 (2026-12-23)

- **Common area**: an empty space beside your buttons that every page shares. Put a picture or an animated GIF there, and it keeps playing while you switch pages. Turn it on in **Settings → Style → Common area settings…**. Choose left or right and a width from 90 to 220 px. Your buttons stay the same and the panel gets wider. It is off until you turn it on, so updating alone changes nothing.
- **Decorations**: press **Edit decorations** in the common area window to place several PNG, JPG or GIF pictures in front of or behind the main picture. Drag them or use the arrow keys, change the order, size and opacity, pause a GIF, or press **Duplicate** to copy one with its settings. Nothing changes on the panel until you press **Apply**.
- **White glass**: a new bright skin in **Style all buttons** and **Style this button**, with navy icons and its own soft hover and press effects.
- **Themes carry the common area**: themes, full presets and backups now include it. Files without common area information leave your current one as it is. The three recommended presets keep it too.
- **Keep your app color**: the window that opens before you apply Forest, Starry Night or Café has **Keep current app color**. It is on by default. Turn it off to use the color that comes with the preset.
- **See what you share**: the **Save theme** window lists the pictures and sounds that go into the file. Hidden common area pictures are left out unless you add them. Photo locations and the author or album tags in sounds are removed. Themes you saved with an older version still have those details, so save them again before sharing. Check recordings and pictures yourself for anything private.
- **Damaged files are refused**: a theme with missing or altered pictures is not applied, and your panel stays as it was.
- **Small screens and high display scaling**: the theme, file basket and picture editing windows now fit the screen, scroll when needed and always show their buttons.
- Themes that use the common area open only in 2.0.0 or later.

### 1.7.0 (2026-12-20)

- Add **Windows → Image editor** to crop, rotate, flip or resize a picture. Drop a file on the button or right-click it and choose **Open clipboard image**. Copy the result or save it as PNG, JPG or BMP.
- Adjust button pictures, stickers, calendar backgrounds and mini icons before placing them. **Apply** saves a separate copy. Animated GIFs skip this step to preserve motion.
- In **Style this button**, preview the actual icon on each skin. Use **Icon color…** to set the built-in icon and text color or **Auto** for contrast. The sound panel button now shows three sliders and the name **Volume mixer**.
- Give pages short names in **Settings → Panel → Page names**. In **Settings → Style → Panel background picture**, choose **Set background for this page** to adjust its picture independently, even on pages of the same width. Choose **Use shared background** to go back.
- Full presets now restore page names, individual layouts and page backgrounds. Save a fresh preset with this version to include pictures on wider pages when saving from a narrower one.
- Keyboard and mouse settings have distinct icons. Choose **Keyboard (repeat rate)** to open Windows keyboard properties.

- **Different size on each page**: in Settings → Panel, give each page its own number of columns and rows. The panel resizes when you switch pages.
- The style from **Style all buttons** now also applies to the page, hide and update boxes at the right edge, including click and hover sounds. Turn off **Also style the page, hide and update boxes** to keep the original look.
- Audio device buttons: the device in use shows a music note and the others are dimmed. When a button switches to one device, you can pick its icon (speakers, earphones, headset, monitor), and buttons with the same icon are numbered 1, 2 …
- The music visualizer reacts only to the program playing music, so game and notification sounds don't move it. Choose **All sounds** under **Sound to react to** for the old behavior.
- Visualizer bars scale to the music, so loud songs reach near the top.
- Visualizer buttons: Waveform and Dots are replaced by **LED** (rainbow segmented bars) and **Circle** (the album cover pulses with the bass, surrounded by three rainbow rings). The media bar keeps plain bars.
- **Rename output devices**: in Settings → Sound, type a new name next to a device and press **Rename** or Enter. It changes the name in Windows, so other programs show it too.

### 1.6.0 (2026-12-18)

- Open **Tools → Weather** to search 916 stations in Japan and 737 in South Korea by place name or station number. Japanese stations also support kana and English names.
- In Japan, the button and background use [JMA AMeDAS observations](https://www.jma.go.jp/bosai/amedas/). When a station reports only temperature, the icon and effects summarize the [regional forecast for the day](https://www.jma.go.jp/bosai/forecast/). Press the button to read the original forecast and its issue time.
- Weather now supports Japan and South Korea only. Your station stays on your PC. If you selected one of the 12 discontinued cities, weather turns off until you choose a supported location.
- If no conditions or forecast are available, the button shows only the measured temperature. If the temperature is missing, it shows **Unavailable**.

### 1.5.0 (2026-12-17)

- Choose **Forest**, **Starry Night** or **Café** in **Settings → Style → Recommended presets**. Search settings by preset name.
- See cover art, the track title and live audio visualization together on the **Music card**.
- Use **Save panel…** and **Load preset…** to move all pages, button actions and artwork together. Keep files marked private on your Windows account.
- Applying a full preset replaces all pages after an automatic backup. Use **Restore backup…** to get your previous panel back. Updating alone keeps your layout.
- Café artwork stays aligned when you resize buttons or change display scaling. Improved translations and preset image loading on other PCs.

### 1.4.0 (2026-12-16)

- Search settings and button actions by category or keyword. The button preview and save controls stay in view while you scroll. Drag the slider handle to adjust a value.
- The media bar shows cover art when available. Choose bars, a waveform or dots in **Settings → Sound**. The visualizer stays off the background.
- Add **Media → Music visualizer** to show the default audio output in its own button. Press it to change the display style.
- **Settings → Style** adds time-of-day colors, seasonal effects and optional weather effects. Choose a city for rain and snow.
- **Tools → Weather** shows the temperature and conditions even when the background is off. Press for details and the last update time. Shared themes include visual effects but omit the city.
- Search 737 stations in South Korea by location or station number. Check the address to distinguish nearby stations.
- The Korea Meteorological Administration (KMA) provides observed temperatures. When conditions are missing, the button uses a KMA forecast for clear skies, clouds, rain, snow or mixed rain and snow. Press the button to check whether it used a forecast. Some stations show only the temperature.

### 1.3.0 (2026-12-16)

- Right-click an empty slot and choose **Windows → Clipboard shelf**. Open it and select **Start collecting** to preview and copy text and images again. Pin text, pause collection or clear the shelf. The app remembers whether collection was on.
- The shelf keeps up to 30 items (about 64 MB before encoding) across restarts, encrypted locally for your Windows account. Anyone using that account can open the shelf.
- Fixed an outline that stayed on the audio output button after switching devices. Dialogs now use the Zoyacdeck icon consistently.

### 1.2.0 (2026-12-15)

- Choose from seven **button skins** with **Style all buttons** or right-click a button and select **Style this button**. Pick colors, hover and click effects, motion intensity and speed. **Button opacity over background** also adjusts the skins.
- Try built-in sounds or select your own MP3 or WAV. Click and hover sounds start off. Use **Button effects** to mute all buttons or pause motion.
- Right-click the panel and choose **My themes · Save & share** to save backgrounds, stickers, button pictures, skins, effects, sounds and fonts in a `.zoyactheme` file. Choose original, optimized or compact images. Preview styles before applying and optionally import the layout. You can undo the last theme before closing or changing buttons.
- **Before sharing**, check pictures and custom audio. Selected MP3 and WAV files are included even when muted. Button names, commands, basket paths and notes stay private.
- Use **Edit stickers** to move, resize, rotate and layer PNGs and GIFs. Rotate panel backgrounds in 1° steps or turn them by 90° or 180°. Selecting the same picture again reuses the stored copy.
- Choose **Edit → Button label** to show or hide individual names. Larger buttons keep text and icons inside the skin.
- Add a **File basket** from the Windows menu. Drop files from different folders onto it, then drag the basket to Explorer to copy. Click to review files or confirm a move. Clearing the list leaves originals in place.

- New **time alarm** for timers. Pick a time such as 1:30 PM and the alert plays at that time. If the time has already passed, it plays tomorrow.
- Turn on **every day** to have it play at the same time each day. Press the slot on the panel to turn it on or off.
- Add one from right-click on an empty slot → Clocks & info → **Alarm at a set time**, or change a timer's type in its edit window.
- Larger **Clocks & info** slots now show larger text for clocks, dates, timers, stopwatches, time alarms and scheduled shutdowns. CPU, GPU, RAM and Codex usage numbers and bars scale up together.

### 1.1.2 (2026-12-14)

- Fixed **Update** restarting the old version (since 1.0.13). The new file was downloaded, but the old one was started again.
- When updating from 1.1.1 or earlier, the old version may start once more. If so, right-click the tray icon → Exit, then run `Zoyacdeck.exe` in the program folder yourself. Updates work normally after that.

### 1.1.1 (2026-12-14)

- Fixed **Hide in full screen** not working on a monitor whose display scale differs from the main monitor. Full-screen videos in Chrome and other apps now hide the panel and small icon on that monitor.

### 1.1.0 (2026-12-14)

- The small icon is now **Zoyako**, the Zoyacdeck mascot. When you shrink the panel to the small icon, Zoyako walks along the taskbar, hops along in the direction it's heading, sometimes sticks to the screen edge with its moss and climbs up, and naps when left alone.
- **Double-click** Zoyako to bring the panel back. Click once to pet it, or drag to pick it up and drop it. The right-click menu also has Wave and Take a nap.
- Settings > Hiding > **Small icon look** switches back to the picture (logo or your own) and sets Zoyako's size. If you already chose your own icon picture, it stays.

### 1.0.13 (2026-12-14)

- New option **Hide in full screen** (on by default): while a video or game is full screen, the panel and the small icon on that monitor go behind it, and come back when full screen ends. Turn it off from the tray menu or Settings > Always on top.
- The output device button now shows a picture for each kind of device: speakers, headphones, headset (with mic) or monitor (HDMI/DisplayPort). It reads the device type from Windows instead of guessing from the name.
- If one button switches between two devices of the same kind (two speakers, say), a small 1 or 2 in the corner shows which one is on, even with names hidden.
- New button **Codex limits** (Info): shows how much of your Codex 5-hour and weekly limits you've used, with bars. It only reads the Codex log on your PC, so no internet or sign-in is needed. Hover to see when each limit resets.
- Fixed: moving the app to another folder while it was running kept saving settings in the old folder (for example, the desktop). Settings now go to the new folder.

### 1.0.12 (2026-12-04)

- Fixed: opening a desktop shortcut from a button could make the opened app save files like settings.json on your desktop. Shortcuts now open in their "Start in" folder, or in the app's own folder.

### 1.0.11 (2026-12-01)

- New Highlight recording button (editor > Other). While it's on, it keeps the most recent moments, and pressing it saves the last 30 seconds, 1 minute or 2 minutes right away. No need to start recording beforehand.
  - Choose the highlight source from right-click: a picked app (like a game) or the whole monitor. While the picked app is closed, nothing is kept and the graphics card isn't used.
  - While highlight recording or window recording is running, Zoyacdeck's own windows (settings, menus, the panel) stay out of the video. You still see them on screen.
- New Manage startup programs button (editor > Other, or right-click > Windows). Just pick a program and it starts when the PC turns on — no need to find the startup folder.
  - Remove added programs from the same menu. Only the shortcut goes to the Recycle Bin, so you can restore it.
  - "Turn on / off" opens the Windows Settings page that lists every startup program.
- New Windows settings button. Opens a Settings page you use often (Display, Sound, Bluetooth, Windows Update …) in one press.
- Timer and stopwatch: new option "Double-click the slot to reset" in the editor. It's off by default, because a quick double press while pausing would lose the elapsed time. Right-click > "Reset timer" still works as before.

### 1.0.10 (2026-11-28)

- Added a copyright notice to the instructions (README) and to the exe's file properties. Nothing else has changed.

### 1.0.9 (2026-11-25)

- When GPU encoding isn't available, the cause is saved to "recording-test-log.txt". Attach it when you contact us so the problem can be found quickly.

### 1.0.8 (2026-11-25)

- Fixed recording not starting with "GPU encoding isn't available" on laptops with two graphics chips (e.g. NVIDIA + AMD or Intel integrated graphics). Encoding is still done by the GPU.

### 1.0.7 (2026-11-24)

- Sticky notes added: memo notes you can pin to your screen (editor > Other > Sticky note).
  - Pin them on top with the clip icon. Scroll on the top bar to change transparency.
  - 4 colors to choose from. Position, size and text are saved.
  - Click-through lets you click the window behind a note. Hold Ctrl while hovering to turn it off for a moment.
  - Empty notes are deleted when closed.
  - Each click on the button opens a new note.
- Settings, calendar memos and notes no longer get corrupted if the PC shuts down or the app is force-closed. If a file does get damaged, it is restored from a backup.
- Checks for updates more often: at startup, every hour, and when you open the tray menu or settings.

### 1.0.6 (2026-11-24)

- With "always on top" off, clicking the panel now brings it in front of other windows. The window you were using stays active. Clicking another window sends the panel back behind it.

### 1.0.5 (2026-11-23)

- Fixed recording not starting with the latest ffmpeg (9.1). Older ffmpeg still works.
- Fixed recording turning into sound only (or stopping) when an administrator prompt or the lock screen appeared. Recording now shows "Briefly paused" while the screen is hidden and picks up again afterwards, saved as one file.
- Area recording can now be done without sound (Settings > Record > Sound > "Record area selection without sound").
- Fixed the page and hide box tooltips lingering or popping up at the mouse after you moved away. They now show right above the box and disappear as soon as you leave.
- With button names hidden, the timer and scheduled shutdown tiles also hide their names while idle and show a larger icon or time. While running, the end time still shows.

### 1.0.4 (2026-11-23)

- The zip now includes a Japanese guide (README-ja.txt). Settings > About > Open README opens it when the display language is Japanese.
- New Shortcut key button (Add button > Keyboard). Click the box and press the keys, or pick a common one such as Copy, Undo, Save or Bold. Clicking the button presses that shortcut in the window you're using, which is handy for editing and document programs. Win-key shortcuts work too (tick Win). Programs running as administrator only accept it when Zoyacdeck is also run as administrator.
- The app icon (four teal squares) is now centered. It used to sit one pixel off toward the bottom right, and its edges are sharper now.

### 1.0.3 (2026-11-23)

- New video tile. Add one video file, several, or a folder from your PC, and it plays on repeat in the tile (3 wide × 2 tall by default). Sound is off at first; scroll over it to change only this tile's volume. Click to pause or resume; next and previous video are in the right-click menu. It doesn't show up in the media bar or respond to media keys, and it stays sharp even if you lower the panel opacity. It pauses when the panel is hidden or you switch pages.
- You can now pick the timer alert volume for each button (100%, 75%, 50%, 25%, 10%).
- New Rows setting: 1, 2 or 3 rows (Settings > Panel). On a 1-row panel, tall buttons show as unavailable tiles and aren't deleted. 3 rows default to the smallest button size, and you can still resize them with Custom (remembered separately). When the panel is short, the page number boxes on the right fold into 2 columns.
- Button names can be hidden so icons show larger (Settings > Panel > Button names). By default names hide on 3 rows only, and hovering shows the name.
- The name sticker (rounded background behind names) can be turned on or off (Settings > Panel). The shutdown and timer tiles now get the same sticker, and short notices like "Volume 40" shrink to fit narrow tiles.
- Video tiles can now be 5 wide × 3 tall (for 3-row panels). New videos on a 3-row panel start at 5×3.
- Timer: entering 60 seconds or more turns into minutes automatically (100 sec → 1 min 40 sec).

### 1.0.2 (2026-11-23)

- New monitor brightness button. Scroll over it to change brightness by 5%, or click it to go 30% → 60% → 100%. Change all monitors at once or pick one. External monitors need DDC/CI turned on in the monitor's menu.
- New calendar button. Click it to open a calendar where you can write a memo for each day. A red dot appears on the button when today has a memo. Add a background picture from "Background" at the top of the calendar.

### 1.0.1 (2026-11-22)

- The panel now snaps to screen edges when you drag it near them. It snaps to both sides in a corner and stays clear of the taskbar. Keep dragging to pull it away. You can turn this off in Settings > General > Position.
- Scrolling the button editor no longer changes drop-down lists (size, sound and more) or number boxes when the pointer passes over them. They change only when you click.

### 1.0.0 (2026-11-22)

- First release.
