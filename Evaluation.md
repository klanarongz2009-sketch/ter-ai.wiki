# Evaluation

Every number below comes from a file in the repo or from a command run on v0.9.0 (commit c0e7367) on 2026-10-16.

## Intent router

From `eval/results_v07.json`:

| Set | File | Correct | Accuracy |
|---|---|---|---|
| Frozen test set | `eval/test_set.json` | 121/124 | 97.6% |
| Held-out set (built before training) | `eval/heldout_v07.json` | 111/112 | 99.1% |

More detail, subsets and the Typhoon comparison: [Router](Router).

## Chat

`python eval/chat_eval.py <file>`:

| Chat eval | Turns | Conversations |
|---|---|---|
| `eval/chat_eval_v08.json` (frozen, written before the Chat code) | 81/81 | 18/18 |
| `eval/chat_heldout_v08.json` (held out) | 37/37 | 14/14 |
| `eval/chat_regress_v08.json` (regressions for bugs fixed later) | 16/16 | 3/3 |

## Frozen files

`eval/SHA256SUMS` locks these files:

- `test_set.json`: `9312c04740192166de27f9cd9b43d25dd9893617223b330a0db869a109585dca`
- `heldout_v07.json`: `09619675cc391f761c5247d3795ed25565f64d80ff43fafb1132b16aacefdf70`
- `chat_eval_v08.json`: `be856046c49966e78e3da4bd835f78eb5a59607752b4fe983f688d0e57e463d4`
- `chat_heldout_v08.json`: `8e9cf49e748590248ff803b02e86a3628fa1e0ca31b76895d19c1cadfade0c97`

## Parity: JavaScript vs Python

The browser demo runs JavaScript ports (`docs/terai.js`, `docs/chat.js`, `docs/tth.js`). `python eval/parity.py` runs both versions on the same inputs with a fixed clock and seed. Output on 2026-10-21 (v0.13.0):

```
n=607 intent_diff=0 normalized_diff=0 max_confidence_diff=6.66e-16
chat chat_eval_v08.json: turns=88 identical=88 diff=0
chat chat_heldout_v08.json: turns=45 identical=45 diff=0
chat chat_regress_v08.json: turns=16 identical=16 diff=0
chat chat_parity_probe_v08.json: turns=641 identical=641 diff=0
chat total: turns=790 identical=790 diff=0
web (mocked) chat_web_v09.json: turns=24 identical=24 diff=0 web_answers=8
tth frontend: texts=850 checks=1700 identical=1700 diff=0
sankpup offline: prompts=172 checks=688 identical=688 diff=0
muml wa: prompts=55 checks=330 identical=330 diff=0
muml wa: docs/muml_wa_table.js matches markov.json and has the GPL-3.0 header: True
temmo remix: cases=42 identical=42 diff=0
```

- Router: 607 sentences, same intent and normalized text, max confidence difference 6.66e-16.
- Chat: 790/790 turns identical (the parity run counts every turn, including turns the chat eval does not score, so its turn counts differ from the table above).
- Web search, mocked: 24/24 turns identical. Both versions get the same recorded MediaWiki API responses (`eval/web_fixtures_v09.json`); one of the 8 conversations simulates being offline.
- TTH text frontend (v0.10): `prepare()` and `chunk()` in `docs/tth.js` vs `terai_router.tth` on 850 texts (36 cases in `eval/tth_cases_v10.json` plus every Python chat reply above) with both ครับ and ค่ะ: 1,700/1,700 identical. See [[TTH]].
- SANKPUP offline generator (v0.11): `generateSvg()` in `docs/sankpup.js` vs `terai_router.sankpup.offline` on 172 prompts (the 12 Gemma bench prompts, the TTH cases and the router test set) with seeds 0 to 3: 688/688 identical SVG. See [[SANKPUP]].
- MuML 1.0 WA (v0.12): `docs/muml_wa.js` vs `terai_router.muml_wa` on 55 prompts: 330/330 identical (prompt reading, tokens, notes and `.mid` bytes), and the demo's `docs/muml_wa_table.js` equals `markov.json`. See [[MuML]].
- MuML 1.0 network (v0.15.0): Python vs `docs/muml_wa_net.js` on 30 cases: 30/30 identical (tokens, notes, `.mid` bytes). Markov v1 parity still 330/330.
- Temmo remix rules (prototype, not released): 42/42 cases identical between the browser and the server.

## MUML 1.0 HIQ (v0.13.0)

Measured 2026-10-21 on 8 vCPU, 8 GB RAM, no GPU, with `/usr/bin/time -v`. Thai test song: 4 lyric lines, seed 42. CER uses the Thai ASR `airesearch/wav2vec2-large-xlsr-53-th` on the mixed song (music not separated), so it is a rough intelligibility signal, not a lyrics score.

| Run | Wall time | Peak RSS | CER | Lyric words heard |
|---|---|---|---|---|
| yue2, no `--duration` (90 s planned; ended on its own at 50.6 s, 2.5 s fade-out) | 24:53 | 2.93 GB | 0.8598 | 14/30, from all 4 lines |
| yue2, `--duration 30` (before the fade-out fix, cut mid-phrase) | 14:03 | 2.93 GB | 0.9065 | 4/30 |
| split (ACE-Step instrumental + TTH Wayu speech, not singing) | 5:44 | 3.33 GB | 0.2430 | 20/30 |
| English song on ACE-Step (floor: no Thai in it) | - | - | 0.8131 | 3/30 |

- Fade-out on the 90 s run: the last 0.25 s went from -23.8 dB to -73.1 dB.
- Clean-machine `--setup`: yue-synth built in 36 s; the downloaded GGUF files match the reference SHA-256.
- `python eval/muml_hiq_bench.py` renders the test prompts (needs `--setup` first). More tables: `docs/MUML-HIQ.md` in the repo.

## TERM AI (v0.14.0, limited-time trial)

The TER-AI-0.5 intent model inside TERM AI: leave-one-out 101/149 (67.8%) on its 149 training sentences (`python -m terai_router.term_ai.intent_model eval`). No held-out set exists for this model. The model file is byte-identical to the 2026-10-10 original and the tests rebuild it exactly from its data. See [[TERM-AI]].

## TERAI1BETA (v0.16.0)

`python eval/brain_eval.py --engine both` on `eval/terai1beta_cases_v15.json` (52 cases), Gemma 4 E2B Q4_0, 4 threads, busy CPU:

| | Rule chat | TERAI1BETA |
|---|---|---|
| Answer correct (30) | 22/30 | 30/30 |
| Hallucination (52) | 1/52 | 1/52 |
| "I don't know" with no source (10) | 9/10 | 9/10 |
| Varied small talk (12) | 6/12 | 12/12 |
| Latency p50 / p95 | under 1 ms | 15.9 s / 46.2 s |
| Peak RAM | 84 MB | 4.7 GB |

`python eval/vision_eval.py` on 12 images in `eval/vision/` (14 checks): text CER mean 0.150 (Thai 0.165), 4/8 exact; questions 5/6 (wrong: highest month in a bar chart); 35.8 s per image (p50); peak RAM 4.9 GB.

## Unit tests

```
$ PYTHONPATH=src pytest -q
367 passed, 6 skipped in 74.77s
```

The 6 skipped tests make real speech or run real models and are opt-in.

Test files: `test_chat.py`, `test_chat_js_parity.py`, `test_cli.py`, `test_model.py`, `test_normalizer.py`, `test_sankpup.py`, `test_sankpup_js_parity.py`, `test_tth.py`, `test_tth_js_parity.py`, `test_tth_real.py`, `test_websearch.py`. The web search tests mock the network. The TTH tests need no model; `test_tth_real.py` makes real Wayu speech and runs only with `TERAI_TTH_REAL=1` (the skipped one).

## Run it yourself

```
pip install -e ".[dev,train]"
pytest
python eval/parity.py                                   # needs Node.js for the JavaScript side
python eval/chat_eval.py eval/chat_eval_v08.json
python training/evaluate.py
```
