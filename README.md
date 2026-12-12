# Tender FM Soundlab

A free six-operator FM instrument plug-in from [Tender Sounds](https://www.tendersounds.gr), for Windows.

**Free to use and share for non-commercial purposes. Not for resale.**

32 algorithms, Surprise me and its sound modes, a Bank of 64 voices, 32 performances, micro tuning and a Rhythm
builder. It plays the notes your DAW sends it, keeps everything in your DAW project and works offline.

## Download

Get **Tender FM Soundlab Instrument 1.0 Windows.zip** from the [Releases](../../releases/latest) page.

Check your copy against this SHA-256 (in PowerShell: `Get-FileHash "Tender FM Soundlab Instrument 1.0 Windows.zip"`):

```
2d2c0c513bb97586a7408f7c2d16d59c39dc6b271c9e1901cc968bc461081c6d
```

## What you need

Windows 11 on a 64-bit Intel or AMD processor, and a DAW that loads VST3 plug-ins.

## Install

1. Extract the ZIP.
2. Copy the whole folder **Tender FM Soundlab.vst3** (from `Windows 11 x64`) to `C:\Program Files\Common Files\VST3\`.
   Windows asks for permission; that is normal.
3. Start your DAW and rescan plug-ins if it asks. Put **Tender FM Soundlab** on an instrument track and play.

The ZIP's `Read me first.txt` and `Documentation/README.md` have the details, the full guide and the licences.

## Not signed

This is a free project and is distributed without a paid code-signing certificate, so Windows SmartScreen or your DAW
may say the publisher is unknown. Do not turn off SmartScreen or any other protection for this plug-in. Every file in
the ZIP is listed with its SHA-256 in `Documentation/MANIFEST.sha256`.

## What has been checked

Built and tested on GitHub's Windows Server 2022 and Ubuntu machines (engine, state recall, real-time safety, the VST3
validator and pluginval). Tender Sounds has tried it in REAPER 7.86 on Windows 11, on an earlier build. It has not been
tried on a clean computer or in other DAWs. The guide lists what is verified and what is not.

The source code is not published.

No warranty: the instrument is provided "AS IS". See the disclaimer in `Documentation/README.md`.
