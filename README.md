# Creature Sound Generator

Generate creature-like sound effects for video games, right in your browser.

**▶ Try it live: https://flisnes.github.io/sound_generator/**

Everything runs client-side with the Web Audio API — no server, no build step, no dependencies. Pick a preset (Growl, Roar, Bark, Chirp, Gibberish…), tweak the synthesis parameters, hit **Mutate** to explore variations, and export your creation as a WAV file.

## How it works

Instead of raw oscillators, the synth uses a **source–filter voice model** — the same structure as a real animal's vocal apparatus:

- **Glottal pulse source** (Rosenberg model) with a *tension* parameter, from soft and breathy to pressed and buzzy
- **Organic irregularities**: per-cycle jitter and shimmer, slow pitch drift, and vibrato with fade-in
- **Growl and roughness** via subharmonic period-doubling and low-rate amplitude flutter — like a real larynx, not noise
- **Animated mouth**: vowel-to-vowel formant morphing, with a *creature size* control that scales the whole vocal tract
- **Breathiness**: aspiration noise gated by the glottal cycle
- **Syllables** with per-syllable pitch and formant variation — barks, yips, villager-style gibberish (optionally quantized to a musical scale)
- Smooth pitch arcs, soft saturation, echo

Plus presets, randomize, mutate (small variations around current settings), waveform + spectrogram plots, and one-click WAV export.

## Running locally

Just open `index.html` in a browser, or serve the folder:

    python -m http.server

## Original Jupyter notebook

The project started as an interactive Jupyter notebook (`sound_generator.ipynb`), which is still included:

    pip install numpy scipy matplotlib ipywidgets jupyter
    jupyter lab

Then run the first cell to set up the widgets.
