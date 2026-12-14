# Tender FM Soundlab Instrument

A free FM instrument plug-in from [Tender Sounds](https://www.tendersounds.gr).

Tender FM Soundlab makes and edits sounds with a six-operator FM engine modelled on a Classic FM Synth: 32
algorithms, Surprise me with its 98 sound modes, a Bank of 64 voices, 32 performances, micro tuning and a Rhythm
builder. It plays the notes your DAW sends it, keeps everything in your DAW project and works offline.

**Current version: 1.1** · Windows 11 (64-bit, VST3) · macOS on Apple silicon (arm64, Audio Unit and VST3) ·
Free to use and share for non-commercial purposes. Not for resale.

## Download and install

Download the ZIP for your computer from the [Releases](../../releases) page:

| Your computer | Download | Formats |
|---|---|---|
| Windows 11, 64-bit Intel or AMD (x64) | `Tender FM Soundlab Instrument 1.1 Windows.zip` | VST3 |
| Mac with Apple silicon (arm64) | `Tender FM Soundlab Instrument 1.1 macOS.zip` | Audio Unit (`.component`) and VST3 |

You also need a DAW that loads VST3 plug-ins (or, on a Mac, Audio Units). REAPER is the only one it has been tried in;
see [what was tested](RELEASE_NOTES_1.1.md#what-was-tested). There is no installer, nothing else needs to be installed,
and the plug-in works offline.

### Windows

1. Close your DAW. If you have 1.0, delete the old `Tender FM Soundlab.vst3` folder (or copy the new one over it).
2. Unzip the download and copy the whole `Tender FM Soundlab.vst3` folder from `Windows 11 x64` to
   `C:\Program Files\Common Files\VST3\`. It is a folder: copy all of it. Windows asks for permission; that is normal.
3. Start your DAW and add **Tender FM Soundlab (VST3)** as a virtual instrument. In REAPER, press **Re-scan** in
   **Options > Preferences > Plug-ins > VST** first if it was already open, then
   **Insert > Virtual instrument on new track**.
4. Arm the track with your MIDI keyboard as input, play, and press **Surprise me** for a new sound. Save the project to
   keep everything.

Keep one copy of the bundle where your DAW looks, or the DAW may list the plug-in twice. To remove it, close the DAW and
delete the folder.

### macOS (Apple silicon)

1. Close your DAW. If you have an older copy, delete its `Tender FM Soundlab.component` and `Tender FM Soundlab.vst3`
   (or copy the new ones over them).
2. Unzip the download (double-click it in Finder). It makes a folder called `Tender FM Soundlab`.
3. Open **Terminal** and paste these lines. They copy both bundles for your user and clear the "quarantine" mark macOS
   puts on downloaded files (see [below](#macos-ad-hoc-signed-not-notarized-and-how-to-allow-it)). Use only the lines
   for the format you want:

   ```bash
   cd ~/Downloads/"Tender FM Soundlab"
   mkdir -p ~/Library/Audio/Plug-Ins/Components ~/Library/Audio/Plug-Ins/VST3
   cp -R "macOS Apple Silicon/Tender FM Soundlab.component" ~/Library/Audio/Plug-Ins/Components/
   cp -R "macOS Apple Silicon/Tender FM Soundlab.vst3" ~/Library/Audio/Plug-Ins/VST3/
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Tender FM Soundlab.component"
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"Tender FM Soundlab.vst3"
   ```

   If you unzipped somewhere other than Downloads, change the path on the first line. To install for every user, use
   `/Library/Audio/Plug-Ins` in place of `~/Library/Audio/Plug-Ins`.
4. Start your DAW and rescan if it asks (in REAPER: **Options > Preferences > Plug-ins**), then
   **Insert > Virtual instrument on new track** and choose **Tender FM Soundlab**. Arm the track with your MIDI
   keyboard as input, play, and press **Surprise me** for a new sound.

   If your DAW shows the VST3 but not the Audio Unit right after you copied it, restart the Mac (or log out and back in)
   and open the DAW again. macOS registers a new Audio Unit in the background and sometimes lists it only then; nothing
   needs to be changed.

5. Optional: check the Audio Unit from Terminal. It should end with `AU VALIDATION SUCCEEDED.`

   ```bash
   auval -strict -v aumu Tfms Tndr
   ```

The Library folder in your home folder is hidden: in Finder choose **Go > Go to Folder** and type
`~/Library/Audio/Plug-Ins` to see it. Keep one copy of each bundle where your DAW looks. To remove the plug-in, close
the DAW and delete the bundles.

### macOS: ad-hoc signed, not notarized, and how to allow it

The Mac bundles are **ad-hoc signed**: they carry the signature that Apple silicon needs in order to run code, but no
Apple Developer ID and **no Apple notarization**. This changes nothing about what the plug-in does; it means macOS cannot
tell who made the files. A file you download is marked "quarantined", and Gatekeeper (macOS's check of downloaded
software) may say it cannot verify the developer, or may not load the plug-in, until you allow it.

You can allow just this plug-in, without switching Gatekeeper off, by clearing the quarantine mark. These are the two
`xattr` lines of step 3, to paste again if macOS blocked it:

```bash
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Tender FM Soundlab.component"
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/"Tender FM Soundlab.vst3"
```

Then start the DAW again. Without Terminal, **System Settings > Privacy & Security** shows what macOS blocked and lets you
allow that one item. Do this only if you trust where the files came from: download the ZIP from the release page and
check its SHA-256 first. Do not turn off Gatekeeper or any other protection for this plug-in.

### Verify your download

**Windows**, in PowerShell, in the folder with the ZIP:

```powershell
Get-FileHash -Algorithm SHA256 ".\Tender FM Soundlab Instrument 1.1 Windows.zip"
```

The hash must be `1676CB612D3C820AA475663EA88BDB11D4863D69B02430BD808BC9B5E6ED27C1`.

**macOS**, in Terminal:

```bash
shasum -a 256 ~/Downloads/"Tender FM Soundlab Instrument 1.1 macOS.zip"
```

The hash must be `344e6aca0322c0e0447619ad3af325effb095aa7116be6a10464bfe8a1efa1fb`.

If your browser changed the file's name (GitHub shows spaces as dots), use the name you have; the hash does not depend
on it. Inside each ZIP, `Documentation/MANIFEST.sha256` lists the SHA-256 of every file.

## What is new in 1.1

1.1 is a new window around the same instrument.

- **A redesigned window.** A rail of tabs on the left in four groups (Create, Shape, Library, System), the Play bar
  along the top, and pages made of titled cards. The columns rearrange themselves to the size of the window, and Main
  has three columns on a wide window. The colours and the logos are the same, and every tab, control and button of 1.0
  is still there with the same name.
- **Less repainting.** Moving the pointer over a button, holding a button down and the hint that shows when the pointer
  rests on a control each repaint a small rectangle instead of the window (in the tests about 0.3 %, 0.5 % and 4 % of
  the window at the default size). The hint has no blurred shadow any more.
- **Nothing else changed.** The sound, the parameters and their IDs, the presets, the MIDI behaviour and the format of
  your saved projects are the same as in 1.0.
- **macOS.** 1.1 comes for Macs with Apple silicon, as an Audio Unit and as a VST3.

The full list is in [RELEASE_NOTES_1.1.md](RELEASE_NOTES_1.1.md).

## Compatible with 1.0

1.1 is a drop-in replacement for 1.0: the same plug-in name, the same bundle name (`Tender FM Soundlab.vst3`), the same
VST3 class IDs, the same Audio Unit identity (`aumu` `Tfms` `Tndr`) and the same 164 host parameters (153 you can
automate and 11 hidden MIDI controllers). The list of parameters was dumped from the code of both versions and the two
dumps are identical. Because the parameter list and the code that saves and loads the project are unchanged, projects
saved with 1.0 open in 1.1 with the same sounds and the same automation. The sound did not change; only the look of the
window did.

## Free, and not signed

Tender FM Soundlab is a gift from Tender Sounds and carries no paid code-signing certificate. On Windows, SmartScreen or
your DAW may say that the publisher is unknown. On a Mac, the bundles are ad-hoc signed and not notarized by Apple (see
above). Do not turn off SmartScreen, Gatekeeper or other protection for it. Each ZIP contains
`Documentation/MANIFEST.sha256`, with the SHA-256 of every file, so you can check your copy.

## What is in the ZIPs

| | Windows ZIP | macOS ZIP |
|---|---|---|
| The plug-in (copy the whole folder) | `Windows 11 x64/Tender FM Soundlab.vst3` | `macOS Apple Silicon/Tender FM Soundlab.component` and `macOS Apple Silicon/Tender FM Soundlab.vst3` |
| `Read me first.txt` | installing, updating from 1.0, first use in REAPER | installing and allowing it on a Mac, updating, first use |
| `Documentation/README.md` | the full guide: every control, MIDI and automation, files, troubleshooting, what has been tested and what has not | the same guide, for the Mac |
| `Documentation/Licenses` | the licences of the parts the plug-in is made of | the same, with the Audio Unit's |
| `Documentation/MANIFEST.sha256` | the SHA-256 of every file | the SHA-256 of every file |

## What has been tested, and what has not

The guide's *Verification* section lists, claim by claim, what was checked and how, and what was not. In short: the sound
engine is compared with the reference implementation sample for sample; the plug-ins pass Steinberg's VST3 validator
(47 of 47) and pluginval at strictness 10, on Windows and on macOS, and the Audio Unit passes `auval -strict`; the
window's repainting is compared with a full repaint.

- **Windows:** tried in REAPER on Windows 11 by Tender Sounds.
- **macOS:** tried in REAPER on a MacBook Air M5 running macOS 27 by Tender Sounds: the Audio Unit (which passed
  `auval -strict` there) and the VST3 both loaded and played cleanly, and the window and the sound worked.
- **Not tried:** other DAWs (Logic Pro, GarageBand, Ableton Live, Cubase, Bitwig and others), other Windows and macOS
  versions, and every display scale. Intel Macs are not supported.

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
