# MuML

MuML is the TER-AI music family. **MuML 1.0 WA** (MuML 1.0 Web Audio API) is the member that runs in the browser, released in **v0.12.0**: type a prompt in Thai or English, and it writes a short song and plays it with sounds synthesized by the Web Audio API.

**Important:** in v0.12.0 the notes come from **Markov v1**, a seeded Markov chain. It is **not** the trained MuML 1.0 model yet. Markov v1 uses the MuML 1.0 token language and the same interface (prompt + seed in, MuML tokens out), so the trained model can replace it later. The MuML tab says which note writer is in use.

## Use it in the browser

1. Open the [web demo](https://klanarongz2009-sketch.github.io/terai-router/) and go to the **MuML** tab.
2. Type a prompt, or tap one of the examples. You can give mood, style, BPM, key, meter and length:
   - `เพลงโฟล์คสนุกๆ จิ๊ก 30 วินาที`
   - `เพลงร็อกมันส์ๆ 140 bpm คีย์ E minor 30 วินาที`
   - `rock reel key of D 120 bpm 30 seconds`
   - `เพลงเศร้า วอลทซ์ คีย์ A minor 30 วินาที`
3. Pick **Style** (Auto, Folk or Rock) and a **Seed**. The same prompt, style and seed always give the same song.
4. **Play** / **Stop**, or **Download .wav** (rendered with OfflineAudioContext) and **Download .mid** (Standard MIDI File, format 1, 24 ticks per quarter).

Everything runs in your browser: no server, no cloud API, no soundfont, no samples.

## Use it from Python

```python
from terai_router import muml_wa
song = muml_wa.generate("เพลงเศร้า วอลทซ์ คีย์ A minor 30 วินาที", seed=3, style="auto")
print(song["prompt"]["meter"], song["form"], song["note_writer"])   # 3/4 AB markov-v1
open("waltz.mid", "wb").write(muml_wa.to_midi(song))
```

Python is the reference. `docs/muml_wa.js` gives the same prompt reading, tokens, notes and `.mid` bytes. To render sample `.wav`/`.mp3` files with the real Web Audio API in headless Chromium: `python eval/muml_wa_render.py --out DIR`.

## How it works

- **Prompt reading:** style (folk, rock, jig, reel, waltz...), mood (happy, sad...), BPM, key and mode, meter and length, in Thai or English.
- **Note writer (Markov v1):** built from the MuML 1.0 training data (Nottingham folk tunes). Pitch is order-2 relative to the tonic, backing off to order-1; a chord is chosen per bar and a rhythm per whole bar; bar 7 of each part is V and each part ends on the tonic. Seeded with mulberry32, so it is repeatable.
- **Sound:**
  - Folk: fiddle-like lead (two detuned sawtooths, lowpass, delayed vibrato), strummed chords, oom-pah triangle bass.
  - Rock: distorted lead (WaveShaper, tanh, 4x oversampling), palm-muted power chords in eighth notes, square bass, a synthesized drum kit (kick, snare, hi-hat, crash).
  - A DynamicsCompressor on the master.

## Limits

- The notes come from a Markov chain, not the MuML 1.0 network, so long-range structure is simple (AABB or AB).
- Length is rounded to whole 8-bar parts: 30 seconds asked as a jig gives 36.5 seconds.
- Folk is quieter than Rock (RMS about 0.10 vs 0.18 in the samples); there is no loudness normalization.

## Checks (v0.12.0)

- `eval/parity.py`, MuML WA: 55 prompts, 330/330 checks identical between JavaScript and Python, and the demo's table file equals `markov.json`.
- `tests/test_muml_wa.py` and `tests/test_muml_wa_js_parity.py` (228 JS vs Python cases, plus the table file and license checks). Full suite: 169 passed, 1 skipped.

## License: code MIT, data GPL-3.0

- All code stays **MIT**, including `src/terai_router/muml_wa/__init__.py`, `docs/muml_wa.js` and `docs/index.html`.
- The note table is built from the Nottingham Music Database as cleaned by [jukedeck/nottingham-dataset](https://github.com/jukedeck/nottingham-dataset) (commit 0992bb6c; original ABC files: http://abc.sourceforge.net/NMD/). That dataset is GPL-3.0, so the table is **GPL-3.0** too.
- The table is kept in its own files: `src/terai_router/muml_wa/data/markov.json` (with a `license` entry) and `docs/muml_wa_table.js` (license header; the web page loads it as a separate file instead of inlining it). The full GPL-3.0 text is next to each file (`LICENSE-GPL-3.0.txt`). The table stores counts only (which pitch, chord and rhythm follows which); no tune is stored.
- If you share the table or a changed version, keep the attribution and the GPL-3.0 license. Details: `DATA_LICENSE` and `NOTICE` in the repo.
