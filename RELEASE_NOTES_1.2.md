# Tender FM Soundlab Instrument 1.2 (Windows and macOS)

**A tidier window and a plug-in that opens with a sound.** The sound, the parameters and your projects are as in 1.0
and 1.1: 1.2 has the same name, file name and identity, replaces them and opens their projects.

| Download | For | Formats | Size | SHA-256 of the ZIP |
|---|---|---|---|---|
| `Tender FM Soundlab Instrument 1.2 Windows.zip` | Windows 11, 64-bit Intel or AMD (x64) | VST3 | 7.1 MB (7,107,788 bytes) | `7b99f4436cf33ea0db6e7a49a0b79d2b5e80a18870ff5cf4d473b2e3f9a256f4` |
| `Tender FM Soundlab Instrument 1.2 macOS.zip` | Mac with Apple silicon (arm64) | Audio Unit and VST3 | 12.7 MB (12,744,434 bytes) | `9c447b02c253e3292a65c5cb9f02484de030569c97205cdb5ebbc0c4a310671e` |

Free to use and share for non-commercial purposes. Not for resale.

## Install

There is no installer: the plug-in is a folder (a "bundle"). Copy the whole folder, never a file from inside it.

### Windows 11 (64-bit, VST3)

1. Close your DAW and unzip the download.
2. Copy the whole `Windows 11 x64/Tender FM Soundlab.vst3` folder to `C:\Program Files\Common Files\VST3\`. Windows
   asks for permission; that is normal. To update from 1.0 or 1.1, replace the old folder.
3. Start your DAW and rescan its plug-ins (in REAPER: **Options > Preferences > Plug-ins > VST**, **Re-scan**), then
   add **Tender FM Soundlab** as a virtual instrument.

To remove it, close the DAW and delete that folder.

### Mac with Apple silicon (Audio Unit and VST3)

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

### First use

In REAPER: **Insert > Virtual instrument on new track**, choose **Tender FM Soundlab**, arm the track with your MIDI
keyboard as its input and play. The plug-in opens with a sound already made; **Generate a voice** makes a new one.
Save the project to keep everything.

## What's new

- **A tidier window.** No page titles: rest the pointer on a tab and its hint says what the page holds. The tabs are one
  list: **Voice** (was Main), **Banks** (was Bank), **Performances**, **Design**, **Rhythm builder**, **Algorithm** (was
  Voice and algorithm), **Operators**, **Extras**, **Tuning**, **System**.
- **One row on top:** Open file, Voice / Performance with its display, Back, Forward, Audition, Panic, Save to My sounds,
  Save to .syx, Init Voice and **Settings**, one menu for Volume, Sound character, While I work, Hints and Keyboard.
  The switch **Play from the computer keys** was taken out on purpose; everything else of 1.1 is still there.
- **The Voice tab in two columns.** Left: the voice display with Copy to slot, **Recipes** (Default, Trained, Hybrid),
  **Generate a voice** (was Surprise me) and **Nudge** (was More of this), **Weirdness** and the **Sound Browser** (a list
  of categories and a list of subcategories). Right: the picture, with **Monitoring** (the Scope and the algorithm) and
  **Quick controls**.
- **Play follows the tab.** Voice, Banks, Design, Rhythm builder, Algorithm and Operators play the voice, Performances
  plays the performance; Extras, Tuning and System leave it as it is.
- **A new plug-in opens with a voice:** A01 is made by Generate a voice once (Weirdness 0 %, Anything and Any mode).
  Saved projects, copied tracks and projects from 1.0 and 1.1 keep their own sounds.
- **The on-screen keyboard is shown**, and its keys, **Bend** and **Mod** follow your MIDI keyboard.
- **Banks:** right-click a slot to Copy and Paste, or drag a slot onto another to swap the two; Back and Forward undo it.
- **Rhythm builder:** one **Rhythm** On / Off switch (Audition plays a note). **Performances:** Fill bank A and B are on
  the first row.
- **Sound character** lists Classic I, Classic II and Smooth, each with a description. The DAW's parameter has the same
  order (values 0, 1 and 2; 1.0 and 1.1 had Classic II first). Classic II is still the default and saved projects keep
  their character; only a 1.0 or 1.1 automation lane on Sound character swaps Classic I and Classic II.
- **Quicker and smoother:** a short Help; a scroll moves the picture and paints only the new strip; a tab click or a
  hover no longer works out the look of the whole window; the Tuning tab paints each choice at once.
- **Installing on a Mac:** one Terminal command installs or updates both formats system-wide.

## Unchanged from 1.0 and 1.1

The sound engine, the presets, the MIDI behaviour, the format of the saved project, the plug-in's name, its bundle name
(`Tender FM Soundlab.vst3`), its VST3 class IDs, its Audio Unit identity (`aumu` `Tfms` `Tndr`) and its 164 host
parameters, except the order of Sound character's values (above).

## Verify the download

**Windows**, in PowerShell, in the folder with the ZIP:

```powershell
Get-FileHash -Algorithm SHA256 ".\Tender FM Soundlab Instrument 1.2 Windows.zip"
```

**macOS**, in Terminal:

```bash
shasum -a 256 ~/Downloads/"Tender FM Soundlab Instrument 1.2 macOS.zip"
```

The hash must be the one in the table above (PowerShell prints capital letters; that does not matter). GitHub may show
spaces in the file name as dots; the hash does not depend on the name. Inside each ZIP, `Documentation/MANIFEST.sha256`
lists the SHA-256 of every file.

## What was tested

- **Tender Sounds** tried this build on Windows 11 and on a MacBook Air (installed with the Terminal command above): the
  window, the sound, the on-screen keys, Bend and Mod and the Help worked.
- **The build machines** (GitHub Actions run 50022821030, commit ab695ac), whose bundles are the ones in these ZIPs:
  - Windows Server 2022: all 11 test groups, Steinberg's VST3 validator (47 of 47), pluginval at strictness 10, and no
    Visual C++ runtime needed.
  - macOS 15.8.3 on Apple silicon: all 11 test groups, the VST3 validator (47 of 47), `auval -strict`, pluginval at
    strictness 10 for the VST3 and the Audio Unit, arm64 only with macOS 11.0 as the oldest system, system libraries
    only, and a valid ad-hoc signature.
- **On Linux:** the sound engine, the player and the generators against the reference implementation (bit for bit),
  382 checks of the window working on a project, and the Mac install and removal commands in bash and zsh with stand-ins
  for `sudo`, `xattr` and `killall`.

## Not tested

- DAWs other than REAPER (Logic Pro, GarageBand, MainStage, Ableton Live, Cubase, Bitwig and others).
- Other Windows and macOS versions, other Macs, other **Size** settings and display scales. Macs with an Intel processor
  are not supported.
- A project file saved by 1.0 or 1.1 opened in 1.2 in a DAW (it rests on the identical parameter list, the unchanged
  project format and the save-and-load tests).

## Free, and not signed

Tender FM Soundlab is a gift from Tender Sounds and has no paid code-signing certificate. On Windows, SmartScreen or your
DAW may say that the publisher is unknown. On a Mac, the bundles are ad-hoc signed and not notarized by Apple; the
install command clears the quarantine mark for this plug-in alone. Do not turn off SmartScreen, Gatekeeper or other
protection for it; compare the files with `Documentation/MANIFEST.sha256` instead.

## In the ZIPs

- `Tender FM Soundlab Instrument 1.2 Windows.zip`: the Windows 11 x64 VST3, `Read me first.txt`, the guide
  (`Documentation/README.md`), the licences of the parts the plug-in is made of and `MANIFEST.sha256`.
- `Tender FM Soundlab Instrument 1.2 macOS.zip`: the Apple silicon Audio Unit and VST3, `Read me first.txt` with the
  install command, the guide, the licences and `MANIFEST.sha256`.

Made by [Tender Sounds](https://www.tendersounds.gr). Tender FM Soundlab is an independent product and is not
affiliated with or endorsed by Steinberg, Apple or the maker of any instrument it is modelled on. VST is a trademark of
Steinberg Media Technologies GmbH. Audio Units, Logic Pro and macOS are trademarks of Apple Inc.
