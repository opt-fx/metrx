# Metrx

A scope, a spectrum analyser, level and loudness meters, a stereo view, a tuner, a signal generator and a MIDI monitor for synths and samplers, in one browser window. It runs in Chrome, Edge or Safari with no install, listens to any audio input, and the whole app is one HTML file. Made by OPT.

**Use it now: https://opt-fx.com/metrx/**

Nothing is uploaded anywhere: the audio never leaves your computer.

## Quick start

1. Open the page, or download `index.html` and open it from disk.
2. Choose an **Input** (use the line input of your audio interface for a synth) and press **Listen**. The browser asks for permission once. Or press **Demo signal** to try everything without any hardware.
3. Everything updates live: the scope, the levels, the spectrum, the stereo view and the tuner.

## What is in it

- **Screen.** An oscilloscope with time and volts per division, position, and a trigger that can lock to any repeating wave. Left, right, both, or X-Y. Persistence and Save PNG.
- **Levels.** Peak, true peak and RMS for each channel with a hold marker and a clip light, plus crest factor and DC offset.
- **Spectrum.** Level against frequency from 20 Hz up, with averaging, peak hold, a readout of the strongest tone, and a hover readout. A switch turns it into a **spectrogram**: frequency up the side, the last 12 seconds across, level as brightness.
- **Loudness.** Momentary, short-term and integrated loudness in LUFS, and the loudness range in LU, to the EBU R128 / ITU BS.1770 method. A bar shows the momentary and short-term values against a target you choose (-14 streaming, -16 podcast, -23 EBU R128, -24 US TV), and the difference to the target is shown beside it. A mono input counts as one channel, as the standard has it. Press Reset (or click the bar) to start again.
- **Stereo.** A vectorscope turned 45 degrees, so a mono sound is a vertical line, with a correlation bar and a balance bar (which side is louder, from the 300 ms RMS level).
- **Tuner.** The nearest note, the offset in cents and in Hz, a needle, a choice of A4 reference (415, 432, 440, 442, 444) and a 30 second drift graph.
- **MIDI monitor.** Press **MIDI monitor** at the top. Every message from your MIDI inputs is listed in words (note names with middle C as C4, controller names, pitch bend, program, pressure), a keyboard shows the notes held, and the tempo is read from the MIDI clock. Filter by message type, channel or input; Pause and Clear are there too. SysEx is listed if you tick it (the browser asks for extra permission). It needs Chrome or Edge.
- **Generator.** Sine, square, triangle and saw tones, a 20 Hz to 20 kHz sweep, white and pink noise, an impulse every second, and a left, right, both check. Choose the level (it starts at -20 dBFS), the channels and the output device. To test a device, patch its output into an input and press Listen. Mind your speakers and ears at high levels.

## Install it as an app

In Chrome or Edge, click **Install app** at the top of the page, or the install icon at the right of the address bar. Metrx then opens in its own window and works without a connection. It opens instantly from the copy on your computer and checks for an update in the background; the first launch after an update shows what changed. To send someone straight to the install offer, link to [opt-fx.com/metrx/#install](https://opt-fx.com/metrx/#install).

## Notes

- **Levels are in dBFS:** 0 is the loudest the input can be. The Levels bar shows the 300 ms RMS (solid) and the peak (lighter) with a hold marker. True peak also counts the highest point the wave reaches between samples.
- **Audio inputs do not pass DC,** so a steady level shows as a flat line at the centre of the scope.
- Choosing an output device for the generator needs a browser that supports it (Chrome and Edge do).

## Licence

GPL-3.0, see `LICENSE`.
