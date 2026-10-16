# Router

The intent router reads one message and returns what the user wants: one of 15 intents, a confidence score and the message with common typos fixed. It reads one message at a time and keeps no history.

## Intents

| Intent | Meaning |
|---|---|
| `greet` | greeting (สวัสดี, hello) |
| `help` | asks how to use it, the commands or the menu |
| `time` | asks the time, date, day, month or year |
| `get_name` | asks what the user's own name is |
| `set_name` | tells its own name, or asks to be called by a new name |
| `calc` | asks for a calculation |
| `random` | asks for a random number or a random pick |
| `stats` | asks for chat statistics |
| `forget` | asks to erase the memory or reset |
| `who` | asks who the bot is or who made it |
| `thanks` | thanks or praise |
| `fix` | says something is wrong, asks to fix, redo or undo |
| `go_on` | tells it to continue, start, OK, do it |
| `refuse` | refuses, cancels, stops |
| `status` | asks about progress or status, "is it done", logs |

The meanings come from the intent list given to the Typhoon baseline in `bench/bench_typhoon.py`.

## Model

File: `src/terai_router/data/model.json` (1,101,660 bytes). Metadata in that file:

- version 0.7.0 (unchanged in v0.8.0 and v0.9.0)
- 32,604 training rows
- 32,367 features after pruning (44,515 before), minimum count 2, L2 3e-05

How it works:

1. A normalizer fixes common Thai typos and speech-to-text errors: context rules, a guarded typo table (`typo_pairs.json`) and repeated-character collapse.
2. Character n-gram features are read from the raw text, the normalized text and a phonetic skeleton.
3. A small linear model with 8-bit weights scores the 15 intents, and a softmax gives the confidence.

`route(text)` returns `intent`, `confidence`, `normalized`, `coverage` (share of known features) and `ranking`. On the command line, `--threshold` prints `unknown` below a confidence you choose.

## Accuracy

From `eval/results_v07.json` (written by `python training/evaluate.py`):

| Set | Correct | Accuracy |
|---|---|---|
| Frozen test set `eval/test_set.json` | 121/124 | 97.6% |
| Held-out set `eval/heldout_v07.json` | 111/112 | 99.1% |

Test set by subset: old clean 33/36, new clean 20/20, real user messages 13/13, profile typos 11/11, pattern typos 44/44. Held-out by subset: clean 60/61, typo 45/45, real new 6/6.

The three test-set errors are all English inputs: "what is my name" (predicted `set_name`), "do you know my name" (predicted `who`) and "pick a number" (predicted `set_name`). English support is planned for v1.0; see [Roadmap](Roadmap).

Mean latency per message on one CPU thread, from the same file: 0.241 ms on the test set and 0.308 ms on the held-out set.

## Compared with a 1B general model

From `bench/typhoon_results.json`: `typhoon-ai/llama3.2-typhoon2-1b-instruct` (revision 7513a054, float32, 1,235,814,400 parameters), zero-shot, greedy decoding, at most 6 new tokens, 8 CPU threads.

| | TER-AI v0.7.0 | Typhoon2 1B instruct |
|---|---|---|
| Test set | 121/124 (97.6%) | 55/124 (44.4%, 14 unparsed) |
| Held-out set | 111/112 (99.1%) | 62/112 (55.4%, 14 unparsed) |
| Mean latency, test set | 0.241 ms (1 thread) | 2,325.1 ms (8 threads) |
| Size | 1.1 MB | 2,488,910,116 bytes download |

## Test-set rules

The test set is frozen: its SHA-256 is in `eval/SHA256SUMS` (`9312c047...`) and it is never used for training. `training/leak_check.py` reports the closest training sentence for each test sentence.
