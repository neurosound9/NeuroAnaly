# NeuroAnaly

A clean analyzer (VST3): it only measures, the audio passes through unchanged. Free, non-commercial, part of the Neuro plugin family.

![NeuroAnaly](NeuroAnaly-screenshot.png)

## Features

- **Spectrum** and **spectrogram** (FFT 4096 / 8192 / 16384), sources MONO, L/R and M/S, slope, smoothing, speed and range, HOLD and FREEZE. The cursor shows frequency, note with cents and level.
- **REF:** load a reference track (drag it into the window) and compare its average spectrum, with MATCH to align the overall level.
- **Vectorscope**, **correlation** meter and L/R balance.
- **Level bars** with dBFS or K-20 / K-14 / K-12 scales.
- **Numbers:** LUFS (momentary, short-term, integrated, LRA), sample peak and true peak, PPM, RMS, crest factor, PLR / PSR, VU, K-System.
- **VS:** compare with other NeuroAnaly instances on other tracks or buses (spectrum overlay and differences in the numbers). Instances see each other only inside one DAW process.
- Resizable window. PPM and VU follow the ballistics approximately, they are not certified instruments.

## Download

Get the latest build from the [Releases](../../releases) page: `NeuroAnaly-VST3-win64-v0.2.0.zip`.
Unzip it and copy `NeuroAnaly.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status

- Windows 64-bit, VST3 only. Version 0.2.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
