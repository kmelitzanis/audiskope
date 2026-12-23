# Changelog

## 1.2.1

### Security

- Updates the bundled FFmpeg from 8.0.1 to 8.0.4, which fixes known vulnerabilities in the 8.0 branch.
- Updates Electron to 44.13.3 and electron-builder to 26.
- Keeps developer tools out of packaged builds, and replaces Electron's default menu, whose Reload discarded the loaded audio and whose Help items opened a website.
- Pins every GitHub Action to a commit and releases with GitHub's built-in token only.

### Fixes

- Opens files whose tags are larger than 4 MB, such as embedded artwork, instead of reporting them as damaged.
- Reads the cursor level from the closest FFT bin; it could be one bin too low.
- Plays and pauses with Space after clicking the spectrogram, not only before anything has focus.
- Keeps the WebGL error visible after a file loads instead of replacing it with "Analysis complete".

## 1.2.0

### Security

- Upgrades Electron from 35, which no longer receives security fixes, to 44. macOS builds now require macOS 13 (Ventura) or later.
- Runs the window in Electron's renderer sandbox, blocks navigation, pop-up windows and permission requests, and opens DevTools only in development.
- Accepts requests to the main process only from the app's own page, and reads only files the user opened in the file dialog or dropped onto the window.
- Removes `blob:` and `unsafe-inline` from the Content Security Policy by loading the analysis workers from module files.
- Disables Electron features the app never uses in packaged builds (running as Node, `NODE_OPTIONS`, `--inspect`, loading code outside `app.asar`), and stops shipping source maps.
- Makes no network requests: the unused spell checker no longer downloads dictionaries at startup.

### Fixes

- Redraws the spectrogram after the GPU drops the WebGL context, instead of leaving the plot blank.
- Keeps software WebGL available on systems without GPU acceleration, and says so when WebGL is unavailable.
- Runs each analysis in its own worker, so a timed-out job can no longer deliver results to a later request.
- Reports a missing file or decoder with a clear message instead of a raw system error.
- Saves exported images as `name-spectrum.png` rather than `name.ext-spectrum.png`.
- Stops reallocating the spectrogram canvas on every pan and zoom frame.

### Development

- Adds unit tests for the FFT, waveform bands, view math and palettes, run in CI.
- Publishes each release with its CHANGELOG.md section as the release notes, and stops the release early when the section is missing.
- Stops persisting the checkout token in CI jobs, and makes `pnpm run clean` work on Windows.

## 1.1.1

- Seals macOS bundles with an ad-hoc signature after packaging. electron-builder renames the Electron executable and adds resources, which invalidates the signature the downloaded Electron ships with, and Apple Silicon reports such a bundle as damaged; the app now launches once its quarantine attribute is cleared.
- Builds every icon from supplied artwork in `assets/icons/variants/`, replacing the procedurally drawn mark.
- Adds iOS appearance image sets for the dark, tinted and clear variants, and an Android adaptive foreground that keeps the artwork inside the safe zone.
- Preserves transparency across the generated desktop, iOS, Android and web icons.
- Documents opening an unsigned macOS build, including clearing the quarantine attribute.

## 1.1.0

First public release.

### Analysis

- Renders a GPU-accelerated spectrogram via WebGL, with FFT sizes from 512 to 8192 and a Hann window.
- Computes up to 4096 time columns per file; zoom enlarges the existing analysis.
- Stores spectrum intensity in a 16-bit texture with interpolation, while cursor readings use the nearest original FFT sample.
- Displays frequency on a linear scale.
- Analyzes channel 1; playback preserves all channels.

### Palettes and waveform

- Offers three palettes: Tri-band, Ice and Fire.
- Maps Tri-band intensity smoothly from blue through amber to white, rather than dividing frequency into solid zones.
- Colors the player waveform from the same palette function as the spectrogram shader, so its three nested layers follow the selected palette.
- Draws the level ramp and the PNG legend from that same palette function, keeping every surface consistent with the rendered spectrum.

### Navigation

- Scroll zooms time, Shift+scroll zooms frequency, drag pans and Fit resets the view.
- Reads time, frequency and level under the cursor.

### A/B comparison

- Compares two files in A and B slots behind a Compare 2 files control.
- Switches audible sources at the same absolute playback time.
- Shows both spectrograms in split view, sharing time, frequency, palette and FFT controls.
- Marks shorter files and frequencies above their Nyquist limit as no data.

### Playback

- Plays audio and seeks from the waveform overview.
- Provides transport controls with a timeline and precise time readout.

### Files and metadata

- Decodes audio locally with a bundled FFmpeg build at the file's original sample rate, leaving source files untouched.
- Covers WAV, AIFF, FLAC, ALAC, MP3 and AAC with generated-file regression checks, and accepts OGG/Opus, WebM, CAF, WMA, APE, WavPack and MP4 audio subject to codec validity.
- Reports codec, bitrate, bit depth where meaningful, original sample rate and channel count from FFprobe, marking container-average bitrates explicitly.
- Applies a 256 MB decoded-PCM limit and a two-minute decode timeout per file.
- Opens files through the picker or native drag and drop, including dropping onto an A/B slot or dropping two files to fill both.

### Output and preferences

- Exports the visible analysis as a PNG, including the current single or split view, its axes and a palette legend.
- Saves FFT size and palette locally between sessions.

### Interface

- Presents a minimal dark interface with centered blue Audiskope branding.
- Adapts to narrow windows.
- Ships desktop, mobile and web icon assets.

### Packaging and licensing

- Builds pinned FFmpeg and FFprobe from official source using only built-in LGPL audio components, and ships that source, configuration and license texts with each release.
- Publishes GPL-3.0-only project metadata with generated third-party notices.
- Packages Linux AppImage and DEB, macOS arm64 and Intel x64 DMGs, and a Windows x64 EXE installer through desktop CI, with per-target notices, a project source archive and SHA-256 checksums.
- Presents the macOS installer in the application palette, with the Audiskope mark, a retina background and the app icon as the volume icon.
