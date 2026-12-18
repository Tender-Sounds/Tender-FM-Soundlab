# Tender FM Soundlab Instrument

A free FM instrument plug-in from [Tender Sounds](https://www.tendersounds.gr), for Windows and Mac DAWs.

Tender FM Soundlab makes and edits sounds with a six-operator FM engine modelled on a Classic FM Synth: 32
algorithms, Generate a voice with its 98 sound modes, a Bank of 64 voices, 32 performances, micro tuning and a Rhythm
builder. It plays the notes your DAW sends it, keeps everything in your DAW project and works offline.

**Current version: 1.2** · Windows 11 (64-bit, VST3) · macOS on Apple silicon (Audio Unit and VST3) ·
Free to use and share for non-commercial purposes. Not for resale.

![Tender FM Soundlab](screenshot.png)

## Download

From the [Releases](../../releases) page:

| Your computer | Download | Formats |
|---|---|---|
| Windows 11, 64-bit Intel or AMD (x64) | `Tender FM Soundlab Instrument 1.2 Windows.zip` | VST3 |
| Mac with Apple silicon (arm64) | `Tender FM Soundlab Instrument 1.2 macOS.zip` | Audio Unit and VST3 |

There is no installer: the plug-in is a folder (a "bundle"). Copy the whole folder, never a file from inside it.

## Install on Windows

1. Close your DAW and unzip the download.
2. Copy the whole `Windows 11 x64/Tender FM Soundlab.vst3` folder to `C:\Program Files\Common Files\VST3\`. Windows
   asks for permission; that is normal. To update from 1.0 or 1.1, replace the old folder.
3. Start your DAW and rescan its plug-ins (in REAPER: **Options > Preferences > Plug-ins > VST**, **Re-scan**), then
   add **Tender FM Soundlab** as a virtual instrument.

To remove it, close the DAW and delete that folder.

## Install on a Mac (Apple silicon)

1. Close your DAW. Unzip the download in **Downloads**: it makes the folder `Tender FM Soundlab`.
2. Open **Terminal**, paste this whole command at once and press Return. Type your Mac's password when it asks
   (nothing shows as you type).

   ```bash
   cd "$HOME/Downloads/Tender FM Soundlab" && \
   rm -rf "$HOME/Library/Audio/Plug-Ins/Components/Tender FM Soundlab.component" "$HOME/Library/Audio/Plug-Ins/VST3/Tender FM Soundlab.vst3" && \
   sudo rm -rf "/Library/Audio/Plug-Ins/Components/Tender FM Soundlab.component" "/Library/Audio/Plug-Ins/VST3/Tender FM Soundlab.vst3" && \
   sudo mkdir -p /Library/Audio/Plug-Ins/Components /Library/Audio/Plug-Ins/VST3 && \
   sudo cp -R "macOS Apple Silicon/Tender FM Soundlab.component" /Library/Audio/Plug-Ins/Components/ && \
   sudo cp -R "macOS Apple Silicon/Tender FM Soundlab.vst3" /Library/Audio/Plug-Ins/VST3/ && \
   sudo xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/Components/Tender FM Soundlab.component" && \
   sudo xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/VST3/Tender FM Soundlab.vst3" && \
   (killall -9 AudioComponentRegistrar 2>/dev/null || true)
   ```

3. Start your DAW. If it shows the VST3 but not the Audio Unit, restart the Mac (or log out and back in) and open the
   DAW again.

The same command installs 1.2 and updates 1.0 or 1.1. It removes any older copy from `~/Library/Audio/Plug-Ins` and
`/Library/Audio/Plug-Ins`, copies the Audio Unit and the VST3 into `/Library/Audio/Plug-Ins` (for every user of the
Mac), clears the quarantine mark macOS puts on downloads and refreshes macOS's list of Audio Units. Only the `/Library`
lines use `sudo`, and nothing is copied if a step fails. If you unzipped somewhere else, change the first line.

To remove it, close the DAW and paste:

```bash
rm -rf "$HOME/Library/Audio/Plug-Ins/Components/Tender FM Soundlab.component" "$HOME/Library/Audio/Plug-Ins/VST3/Tender FM Soundlab.vst3" && \
sudo rm -rf "/Library/Audio/Plug-Ins/Components/Tender FM Soundlab.component" "/Library/Audio/Plug-Ins/VST3/Tender FM Soundlab.vst3" && \
(killall -9 AudioComponentRegistrar 2>/dev/null || true)
```

## First use

In REAPER: **Insert > Virtual instrument on new track**, choose **Tender FM Soundlab**, arm the track with your MIDI
keyboard as its input and play. The plug-in opens with a sound already made; **Generate a voice** makes a new one. Your
DAW project keeps everything (voices, performances, tunings, My sounds): save it. Projects saved with 1.0 or 1.1 open in
1.2 with the same sounds.

## What's new in 1.2

- A tidier window: no page titles, one row of buttons on top with one **Settings** menu, the **Voice** tab in two
  columns (Recipes, Generate a voice and Nudge, Weirdness and the Sound Browser on the left; Monitoring and Quick controls
  on the right), and the tabs in one list.
- A new plug-in opens with a voice already made.
- The on-screen keyboard is shown; its keys, Bend and Mod follow your MIDI keyboard.
- Banks: right-click to Copy and Paste, drag a slot onto another to swap them.
- Sound character lists Classic I, Classic II and Smooth, in the window and for the DAW (Classic II stays the default).
- A short Help, smoother scrolling and quicker tabs.
- On a Mac, one Terminal command installs or updates both formats.
- The sound, the parameters and your projects are as in 1.0 and 1.1.

The full list, the SHA-256 of each ZIP and what was tested are in the [release notes](RELEASE_NOTES_1.2.md).

## Free, and not signed

Tender FM Soundlab is a gift from Tender Sounds and has no paid code-signing certificate. On Windows, SmartScreen or your
DAW may say that the publisher is unknown. On a Mac, the bundles are ad-hoc signed and not notarized by Apple; the
install command clears the quarantine mark for this plug-in alone. Do not turn off SmartScreen, Gatekeeper or other
protection for it. To check a download, compare its SHA-256 with the [release notes](RELEASE_NOTES_1.2.md#verify-the-download);
inside each ZIP, `Documentation/MANIFEST.sha256` lists the SHA-256 of every file.

## Credits and disclaimer

Made by [Tender Sounds](https://www.tendersounds.gr). Built with the VST 3 SDK and VSTGUI (Steinberg Media Technologies),
QuickJS-ng, fast_float, V8's port of fdlibm and, for the Audio Unit, Apple's AudioUnitSDK; their licences are in
`Documentation/Licenses`. VST is a trademark of Steinberg Media Technologies GmbH. Audio Units, Logic Pro and macOS are
trademarks of Apple Inc.

Tender FM Soundlab is an independent product and is not affiliated with or endorsed by Steinberg, Apple, the developers
of the host applications or the maker of any instrument it is modelled on. The sound engine is a model of a Classic FM
Synth; it is not a recording or a guaranteed exact reproduction of any hardware. It is provided "AS IS", without
warranties of any kind, and the developer accepts no liability for damages, loss of data or legal consequences arising
from its use. You are responsible for having the rights to the sounds and other data you import.
