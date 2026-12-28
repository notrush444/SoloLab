# SoloLab

**A guitar practice console for YouTube, right in Chrome.** Loop a solo, slow it down, mute the guitar and see the chords.

Made by **Ahmed Badad** · Version 2.7.0 · **[Download SoloLab.zip](https://github.com/notrush444/SoloLab/releases/latest/download/SoloLab.zip)**

## Features

| | |
|---|---|
| **Loop** | A-B looping on the song's waveform, count-in, saved loops |
| **Speed** | 25–200% without changing pitch, plus a speed trainer |
| **Pitch** | Transpose ±12 semitones, fine tune, key detection |
| **AI stems** | Separate faders for vocals, drums, bass, and guitars & keys |
| **Chords** | Bar-by-bar chord grid with guitar diagrams and capo |
| **Scales** | Scales and modes on the neck in 12 tunings |
| **Metronome** | Detects the song's BPM and slows the click and video together |
| **Sound** | 5-band EQ, reverb and delay |
| **Tuner** | Works with a mic or an audio interface |

## Install

1. [Download SoloLab.zip](https://github.com/notrush444/SoloLab/releases/latest/download/SoloLab.zip) and unzip it.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the unzipped folder.
4. Open a YouTube video. SoloLab appears beside it. On other sites, press **Alt+G**.

**Updating?** Replace the old folder with the new one, click reload on SoloLab in `chrome://extensions`, then reload your YouTube tabs.

## Main shortcuts

| Key | Action |
|---|---|
| Space | Play / pause |
| A / B | Set loop start / end |
| R | Loop on / off |
| S | Back to A |
| Shift + ↑ / ↓ | Speed |
| Shift + ← / → | Transpose |
| Shift + M | Metronome |
| G | Fold / open the panel |

You can change every shortcut in Settings.

## Good to know

- **Your music stays on your computer.** The analysis and the AI run in your browser.
- The first stem split downloads the AI model once (98 MB). A graphics card makes splitting much faster.
- The stem model, Hybrid Transformer Demucs v4 by Meta, is licensed for **personal and research use only**.
- Pitch, stems, EQ and effects don't work on copy-protected players such as Spotify and Netflix. Speed and loops still do.

Found a bug or have an idea? [Open an issue](https://github.com/notrush444/SoloLab/issues).
