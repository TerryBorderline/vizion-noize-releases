# Vizion Noize: Downloads

**Pink noise mix balancing for FL Studio.** Play pink noise, solo each track in turn, and set it so it's *just audible* over the noise. Vizion Noize does the soloing, stepping and level setting from one window, so you never click through FL's mixer.

## ⬇️ Download

**[Get the latest version →](https://github.com/TerryBorderline/vizion-noize-releases/releases/latest)**

| System | File |
|---|---|
| Windows 10 / 11 (64-bit) | `VizionNoize-Setup-x.y.z.exe` |
| macOS 12+ (Apple Silicon + Intel) | `VizionNoize-macOS-x.y.z.zip` |

Plugin format: **VST3**.

## Install

### Windows
1. Run `VizionNoize-Setup-x.y.z.exe`.
   The installer isn't code-signed yet, so Windows may say *"Windows protected your PC"*. Click **More info → Run anyway**.
2. In FL Studio: **Options → Manage plugins → Find more plugins**.

The plugins go into `C:\Program Files\Common Files\VST3`. To remove them, uninstall **Vizion Noize** from Windows *Apps & features*.

### macOS
1. Unzip, then copy both `.vst3` bundles into `~/Library/Audio/Plug-Ins/VST3`.
2. The build isn't notarized by Apple yet. Open Terminal and run:
   ```
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"Vizion Noize Hub.vst3" ~/Library/Audio/Plug-Ins/VST3/"Vizion Noize Node.vst3"
   ```
3. In FL Studio: **Options → Manage plugins → Find more plugins**.

## Quick start
1. Put **Vizion Noize Hub** in the **last slot of the Master** track.
2. Put **Vizion Noize Node** in the **last slot of every track** you want to balance. Set *Type* to **Bus** for buses and **Return** for reverb/delay returns, so they keep playing during solo.
3. Loop the chorus, press **PINK NOISE** in the Hub, then **Next >** (or the Right arrow).
4. Bring the soloed track up until it's **just audible over the noise** (Up / Down arrows, Shift for fine steps), then press **Next >** again.
5. After the last track you're back to the full mix. Turn the noise off. Done.

| Key | Does |
|---|---|
| Right / Left | next / previous track |
| Up / Down | soloed track +/- 0.5 dB (Shift: 0.1 dB) |
| N | pink noise on/off |
| Esc | back to the full mix |

**MIDI:** in FL Studio, link a pad to the Hub's **Next Track** parameter ("Link to controller") to step through tracks hands-free.
