# TTH: Thai speech

TTH is the text-to-speech part of TER-AI, added in v0.10.0. The name comes from "TTS", with H for Thai. It reads a Thai or Thai-English message aloud. The core install of TER-AI stays dependency-free: the speech engines are optional extras.

## Install

```bash
# local engine Wayu + edge-tts fallback (Python 3.10+, pulls torch)
pip install "terai-router[tth] @ git+https://github.com/klanarongz2009-sketch/terai-router.git@v0.10.0"
# only the small online fallback (edge-tts)
pip install "terai-router[tth-edge] @ git+https://github.com/klanarongz2009-sketch/terai-router.git@v0.10.0"
terai tth --engines      # which engines are installed
```

The first Wayu run downloads the model weights from Hugging Face (`wayu-ai/wayu-paxa-tts-edge`, about 315 MB) into the Hugging Face cache. After that it works offline. The weights are never stored in this repository.

## Command line

```bash
terai tth "สวัสดีครับ/ค่ะ นี่คือ TTH ของ TER-AI" -o hello.wav
terai tth -f note.txt -o note.mp3              # from a UTF-8 file; .mp3 needs ffmpeg
echo "สวัสดี" | terai tth - -o hi.wav               # from stdin
terai tth --voice m_young_clear --speed 1.1 "..." -o out.wav
terai tth --engine edge "..." -o out.mp3       # force the online engine
terai tth --no-fallback "..."                  # fail instead of switching engine
terai tth --polite ครับ "ขอบคุณครับ/ค่ะ"       # how to say the ครับ/ค่ะ slash
terai tth --dry-run "TER-AI v0.10.0 ได้ 97.6% เวลา 14:05 น."   # print the chunks, make no audio
terai tth --json "..."                         # result as JSON (engine, voice, seconds, chunks)
terai tth --list-voices
terai chat --speak                             # speak every chat reply
```

`terai chat --speak` saves each reply as `~/.terai/tth/reply-001.wav`, `reply-002.wav` and so on (`--speak-dir` changes the folder) and plays it with the first player it finds: ffplay, paplay, aplay, afplay, mpv or termux-media-player (`--player CMD` picks one, `--player none` only saves). The transcript on stdout stays the same as without `--speak`.

## Python

```python
from terai_router.tth import TTH, prepare, chunk
r = TTH(voice='f_young_clear', speed=1.0).synthesize('12 × 7 = 84 ครับ/ค่ะ', 'out.wav')
r['engine'], r['voice'], r['seconds'], r['chunks'], r['fallback_used']
prepare('12 × 7 = 84 ครับ/ค่ะ', polite='ค่ะ')   # 'สิบสอง คูณ เจ็ด เท่ากับ แปดสิบสี่ ค่ะ'
```

## Engines

| | `wayu` (default) | `edge` (fallback) |
|---|---|---|
| Model | Wayu-Paxa-TTS-Edge: 82M open weights by Paxa Labs / Wayu Research, built on Kokoro | Microsoft Edge read-aloud voices |
| Runs | locally on CPU, 24 kHz mono | online: the text is sent to Microsoft |
| Voices | 12: `f_young_clear` (default), `f_young_bright`, `f_young_warm`, `f_teen_bright`, `f_mid_clear`, `f_mid_warm`, `f_elderly_soft`, `f_elderly_low`, `m_young_clear`, `m_teen_bright`, `m_mid_warm`, `m_elderly_deep` | `th-TH-PremwadeeNeural` (f), `th-TH-NiwatNeural` (m), `th-TH-AcharaNeural` (f) |
| License | weights CC-BY-NC-4.0 (non-commercial, attribution); inference code Apache-2.0 | edge-tts LGPL-3.0; Microsoft service terms |

- `--engine auto` (default) tries Wayu first and edge-tts second. If you give an edge-tts voice, edge-tts goes first.
- When the first engine is not installed or fails (for example no network for the first download), TTH switches to the other one and says so (`fallback_used`, and `skipped ...` on stderr). `--no-fallback` turns this off.
- A voice the engine does not have is swapped for that engine's voice of the same gender: `m_young_clear` becomes `th-TH-NiwatNeural` on edge-tts, and back.
- The ครับ/ค่ะ slash in TER-AI replies follows the voice gender unless you pass `--polite`.

## Text frontend

Before speaking, TTH rewrites the text the way it should be said. The rules are the same in Python (`src/terai_router/tth.py`) and JavaScript (`docs/tth.js`):

| Written | Spoken |
|---|---|
| `8,192`, `97.6`, `๑๒๓`, `-5` | แปดพันหนึ่งร้อยเก้าสิบสอง, เก้าสิบเจ็ดจุดหก, หนึ่งร้อยยี่สิบสาม, ลบห้า |
| `0812345678` (leading zero) | digit by digit |
| `14:05 น.` | สิบสี่ นาฬิกา ห้า นาที |
| `v0.10.0` | เวอร์ชัน ศูนย์จุดสิบจุดศูนย์ |
| `× ÷ = + − √ ^ %` and `3*4`, `9/3` | คูณ, หาร, เท่ากับ, บวก, ลบ, รากที่สองของ, ยกกำลัง, เปอร์เซ็นต์ |
| `กม.`, `ชม.`, `พ.ศ.`, `ม.4` | กิโลเมตร, ชั่วโมง, พุทธศักราช, มอสี่ |
| `TER-AI`, `TTH`, `Wikipedia`, `GitHub` | เธอเอไอ, ทีทีเอช, วิกิพีเดีย, กิตฮับ |
| Other acronyms (`GPU`, `API`) | Thai letter names: จีพียู, เอพีไอ |
| `[ค้นเว็บ] ... (ที่มา: Wikipedia ภาษาไทย "...", URL, CC BY-SA 4.0)` | จากการค้นเว็บ ... ที่มา วิกิพีเดีย ภาษาไทย |
| Links, emoji, quotes, brackets, markdown marks | dropped |

Other English words are left for the engine. Then the text is cut into chunks of at most 90 characters, at line breaks first and then at the spaces between Thai phrases. A long run with no space is cut where no Thai vowel or tone mark is split off. Wayu says each chunk separately with a 0.25 s pause between chunks (in a test on 2026-10-17 longer single chunks made it misread words).

## Web demo

The Chat tab of the [web demo](https://klanarongz2009-sketch.github.io/terai-router/) has a **Speak replies (TTH)** switch. It is off by default and the choice is saved in localStorage (`terai.chat.speak.v1`). When it is on, every reply is prepared by `docs/tth.js` and read by the browser's Web Speech API (lang `th-TH`) with a Thai voice already on the device. Nothing is downloaded or sent by the page. If the browser has no Web Speech API, the switch is disabled and says so. The voice depends on the device; the Wayu voice is only in the Python package.

## Checks

- `pytest`: 108 passed. 45 TTH tests run without a model or network: numbers, frontend rules, chunking, engine order and fallback with fake engines, WAV writing, CLI and `terai chat --speak`.
- `TERAI_TTH_REAL=1 pytest tests/test_tth_real.py`: real Wayu synthesis, checks a 24 kHz mono WAV between 2 and 20 seconds with ffprobe.
- `python eval/parity.py`: check 4 runs the Python and JavaScript frontends on 850 texts (the cases in `eval/tth_cases_v10.json` plus every chat eval reply) with both ครับ and ค่ะ: 1,700 of 1,700 identical.

## Licenses and attribution

- TER-AI code, including TTH: MIT.
- Wayu-Paxa-TTS-Edge weights: CC-BY-NC-4.0 by Paxa Labs / Wayu Research. Attribution required, no commercial use, plus the Wayu Research Acceptable Use terms. So audio made with the `wayu` engine is for non-commercial use only.
- wayu-tts inference code: Apache-2.0 (pinned commit in the `tth` extra).
- edge-tts: LGPL-3.0. It uses an online Microsoft service, which follows Microsoft's terms.
- The voices are synthetic. Do not present TTH audio as a recording of a real person.
- TTH does not use the Paxa Labs cloud API (Paxa TTS Flash).

Full attribution: [NOTICE](https://github.com/klanarongz2009-sketch/terai-router/blob/main/NOTICE).
