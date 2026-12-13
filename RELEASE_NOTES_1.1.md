# Tender FM Soundlab Instrument 1.1 (Windows)

**A new window for Tender FM Soundlab. The sound, the parameters and your projects are exactly as in 1.0.**
1.1 has the same name, file name and identity as 1.0: it replaces 1.0 and opens its projects.

| | |
|---|---|
| Download | `Tender FM Soundlab Instrument 1.1 Windows.zip` (about 7 MB) |
| Runs on | Windows 11, 64-bit Intel or AMD (x64); VST3 hosts |
| SHA-256 of the ZIP | `1676cb612d3c820aa475663ea88bdb11d4863d69b02430bd808bc9b5e6ed27c1` |
| Price and terms | Free to use and share for non-commercial purposes. Not for resale. |

## What is new

### The new window

- A rail on the left holds the tabs in four groups (Create, Shape, Library and System, with Main first). The Play bar
  runs along the top. Pages are made of cards, each with a title, and only the pictures sit on dark panels.
- The columns rearrange themselves to the size of the window: Main goes from one column to two and three, Design from
  one to two and four. In a window narrower than 980 page pixels the tabs move to a band across the top.
- On a wide window Main has three columns: a small picture of the sound, Surprise me with its sound families, and the
  quick controls with the rhythm settings in the same card.
- The colours and the logos are the same as in 1.0. Text and lines are drawn at whole pixels, so they stay sharp at
  every **Size** setting.
- Every tab, control, button, label and picture of 1.0 is still there, with the same names. A tab that needs more room
  than the window has scrolls inside the window; at the size the window opens at, Main, Rhythm builder, Bank and
  System show everything and the other tabs scroll. A tab you have scrolled stays where it is when the pointer moves
  over the window or a message appears.

### The window repaints only what changed

- Moving the pointer over a button, holding a button down, and the hint that appears when the pointer rests on a
  control now each repaint a small rectangle instead of the whole window. In the tests, at the default size, a hover
  repaints about 0.3 % of the window, pressing a button about 0.5 %, and showing or removing a hint about 4 %.
- A change in several places at once (Surprise me, for example) is repainted as separate rectangles instead of as one
  big box around them. When nothing changes, nothing is repainted.
- The hint no longer has the blurred shadow it had in 1.0. The hint itself looks the same.

## Unchanged from 1.0

- **The sound.** The engine, the three sound characters, the generators, Surprise me, the presets and the MIDI
  behaviour are the same code; the same tests that compare the engine with the reference implementation, sample for
  sample, give the same results.
- **The parameters.** The 164 host parameters (IDs, names, ranges, defaults, groups and labels) are exactly the list 1.0
  has: 153 can be automated and 11 are hidden MIDI controllers. A small program dumped them from the code of both
  versions and the two dumps are identical, so the automation in your 1.0 projects keeps pointing at the same
  controls.
- **The identity.** Same plug-in name, same bundle name (`Tender FM Soundlab.vst3`), same two VST3 class IDs
  (`9F8AF601…3E5D` for the instrument, `AA8F6EA1…1237` for its controller). The version reported to the DAW is 1.1.0.
- **The saved project.** The code that saves and loads the project state is unchanged since 1.0, so projects saved
  with 1.0 load in 1.1 and projects saved with 1.1 keep the 1.0 format.

## Installing and updating

1. Close your DAW.
2. If you have 1.0, delete the old `Tender FM Soundlab.vst3` folder (or copy the new one over it).
3. Unzip the download and copy the whole `Tender FM Soundlab.vst3` folder from `Windows 11 x64` to
   `C:\Program Files\Common Files\VST3\`. Windows asks for permission; that is normal. It is a folder: copy all of it.
4. Start your DAW (in REAPER: **Options > Preferences > Plug-ins > VST > Re-scan**) and add **Tender FM Soundlab (VST3)**
   as a virtual instrument.

There is no installer, and the plug-in needs no Visual C++ runtime or anything else installed. It works offline.

## Verify the download

In PowerShell, in the folder the ZIP is in (use the file's real name if your browser changed it):

```powershell
Get-FileHash -Algorithm SHA256 ".\Tender FM Soundlab Instrument 1.1 Windows.zip"
```

The hash must be:

```
1676CB612D3C820AA475663EA88BDB11D4863D69B02430BD808BC9B5E6ED27C1
```

(PowerShell prints capital letters; the comparison does not care.) Inside the ZIP, `Documentation\MANIFEST.sha256` lists
the SHA-256 of every file.

## What was tested

- **The tests of the project** passed for this version on the Windows build machine (11 groups), including the sound
  engine against the reference (bit for bit), the window's input (clicks, typing, sliders, menus, drag and drop) and
  the window's page working with a project (sounds, edits, automation, loading, files, the Help, the hint).
- **The VST3 validator** from Steinberg: 47 of 47 on Windows. **pluginval** at strictness 10, with its editor tests, on
  Windows: passed.
- **The Windows build** was checked for libraries it would need installed: it uses only components that come with
  Windows 11.
- **The window's repainting** was checked by comparing the picture after repainting only the changed parts with a repaint
  of the whole page, after a hover, a press, a hint, Surprise me, a dialog and a change of tab: identical.
- **REAPER on Windows 11:** Tender Sounds tried this exact plug-in file (the same build as in this ZIP) and reported
  that it looks good.

## What was not tested

- Other DAWs than REAPER, and other Windows versions than Windows 11, have not been tried.
- On Windows the window's picture is kept in tiles at the display scales where the drawing can place them exactly
  (100 %, 150 %, 175 %, 200 % and some larger ones; not 125 %, which keeps one bitmap). The tiling is tested on Linux;
  it has not been looked at on Windows at all those display scales.
- The window was looked at on Linux at the default size and at a small and a large window; other **Size** settings and
  high-resolution displays on Windows have not been looked at one by one.
- CPU use was measured on 1.0 (on Linux); the sound engine is the same code in 1.1, but 1.1 itself was not measured on
  Windows.
- A project file saved by 1.0 has not been opened in 1.1 in a DAW for this release. That 1.0 projects open in 1.1 rests
  on the identical parameter list, the unchanged code that saves and loads the project, and the project's save-and-load
  tests. Moving projects between computers has not been tried either.

## Free, and not signed

Tender FM Soundlab is a free gift from Tender Sounds and carries no paid code-signing certificate, so Windows or your DAW
may say that the publisher is unknown. Do not turn off SmartScreen or other protection for it; compare the files with
`Documentation\MANIFEST.sha256` instead.

## This release

Windows only. There is no macOS build of 1.1. The ZIP holds the plug-in, a short `Read me first.txt`, the guide
(`Documentation\README.md`) and the licences of the parts the plug-in is made of.

Made by [Tender Sounds](https://www.tendersounds.gr). Tender FM Soundlab is an independent product and is not
affiliated with or endorsed by Steinberg or the maker of any instrument it is modelled on. VST is a trademark of
Steinberg Media Technologies GmbH.
