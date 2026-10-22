# MuML

MuML is the TER-AI music family. It has two released members: **MuML 1.0 WA** (in the browser, v0.12.0) and **MUML 1.0 HIQ** (real audio on a CPU, v0.13.0, [below](#muml-10-hiq-v0130)).

**MuML 1.0 WA** (MuML 1.0 Web Audio API) is the member that runs in the browser, released in **v0.12.0**: type a prompt in Thai or English, and it writes a short song and plays it with sounds synthesized by the Web Audio API.

**Important:** since v0.15.0 the notes come from the trained **MuML 1.0 network** (`muml-1.0-net`, [below](#muml-10-network-writer-v0150)). **Markov v1**, the seeded Markov chain that wrote the notes in v0.12.0, is only the fallback when the weights cannot load (or numpy is missing, in Python). Both use the MuML 1.0 token language and the same interface (prompt + seed in, MuML tokens out). The MuML tab says which note writer is in use.

## Use it in the browser

1. Open the [web demo](https://klanarongz2009-sketch.github.io/terai-router/) and go to the **MuML** tab.
2. Type a prompt, or tap one of the examples. You can give mood, style, BPM, key, meter and length:
   - `เพลงโฟล์คสนุกๆ จิ๊ก 30 วินาที`
   - `เพลงร็อกมันส์ๆ 140 bpm คีย์ E minor 30 วินาที`
   - `rock reel key of D 120 bpm 30 seconds`
   - `เพลงเศร้า วอลทซ์ คีย์ A minor 30 วินาที`
3. Pick **Style** (Auto, Folk or Rock), a **Seed** and the **Writer** (MuML 1.0 network, the default, or Markov v1), then press **Write** or **Play**. The same prompt, style, seed and writer always give the same song.
4. **Play** / **Stop**, or **Download .wav** (rendered with OfflineAudioContext) and **Download .mid** (Standard MIDI File, format 1, 24 ticks per quarter).

Everything runs in your browser: no server, no cloud API, no soundfont, no samples.

## Use it from Python

```python
from terai_router import muml_wa
song = muml_wa.generate("เพลงเศร้า วอลทซ์ คีย์ A minor 30 วินาที", seed=3, style="auto")   # writer="auto": the network when numpy and the weights are there
print(song["prompt"]["meter"], song["form"], song["note_writer"])   # 3/4 net x1 muml-1.0-net
# writer="markov" gives the Markov v1 fallback: 3/4 AB markov-v1
open("waltz.mid", "wb").write(muml_wa.to_midi(song))
```

Run `terai muml-wa --setup` once to download the network weights. Python is the reference. `docs/muml_wa_net.js` (MuML 1.0 network) and `docs/muml_wa.js` (Markov v1) give the same tokens, notes and `.mid` bytes. To render sample `.wav`/`.mp3` files with the real Web Audio API in headless Chromium: `python eval/muml_wa_render.py --out DIR`.

## How it works

- **Prompt reading:** style (folk, rock, jig, reel, waltz...), mood (happy, sad...), BPM, key and mode, meter and length, in Thai or English.
- **Note writer:** the MuML 1.0 network ([below](#muml-10-network-writer-v0150)).
- **Fallback note writer (Markov v1):** built from the MuML 1.0 training data (Nottingham folk tunes). Pitch is order-2 relative to the tonic, backing off to order-1; a chord is chosen per bar and a rhythm per whole bar; bar 7 of each part is V and each part ends on the tonic. Seeded with mulberry32, so it is repeatable.
- **Sound:**
  - Folk: fiddle-like lead (two detuned sawtooths, lowpass, delayed vibrato), strummed chords, oom-pah triangle bass.
  - Rock: distorted lead (WaveShaper, tanh, 4x oversampling), palm-muted power chords in eighth notes, square bass, a synthesized drum kit (kick, snare, hi-hat, crash).
  - A DynamicsCompressor on the master.

## Limits

- The MuML 1.0 network repeats almost no bars, so there are no clear AABB parts, and about a quarter of songs end on the tonic ([below](#muml-10-network-writer-v0150)). The Markov v1 fallback keeps long-range structure simple (AABB or AB).
- With Markov v1, length is rounded to whole 8-bar parts: 30 seconds asked as a jig gives 36.5 seconds. The network stops at the first bar line after the asked length.
- Folk is quieter than Rock (RMS about 0.10 vs 0.18 in the samples); there is no loudness normalization.

## Checks (v0.12.0)

- `eval/parity.py`, MuML WA: 55 prompts, 330/330 checks identical between JavaScript and Python, and the demo's table file equals `markov.json`.
- `tests/test_muml_wa.py` and `tests/test_muml_wa_js_parity.py` (228 JS vs Python cases, plus the table file and license checks). Full suite: 169 passed, 1 skipped.

## License (MuML 1.0 WA): code MIT, data GPL-3.0

- All code stays **MIT**, including `src/terai_router/muml_wa/__init__.py`, `docs/muml_wa.js` and `docs/index.html`.
- The note table is built from the Nottingham Music Database as cleaned by [jukedeck/nottingham-dataset](https://github.com/jukedeck/nottingham-dataset) (commit 0992bb6c; original ABC files: http://abc.sourceforge.net/NMD/). That dataset is GPL-3.0, so the table is **GPL-3.0** too.
- The table is kept in its own files: `src/terai_router/muml_wa/data/markov.json` (with a `license` entry) and `docs/muml_wa_table.js` (license header; the web page loads it as a separate file instead of inlining it). The full GPL-3.0 text is next to each file (`LICENSE-GPL-3.0.txt`). The table stores counts only (which pitch, chord and rhythm follows which); no tune is stored.
- If you share the table or a changed version, keep the attribution and the GPL-3.0 license. Details: `DATA_LICENSE` and `NOTICE` in the repo.

## MuML 1.0 network writer (v0.15.0)

Since [v0.15.0](https://github.com/klanarongz2009-sketch/terai-router/releases/tag/v0.15.0) MuML 1.0 WA writes notes with the trained MuML 1.0 network. Markov v1 is only the fallback.

- **Model.** Decoder-only transformer, 4 layers, d_model 256, 4 heads, context 512, 163 tokens, 3,332,352 parameters, trained from scratch on the Nottingham tunes (30 epochs, best val loss 1.3780). Weights `docs/muml-1.0-int8.bin` (int8, 3,421,372 bytes, val loss 1.3779), also attached to the release.
- **Browser.** `docs/muml_wa_net.js` runs the network in the page (no server). The MuML tab has a Writer choice (MuML 1.0 network / Markov v1); weights download once; if they fail, Markov v1 writes the song and the tab says so.
- **Python / CLI.** `terai muml-wa --setup` downloads and checks the weights; `--writer net|markov|auto`. Needs numpy.
- **Same song everywhere.** Seeded sampling (temperature 0.9, top-p 0.95, grammar mask, key guard) gives the same notes in Python and JavaScript.
- **Before/after** (10 prompts x 3 seeds): distinct 4-grams 0.757 -> 0.927, bars repeated 22.3% -> 1.2%, notes in key 97.6% -> 98.3%, ends on tonic 100% -> 26.7%, about 1.7 s per song in Python, 1.8 s for a 30-second waltz in the browser.
- **Limits.** Almost no repeated bars, so no clear AABB parts; about a quarter of songs end on the tonic; folk-trained, so Rock changes only the arrangement.
- **License.** Code MIT; weights learned from GPL-3.0 data, so GPL-3.0.

## MUML 1.0 HIQ (v0.13.0)

MUML 1.0 HIQ makes real audio: a Thai or English prompt (and optional lyrics) in, an .mp3 or .wav out, on a CPU with 8 GB RAM, free and offline after the first download. It is built on other open models; the weights are not fine-tuned and are **not stored in the repository**. A prompt adapter turns Thai prompts into English music tags (genre, Thai instruments such as phin and khaen, mood) and moves BPM, length, key and meter into their own fields.

```
pip install git+https://github.com/klanarongz2009-sketch/terai-router.git@v0.13.0
terai muml --hiq --setup        # once: downloads the GGUF weights, builds acestep.cpp and yue2.cpp (git, cmake, C++17)
terai muml --hiq --status
terai muml --hiq "Lo-fi hip hop, 85 BPM, 30 seconds" -o lofi.mp3
terai muml --hiq "เพลงป๊อปช้าๆ ตอนกลางคืน" --lyrics lyrics_th.txt -o night.mp3
terai muml --hiq --credits
```

ffmpeg is needed for .mp3 output and the fade-out.

### Engines (`--vocal-engine yue2|ace|split`)

| Song | Default engine | Time per 30 s (8 vCPU) | Songs may be used commercially? |
|---|---|---|---|
| Instrumental | ace: ACE-Step 1.5 turbo, 8 steps | about 4 min | Yes |
| English lyrics | ace: ace-lm, then ace-synth | about 6 to 7 min | Yes |
| Thai lyrics | yue2: YuE2-3B Q5_K_M sings the Thai script, 32 steps | about 15 min | **No** (CC-BY-NC-4.0) |
| Thai lyrics, `split` | ACE-Step instrumental + TTH Wayu speech per line, pitch-snapped, with ducking | about 6 min | **No** (Wayu is CC-BY-NC-4.0) |

### Options worth knowing

- `--fade-out SECONDS` (default 2.5, 0 = off): both engines stop at the requested length whether the song has ended or not; when the last 0.25 s is louder than -40 dB the CLI fades the end out (quadratic, ffmpeg).
- Song length for yue2: without `--duration`, it is sized from the lyrics; a 4-line song gets 90 s. A shorter `--duration` gives a warning. The replay request is kept in `<out>.yue2.json`.
- `--setup` checks for git, cmake and a C++ compiler before downloading, and finds a cmake installed by pip next to the venv's Python. `TERAI_MUML_HIQ_MODELS`, `TERAI_ACESTEP_BIN` and `TERAI_YUE2_BIN` point to your own folders or binaries.

### Results

Thai test song on yue2 without `--duration`: 24:53 wall time, peak RSS 2.93 GB, ended on its own at 50.6 s, CER 0.8598, 14 of 30 lyric words heard from all 4 lines. Split: CER 0.2430 (20/30), but speech, not singing. Full table: [[Evaluation]].

### Limits

- CPU only and slow: the 90 s Thai test song took about 25 minutes.
- Thai lyrics are only partly intelligible: CER 0.8598 is close to the 0.8131 floor of a song with no Thai at all.
- The yue2 score does not always plan every lyric section; the CLI reports which planned sections fit.
- No LoRA or fine-tuning yet.

### License (MUML 1.0 HIQ)

- TER-AI code: MIT.
- ACE-Step 1.5 weights: MIT; Qwen3-Embedding-0.6B: Apache-2.0; acestep.cpp and yue2.cpp: MIT. Instrumentals and English songs can be used commercially.
- YuE2-3B and YuE2-Vae weights: **CC-BY-NC-4.0**. Songs made with yue2 (the default for Thai lyrics) or split (Wayu voice) are **non-commercial only**; credit m-a-p (YuE2) or Paxa Labs / Wayu Research (Wayu). The CLI warns before each such render.
- Full text: `NOTICE` items 8 to 13 and the license table in the README.
