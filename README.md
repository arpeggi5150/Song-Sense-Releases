# Song Sense - releases

Builds only. Song Sense reads an audio file offline and shows BPM, time signature (as beat grouping) and key for
every section of the song, with confidences, alternatives and the reasons, and exports the settings to REAPER.
Nothing leaves your computer.

## Download (Windows 10/11, 64-bit)

- **Song-Sense-Setup-1.0.4.exe** - installs the desktop app, the VST3 plug-in (Common Files\VST3) and the CLAP
  plug-in (Common Files\CLAP), with a Start menu shortcut and an uninstaller. After installing, rescan plug-ins in
  REAPER (Options > Preferences > Plug-ins > Re-scan).
- **Song-Sense-1.0.4-portable.zip** - the desktop app on its own, no install: unzip it and run Song Sense.exe
  (keep the whole folder together).
- **Song-Sense-1.0.4-VST3.zip** / **Song-Sense-1.0.4-CLAP.zip** - just the plug-ins, to copy by hand.

Check a download with SHA256SUMS.txt (PowerShell: `Get-FileHash "file" -Algorithm SHA256`).

**update-manifest.json** and **Song-Sense-1.0.4-update-blobs.bin** (and the
other small files) are for the app's built-in updater, which downloads only the files that changed - you don't need to
download them yourself.

The plug-in reads the song on its own track in REAPER, or - on any track, including the master - the audio playing
through it.

## Terms

Provided AS IS, without warranty of any kind. Use at your own risk. The analysis gives its best reading with a
confidence for each call - please check important calls by ear.

## Third-party software

The plug-ins are built with JUCE (commercial JUCE licence), the VST3 SDK (MIT) and CLAP (MIT); they contain no
GPL, AGPL or LGPL code. The desktop app uses librosa, NumPy, SciPy and other open-source libraries under permissive
licences (ISC / BSD / MIT), plus three LGPL parts: FFmpeg (an LGPL-only build, shipped as its own ffmpeg.exe),
libsndfile and soxr. Their licence texts and source code links are in the `licences` folder of the install and of
the portable zip.
