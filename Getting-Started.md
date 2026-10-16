# Getting Started

## Install

```
pip install git+https://github.com/klanarongz2009-sketch/terai-router.git
```

From a local clone: `pip install .`

Python 3.9 or newer. No runtime dependencies. The package installs the `terai` command.

Check the version:

```
$ terai --version
terai-router 0.9.0
```

## Intent router on the command line

```
# intent, confidence, normalized text
terai "เส็ดหรือยัง"

# JSON with the top 3 intents
terai --json "ช้วยบวก 2+3"

# one result per input line
echo "ทำต่อ" | terai -

# interactive prompt (Ctrl-D to quit)
terai

# print 'unknown' below this confidence
terai --threshold 0.5 "..."
```

Example:

```
$ terai "เส็ดหรือยัง"
status  1.00  เสร็จหรือยัง
```

The `--json` output has `text`, `intent`, `confidence`, `normalized`, `coverage` and `top` (the top 3 intents with scores).

## Intent router in Python

```python
from terai_router import route

r = route("ช้วยบวก 2+3")
print(r["intent"], r["confidence"], r["normalized"])
# calc 0.9999 ช่วยบวก 2+3
```

`route()` returns `intent`, `confidence`, `normalized`, `coverage` (share of known features) and `ranking` (top intents with scores). More examples in `examples/`: `basic.py`, `bot_router.py`, `iot_switch.py`.

## Chat

```
terai chat                         # session in ~/.terai/session.json
terai chat --session s.json        # another session file
terai chat --reset                 # start from an empty memory
terai chat --web                   # opt-in web search (Wikipedia th, then en)
terai chat --searx URL             # also ask your own SearXNG instance (turns on --web)
```

Type `/quit` or `/exit`, or press Ctrl-D, to leave. Details: [Chat](Chat) and [Web Search](Web-Search).

## Development

```
pip install -e ".[dev,train]"
pytest                          # 63 tests
python eval/parity.py           # JS vs Python: router, chat, mocked web search
python eval/chat_eval.py eval/chat_eval_v08.json
python training/build_knowledge.py   # rebuild the Thai Wikipedia pack
python training/gen_data.py     # rebuild training rows
python training/train.py        # train
python training/evaluate.py     # accuracy and latency
python bench/bench_typhoon.py   # Typhoon comparison (downloads about 2.5 GB)
```

The `train` extra adds numpy and scipy; `dev` adds pytest. The installed package itself needs neither.
