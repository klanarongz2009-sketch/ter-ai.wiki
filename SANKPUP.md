# SANKPUP: pictures from code

SANKPUP (since v0.11.0) makes a picture from a Thai or English prompt using code only. The name comes from the Thai word "สร้างภาพ" (make a picture).

**What it is, and what it is not.** SANKPUP is a workflow, not a native image model. A language model (or the built-in offline generator) writes SVG code. SANKPUP checks and cleans that code, renders it to PNG, and converts it to JPG when asked. No diffusion or pixel model draws anything. Everything runs locally: no cloud API, no account, no key.

```
prompt -> [Gemma 4, local]  or  [offline generator] -> SVG code -> sanitizer -> resvg -> PNG -> (Pillow) JPG
```

## Install and use

```bash
pip install "terai-router[sankpup] @ git+https://github.com/klanarongz2009-sketch/terai-router.git"         # offline generator + PNG/JPG
pip install "terai-router[sankpup-gemma] @ git+https://github.com/klanarongz2009-sketch/terai-router.git"   # plus local Gemma 4 (llama-cpp-python)

terai sankpup "แมวสีส้มนั่งบนดวงจันทร์" -o cat.png
terai sankpup "a red sailboat on the sea" --engine offline -o boat.jpg --seed 3
terai sankpup --pull                                   # Gemma 4 E2B, 3.35 GB, SHA-256 checked
terai sankpup "หุ่นยนต์ถือดอกไม้" --engine gemma -o robot.png --save-code --json
terai sankpup "ภูเขากับพระอาทิตย์ตก" --server http://127.0.0.1:11434/v1 --server-model gemma4:e2b   # Ollama or llama-server
terai sankpup --list-models
```

Options: `--engine auto|gemma|offline`, `--model`, `--server`, `--server-model`, `--size` (16 to 2048 px), `--format png|jpg|svg`, `--quality`, `--seed`, `--attempts`, `--timeout`, `--threads`, `--no-fallback`, `--save-code`, `--json`.

```python
from terai_router.sankpup import generate, save
art = generate("บ้านหลังเล็กกับต้นไม้สองต้น ตอนกลางคืน", engine="offline", seed=1)
save(art, "house.png", save_code=True)   # house.png and house.svg
```

## Engines

| Engine | What writes the SVG | Speed | Needs |
|---|---|---|---|
| `gemma` | Gemma 4, running on your machine through llama-cpp-python or a local OpenAI-compatible server | about 24 s per picture on 8 CPU cores (E2B) | weights (3.35 GB for E2B) |
| `offline` | Rules and vector templates in TER-AI, deterministic for a prompt and seed | instant | nothing |
| `auto` (default) | Gemma if llama-cpp-python is installed and the weights are already downloaded, otherwise offline | | |

If Gemma's code cannot be used, SANKPUP asks again once with the error message, then falls back to the offline generator (turn this off with `--no-fallback`). The result says which engine drew the picture and why it fell back.

Gemma 4 sizes: `e2b` (default, fits 8 GB RAM on CPU), `e4b`, `12b`, `26b-a4b`, `31b`, all Google's official QAT Q4_0 GGUF builds on Hugging Face. The larger ones need more RAM or a GPU. Weights are downloaded on first use into `~/.cache/terai/models` (or `$TERAI_MODELS_DIR`) and are never stored in the repository.

## Safety

Model output is untrusted. The sanitizer keeps only drawing elements and attributes and removes `script`, `foreignObject`, `image`, `use`, event handlers, external `url(...)`, `javascript:` and `data:` values; it rejects DOCTYPE and entities and caps size, element count and nesting depth. An unclosed local paint reference such as `url(#g` is closed, because renderers paint it black (this happened in the bench below).

## Measured

Gemma 4 E2B (QAT Q4_0 GGUF), 8 CPU cores, 8 GB RAM, no GPU, 12 prompts (6 Thai, 6 English), `eval/sankpup_gemma_bench.py`:

- Valid pictures: **11/12** (Thai 5/6, English 6/6). Valid means the code parses as XML, passes the sanitizer, renders, and the image is not one flat colour.
- The one failure (Thai, "ภูเขากับพระอาทิตย์ตก", mountains and sunset): the model put a full-canvas rectangle on top of the drawing, so the render is a single colour (failure type `blank_render`).
- Time per picture: p50 24.2 s, p95 49.1 s. Model load: 38 to 125 s.

Re-run with `python eval/sankpup_gemma_bench.py --model e2b`, summarize with `--summarize FILE.jsonl`.

## In the browser

The web demo's SANKPUP tab runs `docs/sankpup.js`, a JavaScript port of the offline generator. It produces byte-identical SVG to Python (688/688 checks in `eval/parity.py`) and can download PNG, JPG or the SVG code. Gemma is not used in the browser.

## Licenses

TER-AI code: MIT. Gemma 4 weights by Google: Apache License 2.0 ([Gemma 4 license](https://ai.google.dev/gemma/docs/gemma_4_license)), downloaded separately. llama-cpp-python: MIT. resvg-py: MIT (wraps resvg, Apache-2.0). Pillow: MIT-CMU.
