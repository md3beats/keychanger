# KeyShift

KeyShift is a single-file browser app for loading an audio sample, analyzing its estimated original key, transposing it to a target key, fine-tuning pitch, viewing the waveform, and exporting the edited audio as a WAV file.

## Features

- Drag-and-drop or click-to-browse audio upload
- Canvas waveform with clickable seeking
- Play, pause, skip back, and skip forward controls
- Automatic original key estimate with confidence label
- 12 chromatic target key buttons
- Major/minor display toggle
- Fine-tune slider from -100 to +100 cents
- WAV export using the selected key and fine-tune settings
- Fully self-contained in `index.html`

## Run Locally

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8765
```

Then visit:

```text
http://127.0.0.1:8765
```

## GitHub Pages

This project can be deployed directly with GitHub Pages because it has no build step.

1. Create a new GitHub repository.
2. Upload `index.html` and this `README.md`.
3. In the repository settings, enable GitHub Pages from the main branch.

## Note On Pitch

KeyShift uses Web Audio `playbackRate`, so pitch and playback speed change together, similar to turntable-style transposition.
