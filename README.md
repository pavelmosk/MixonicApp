<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a>
</p>

[![Mixonic — Virtual DJ for Windows. Watch the 30-second demo.](./assets/mixonic-en.jpg)](https://mixonic.app/media/mixonicdemo.mp4)

<p align="center">
  <a href="https://mixonic.app/downloads/Mixonic-Windows-x64.zip"><img src="./assets/download-en.png" width="192" alt="Download Mixonic for Windows (ZIP)"></a>&nbsp;
  <a href="https://mixonic.app/media/mixonicdemo.mp4"><img src="./assets/demo-en.png" width="127" alt="Watch the 30-second demo"></a>
</p>

<p align="center">
  Windows 10/11 x64 · Beta · ZIP 11.6 MB · <a href="https://mixonic.app/downloads/SHA256.txt">SHA-256</a>
</p>

<p align="center">
  <strong><a href="https://github.com/pavelmosk/MixonicApp/releases/download/macos-2.1.0-beta.8/Mixonic-Setup-macOS-arm64.zip">Download for Mac</a></strong> · macOS 15+ · Apple Silicon (M1+) · Public beta · 395 KB ZIP · <a href="https://github.com/pavelmosk/MixonicApp/releases/download/macos-2.1.0-beta.8/Mixonic-Setup-macOS-arm64.zip.sha256">SHA-256</a>
</p>

**Mixonic** turns your playlist into a continuous DJ set. **Auto DJ** matches tempos and blends tracks on the beat while a virtual DJ dances to your music.

## Choose your DJ

![Four virtual DJs in Mixonic — Aurora, Noir, Dandy and Jet](./assets/djs.jpg)

Press **F2** in the Windows player to pick Aurora, Noir, Dandy, Jet, Mia or Vityok Bitok. Switch DJs mid-song without interrupting the music. Press **F11** for a full-screen show.

Turn on your camera and wave. Your DJ might wave back. For an abstract light show, try [15 patterns that move to the music](https://mixonic.app/media/lights.mp4).

The camera and microphone are **optional**. You can turn each one on separately. Mixonic processes the video and audio on your PC.

## Mix your first two tracks

<p align="center">
  <a href="./assets/classic.jpg"><img src="./assets/classic.jpg" width="35%" alt="Mixonic player, equalizer and playlist"></a>
  <a href="./assets/console.jpg"><img src="./assets/console.jpg" width="62%" alt="The mixing console with two decks, waveforms and a crossfader"></a>
</p>

**Let Auto DJ mix.** Drag two songs with a steady beat into the [classic player](https://mixonic.app/media/classic.mp4). Turn on **AUTO DJ** and play the first track. Listen for the bass to shift from one track to the other as the first song ends.

**Take the controls.** Click **Пульт** to open the [two-deck console](https://mixonic.app/media/console.mp4). Load the next track on the idle deck. Use **CUE** to preview it in your headphones, press **SYNC** to line up the beats, then move the crossfader toward the second deck.

[Watch the 30-second demo](https://mixonic.app/media/mixonicdemo.mp4) to hear three tracks and two Auto DJ transitions.

## Install on Windows

You’ll need Windows 10 or 11 (64-bit), an internet connection and 4 GB of free disk space. Bring your own music files.

> **The beta installer is unsigned.** Windows may show a security warning. If the checksum doesn’t match, do not run the installer.

1. [Download the ZIP](https://mixonic.app/downloads/Mixonic-Windows-x64.zip) and compare its SHA-256 checksum with the [published value](https://mixonic.app/downloads/SHA256.txt).
2. Extract the archive and run `Mixonic-Setup.exe`. The installer downloads about 1.31 GB of video scenes, libraries, FFmpeg and recognition models. It checks each file against its SHA-256 checksum.
3. Open **Mixonic** from the Start menu and drag your music into the playlist.

[Download the ZIP from GitHub](https://github.com/pavelmosk/MixonicApp/releases/download/windows-8-beta/Mixonic-Windows-x64.zip) · [ZIP checksum](https://github.com/pavelmosk/MixonicApp/releases/download/windows-8-beta/Mixonic-Windows-x64.zip.sha256)

### What’s new in Windows build 8

The **Визуализация** (Visualization) button with a spectrum icon replaces VIS next to **Пульт** (Console). Click it or press **F2** to choose a DJ or the light show. You can also click the spectrum below the timer or open Visualization from the Mixonic tray menu.

Pick **Vityok Bitok** by clicking his card or pressing **B** in the visualization window. Press **F11** for full screen and **Esc** to return to the window.

**Already on build 7?** Mixonic downloads about 147 KB in the background on launch. To check manually, right-click the Mixonic tray icon and select **Проверить обновления** (Check for updates). Once the update is ready, select **Выход** (Exit) from the tray and reopen Mixonic.

## Install on Mac

[Mixonic 2.1 public beta 8](https://github.com/pavelmosk/MixonicApp/releases/tag/macos-2.1.0-beta.8) requires Apple Silicon (M1 or later), macOS 15 or later, internet access and 4 GB of free space. Intel Macs are unsupported. The installer, player and guide are in Russian.

1. [Download the installer](https://github.com/pavelmosk/MixonicApp/releases/download/macos-2.1.0-beta.8/Mixonic-Setup-macOS-arm64.zip) and [check the ZIP’s SHA-256](https://github.com/pavelmosk/MixonicApp/releases/download/macos-2.1.0-beta.8/Mixonic-Setup-macOS-arm64.zip.sha256). If it doesn’t match, do not launch the installer.
2. Extract the ZIP in Finder, open `Mixonic Setup.app` and click **Установить** (Install). The installer downloads about 1.01 GB from GitHub, verifies the files and installs the player with six DJs at `~/Applications/Mixonic.app`.
3. Click **Открыть Mixonic** (Open Mixonic). You can find the player in Spotlight later. Press **⌘O** to add your music and **VIS** to choose a DJ.

To upgrade from beta 2, quit Mixonic with ⌘Q and choose **Обновить** (Update) in the new installer. It keeps a backup of the old app and preserves your playlist and settings. Click **Визуализация** (Visualization) or press ⌘3 to choose a DJ or the light show. Use **Обновления** (Updates) to check for new Mac releases.

Both apps use ad hoc signatures without Apple notarization. macOS may display a warning on first launch. The ZIP includes the guide `Первый запуск Mixonic.html`.

[Third-party components in the Mac build](./THIRD-PARTY-NOTICES.md)

## Feedback

This repository is for guides, bug reports and feature requests. Mixonic is closed source.

To report a problem, open an issue with your Windows or macOS version, the steps you took and what happened. For a rough transition, include the track lengths and the time you heard it. Please leave out audio files and personal information.

[Mixonic website](https://mixonic.app/) · [Русская версия](./README.ru.md)
