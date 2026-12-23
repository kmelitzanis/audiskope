<p align="center"><img src="assets/icons/app-icon-1024.png" width="112" alt="Audiskope blue equalizer icon"></p>
<h1 align="center">Audiskope</h1>
<p align="center">A minimal desktop spectrogram analyzer for inspecting and comparing audio files.</p>
<p align="center"><a href="LICENSE">GPL-3.0-only</a> · macOS / Windows / Linux · Electron + TypeScript</p>
<p align="center"><a href="https://kmelitzanis.github.io/audiskope/">Website</a> · <a href="https://github.com/kmelitzanis/audiskope/releases/latest">Download</a></p>

## What it does

- Inspect a file's spectrogram, with FFT sizes from 512 to 8192 and three palettes: Tri-band, Ice and Fire.
- Zoom, pan and inspect time, frequency and level under the cursor on a linear frequency scale.
- Compare two files in A/B slots with synchronized axes in a split view.
- Play audio and seek using the waveform; switch A/B at the same absolute time.
- Read source codec, bitrate, bit depth when applicable, sample rate and channel count using FFprobe.
- Export the visible spectrum as PNG. Remember FFT size and palette between sessions.
- Open files through the picker or drag and drop. Audio is decoded locally; source files are never modified.

## Audio support

WAV, AIFF, FLAC, ALAC (typically in M4A), MP3 and AAC are covered by generated-file regression checks. The picker also accepts OGG/Opus, WebM, CAF, WMA, APE, WavPack and MP4 audio. Actual support depends on the bundled FFmpeg build and the file's codec, not just its extension. DRM-protected files are unsupported.

Analysis currently uses **channel 1**; playback preserves all channels. Each file has a 256 MB decoded-PCM limit and a two-minute decode timeout. Up to 4096 time columns are computed: zoom enlarges the existing analysis. Cursor levels use the nearest FFT sample. A/B comparison does not align leading silence or normalize loudness. See [analysis details](FEATURES.md).

## Run from source

Use **Node.js 22 or later** and pnpm, matching your machine architecture (arm64 on Apple Silicon). Installation downloads Electron. FFmpeg/FFprobe are built from official source with LGPL-only audio components; see [native build prerequisites](DEPLOYMENT.md). The first build requires internet access.

```sh
git clone https://github.com/kmelitzanis/audiskope.git
cd audiskope
nvm use
corepack enable pnpm
pnpm install --frozen-lockfile
pnpm run build:audio
pnpm start
```

This is a desktop Electron application. iOS and Android icon assets are included for future use; mobile applications are not implemented.

## Controls

1. Open a file, or drop it into the app. Load B to compare another file; dropping two files fills both slots.
2. Choose an FFT size and palette.
3. Scroll over the spectrum to zoom time, Shift+scroll to zoom frequency, and drag to pan. Fit resets the view.
4. Select A or B to change the audible source. Split view displays both spectrograms.
5. Use the player controls to listen and the PNG export action to save the visible analysis.

## Opening an unsigned macOS build

Builds need macOS 13 or later. They are ad-hoc signed but not signed with a Developer ID or notarized, so macOS quarantines them after download and refuses the first launch. Try to open the app once, then choose **System Settings → Privacy & Security → Open Anyway**; macOS remembers the choice. (Control-click → Open does this only up to macOS 14.) Alternatively, clear the quarantine attribute:

```sh
xattr -dr com.apple.quarantine /Applications/Audiskope.app
```

A build reported as *damaged* rather than *unverified* means its signature is invalid; report that, since every packaged bundle is sealed during the build.

## Website

The landing page lives in `site/` as plain HTML, CSS and one script, with no build step or third-party script. `.github/workflows/pages.yml` publishes it to GitHub Pages on any push to `main` that touches `site/`, stamping the script URL with the commit so a cached copy can never pair with fresh markup.

`site/assets/app-*.jpg` are captures of the application itself, one per palette, with the source filename replaced by a placeholder. They appear only in the showcase; everything else on the page is drawn with CSS so the design does not lean on product screenshots. `site/app.js` samples the plot area of whichever capture is on screen to drive the analyser bars.

Visibility is CSS-only by design. Reveals and the headline are class-toggled transitions, never animation-library output, so a page opened in a background tab cannot end up blank; a four-second fallback reveals anything the observer missed, the content stays visible if `app.js` fails to load, and `prefers-reduced-motion` skips the transitions entirely.

The download cards carry platform marks: the Apple, Windows and terminal glyphs are drawn inline, `site/assets/tux.svg` is the Tux artwork with its editor metadata stripped, and the Ubuntu circle of friends is inlined so it can be tinted on a dark card. These are third-party marks used to identify which build each card points at, not an endorsement by their owners.

The footer carries a Buy Me a Coffee link styled to match the one on the oikolog site, which is why the page requests the Cookie font from Google Fonts. Its only other third-party request is the GitHub API call for download links. Drop the font link and the button falls back to the system stack.

Download links and file sizes are filled in at runtime from the GitHub releases API, so the page does not need rebuilding for a new release; if that request fails the static links still resolve to the releases page.

Replace the imagery by exporting a fresh analysis from the application and cropping to the window; synthetic test tones do not look like music and should not be used.

## Development and packaging

```sh
pnpm run build          # Compile application code
pnpm run typecheck      # Check TypeScript
pnpm run test:unit      # Check the FFT, waveform, view and palette math
pnpm run test:native    # Generate and decode audio fixtures
pnpm run test:ui        # Electron UI regression checks (requires a display)
pnpm run build:app      # Package for the current platform; output in release/
```

Platform commands: `pnpm run build:mac`, `pnpm run build:win`, `pnpm run build:linux`. Build on each target OS with matching architecture dependencies. Packaged installers and signing need target-specific verification. See [release instructions](DEPLOYMENT.md), [contributing](CONTRIBUTING.md), and [icon assets](assets/icons/README.md).

## License and credits

Copyright (C) 2026 Audiskope contributors. Audiskope is free software licensed under **GNU GPL version 3 only**, without warranty. You may redistribute and modify it under those terms; see [LICENSE](LICENSE).

Electron, FFmpeg, FFprobe and other dependencies retain their own licenses. See [third-party notices](THIRD_PARTY_NOTICES.md). Binary releases must include the applicable notices and corresponding source materials described in the release instructions.

## Automatic GitHub releases

Push a new `package.json` version to `main` to trigger `.github/workflows/release.yml`. It builds Ubuntu x64 (AppImage and DEB), macOS arm64 and Intel x64 (separate DMGs), and Windows x64 (EXE installer). All four build jobs must pass before publication. Existing published versions are skipped; prerelease versions such as `1.3.0-beta.1` become GitHub prereleases.

```sh
pnpm run version:set 1.2.1
# Update CHANGELOG.md with the changes, then commit your release changes.
git add package.json CHANGELOG.md
git commit -m "Release 1.2.1"
git push origin main
```

Actions → Release desktop apps → Run workflow can retry the current version on main. The workflow uses GitHub's automatic token; no personal access token secret is needed. Downloads include per-target notices, a project source archive and SHA-256 checksums. Release notes are the version's CHANGELOG.md section followed by GitHub's generated list of changes.

Every target builds the pinned LGPL audio tools from source and uploads that source, configuration and license texts with its notices archive. Audio tooling comes entirely from official source builds with LGPL-only components. Automated packages are unsigned/unnotarized unless signing is subsequently configured.
