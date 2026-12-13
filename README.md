# Tender FM Soundlab Instrument

A free FM instrument plug-in from [Tender Sounds](https://www.tendersounds.gr).

Tender FM Soundlab makes and edits sounds with a six-operator FM engine modelled on a Classic FM Synth: 32
algorithms, Surprise me with its 98 sound modes, a Bank of 64 voices, 32 performances, micro tuning and a Rhythm
builder. It plays the notes your DAW sends it, keeps everything in your DAW project and works offline.

**Current version: 1.1 (Windows 11, 64-bit, VST3)** · Free to use and share for non-commercial purposes. Not for resale.

## Download and install

Download **Tender FM Soundlab Instrument 1.1 Windows.zip** from the [Releases](../../releases) page.

You need Windows 11 (64-bit Intel or AMD, x64) and a VST3 host such as REAPER (the only host it has been tried in; see
[what was tested](RELEASE_NOTES_1.1.md#what-was-tested)).

1. Close your DAW. If you have 1.0, delete the old `Tender FM Soundlab.vst3` folder (or copy the new one over it).
2. Unzip the download and copy the whole `Tender FM Soundlab.vst3` folder from `Windows 11 x64` to
   `C:\Program Files\Common Files\VST3\`. It is a folder: copy all of it. Windows asks for permission; that is normal.
3. Start your DAW and add **Tender FM Soundlab (VST3)** as a virtual instrument. In REAPER, press **Re-scan** in
   **Options > Preferences > Plug-ins > VST** first if it was already open, then
   **Insert > Virtual instrument on new track**.
4. Arm the track with your MIDI keyboard as input, play, and press **Surprise me** for a new sound. Save the project to
   keep everything.

There is no installer, and no Visual C++ runtime or other software is needed. Keep one copy of the bundle where your DAW
looks, or the DAW may list the plug-in twice. To remove it, close the DAW and delete the folder.

### Verify your download

In PowerShell, in the folder with the ZIP:

```powershell
Get-FileHash -Algorithm SHA256 ".\Tender FM Soundlab Instrument 1.1 Windows.zip"
```

The hash must be `1676CB612D3C820AA475663EA88BDB11D4863D69B02430BD808BC9B5E6ED27C1`.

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

The full list is in [RELEASE_NOTES_1.1.md](RELEASE_NOTES_1.1.md).

## Compatible with 1.0

1.1 is a drop-in replacement for 1.0: the same plug-in name, the same bundle name (`Tender FM Soundlab.vst3`), the same
VST3 class IDs and the same 164 host parameters (153 you can automate and 11 hidden MIDI controllers). The list of
parameters was dumped from the code of both versions and the two dumps are identical. Because the parameter list and the code that saves and loads
the project are unchanged, projects saved with 1.0 open in 1.1 with the same sounds and the same automation. The sound
did not change; only the look of the window did.

## Free, and not signed

Tender FM Soundlab is a gift from Tender Sounds and carries no paid code-signing certificate, so Windows or your DAW may
say that the publisher is unknown. Do not turn off SmartScreen or other protection for it. The ZIP contains
`Documentation\MANIFEST.sha256`, with the SHA-256 of every file, so you can check your copy.

## What is in the ZIP

| | |
|---|---|
| `Windows 11 x64\Tender FM Soundlab.vst3` | the plug-in (copy this folder) |
| `Read me first.txt` | installing, updating from 1.0, first use in REAPER |
| `Documentation\README.md` | the full guide: every control, MIDI and automation, files, troubleshooting, what has been tested and what has not |
| `Documentation\Licenses` | the licences of the parts the plug-in is made of |
| `Documentation\MANIFEST.sha256` | the SHA-256 of every file |

## What has been tested, and what has not

The guide's *Verification* section lists, claim by claim, what was checked and how, and what was not: the sound engine
is compared with the reference implementation sample for sample; the plug-in passes Steinberg's VST3 validator (47 of 47)
and pluginval at strictness 10 on Windows; the window's repainting is compared with a full repaint. 1.1 was tried in
REAPER on Windows 11 by Tender Sounds. Other DAWs, other Windows versions and every display scale have not been tried.
There is no macOS build of 1.1.

## Credits and disclaimer

Made by [Tender Sounds](https://www.tendersounds.gr). Built with the VST 3 SDK and VSTGUI (Steinberg Media Technologies),
QuickJS-ng, fast_float and V8's port of fdlibm; their licences are in `Documentation\Licenses`. VST is a trademark of
Steinberg Media Technologies GmbH.

Tender FM Soundlab is an independent product and is not affiliated with or endorsed by Steinberg, the developers of the
host applications or the maker of any instrument it is modelled on. The sound engine is a model of a Classic FM Synth; it
is not a recording or a guaranteed exact reproduction of any hardware. It is provided "AS IS", without warranties of any
kind, and the developer accepts no liability for damages, loss of data or legal consequences arising from its use. You
are responsible for having the rights to the sounds and other data you import.
