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

The browser demo runs JavaScript ports (`docs/terai.js`, `docs/chat.js`). `python eval/parity.py` runs both versions on the same inputs with a fixed clock and seed. Output on 2026-10-16:

```
n=607 intent_diff=0 normalized_diff=0 max_confidence_diff=6.66e-16
chat chat_eval_v08.json: turns=88 identical=88 diff=0
chat chat_heldout_v08.json: turns=45 identical=45 diff=0
chat chat_regress_v08.json: turns=16 identical=16 diff=0
chat chat_parity_probe_v08.json: turns=641 identical=641 diff=0
chat total: turns=790 identical=790 diff=0
web (mocked) chat_web_v09.json: turns=24 identical=24 diff=0 web_answers=8
```

- Router: 607 sentences, same intent and normalized text, max confidence difference 6.66e-16.
- Chat: 790/790 turns identical (the parity run counts every turn, including turns the chat eval does not score, so its turn counts differ from the table above).
- Web search, mocked: 24/24 turns identical. Both versions get the same recorded MediaWiki API responses (`eval/web_fixtures_v09.json`); one of the 8 conversations simulates being offline.

## Unit tests

```
$ pytest -q
63 passed in 5.11s
```

Test files: `test_chat.py`, `test_chat_js_parity.py`, `test_cli.py`, `test_model.py`, `test_normalizer.py`, `test_websearch.py`. The web search tests mock the network.

## Run it yourself

```
pip install -e ".[dev,train]"
pytest
python eval/parity.py                                   # needs Node.js for the JavaScript side
python eval/chat_eval.py eval/chat_eval_v08.json
python training/evaluate.py
```
