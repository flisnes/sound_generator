# Creature Sound Generator

Generate creature-like sound effects for video games, right in your browser.

**▶ Try it live: https://flisnes.github.io/sound_generator/**

Everything runs client-side with the Web Audio API — no server, no build step, no dependencies. Pick a preset (Pikachu, Growl, Chirp, Laser…), tweak the synthesis parameters, hit **Mutate** to explore variations, and export your creation as a WAV file.

## Features

- Oscillator mixing (sine / saw / square), vibrato, tremolo, and FM
- Multi-segment pitch contours or classic frequency sweeps
- Formant filtering for vocal, creature-like timbres
- Scale quantization (major / minor / pentatonic / chromatic)
- ADSR envelope, echo, and noise
- Presets, randomize, and mutate (small variations around current settings)
- Waveform and spectrogram visualization
- One-click WAV export

## Running locally

Just open `index.html` in a browser, or serve the folder:

    python -m http.server

## Original Jupyter notebook

The project started as an interactive Jupyter notebook (`sound_generator.ipynb`), which is still included:

    pip install numpy scipy matplotlib ipywidgets jupyter
    jupyter lab

Then run the first cell to set up the widgets.
