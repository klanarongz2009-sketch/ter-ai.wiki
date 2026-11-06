# TER-AI wiki

TER-AI (`terai-router`) is a small Thai language toolkit that runs fully offline on CPU. The intent router and the rule chat have no runtime dependencies; the optional chat model TERAI1BETA (v0.16.0) adds a local Gemma 4 model. Made with Sesame.

It has two parts:

- **Intent router.** Reads one Thai (or Thai-English) message, fixes common typos and speech-to-text errors, and returns one of 15 intents with a confidence score. Model v0.7.0, 1.1 MB, 97.6% (121/124) on the frozen test set.
- **Chat** (since v0.8.0). An offline Thai chat that answers with real tools (calculator, date and time, unit conversion, random), answers knowledge questions from a bundled Thai Wikipedia pack (8,192 articles) with the source named, remembers what the user tells it, and says it does not know instead of guessing. Since v0.9.0 it can also search Wikipedia, but only when you turn that on. Since v0.16.0 the optional model **TERAI1BETA** (local Gemma 4 E2B on CPU) writes the replies, with the rules as its tools, a grounding check and image reading (`terai chat --image`, `terai vision`); without it the chat is the rule chat. CLI only.
- **TTH** (since v0.10.0). Thai text-to-speech: `terai tth "ข้อความ" -o out.wav`, `terai chat --speak`, and a Speak replies switch in the web demo. Local engine Wayu-Paxa-TTS-Edge (open weights by Paxa Labs, CC-BY-NC-4.0, non-commercial) with edge-tts as the online fallback; both optional. See [[TTH]].
- **SANKPUP** (since v0.11.0). Pictures from code: a local Gemma 4 model (or a built-in offline generator) writes SVG, which is sanitized and rendered to PNG or JPG. A workflow, not an image model; local only, no cloud API. `terai sankpup "แมวสีส้มนั่งบนดวงจันทร์" -o cat.png`. See [[SANKPUP]].

- **MuML 1.0 WA** (since v0.12.0). Music in the browser: a Thai or English prompt becomes a short Folk or Rock song, played with the Web Audio API, downloadable as `.wav` and `.mid`. Since v0.15.0 the notes come from the trained MuML 1.0 network (`muml-1.0-net`); Markov v1 is only the fallback when the weights cannot load. Code MIT, note table GPL-3.0 (built from the Nottingham dataset). See [[MuML]].
- **MUML 1.0 HIQ** (since v0.13.0). Real audio on a CPU: `terai muml --hiq "prompt" [--lyrics file] -o song.mp3` makes an .mp3 or .wav from a Thai or English prompt. ACE-Step 1.5 (MIT) for instrumentals and English songs, YuE2-3B (CC-BY-NC-4.0, non-commercial) for Thai lyrics; weights download once with `terai muml --hiq --setup`, none are in the repo. Slow on CPU, Thai lyrics only partly intelligible. See [[MuML]].
- **TERM AI** (v0.14.0, **limited-time trial until 2027-01-01 00:00:00 Asia/Bangkok, UTC+7**). The original Terminal AI that TER-AI grew from: `terai term` runs the Thai terminal chatbot of 2026-10-10 (rules plus the TER-AI-0.5 intent model) as it was. At the cutoff it refuses to run (exit code 3) and it will be removed from the repository. See [[TERM-AI]] and the pinned [announcement](https://github.com/klanarongz2009-sketch/terai-router/issues/6).

Current version: **0.18.0-rc1** (repository, release candidate). New in it: **Tagentic1** (beta), a thinking + agentic model with a Telegram bot; see [[Tagentic1]] and the [Tagentic telegram bot community](https://github.com/klanarongz2009-sketch/ter-ai/discussions/categories/tagentic-telegram-bot-community). Chat model: **TERAI1BETA**.

## Versioning

The repository version and the model versions are separate.

- **Repository (package):** `0.X.Y`, moves with every release. The repository's own 1.0 criteria are unchanged.
- **Model id:** each model has its own name and version. A package release never changes a model id, and the "1.0" in a model id is not the repository's 1.0. MuML 1.0 was the first model with its own id (v0.15.0); v0.16.0 wrote the rule down in `src/terai_router/versions.py`.

| Model id | What it is | Since |
|---|---|---|
| TERAI1BETA | Chat model: local Gemma 4 E2B writes the replies, TER-AI's rules are its tools, reads images | v0.16.0 |
| MuML 1.0 | Note writer behind MuML 1.0 WA (network `muml-1.0-net` since v0.15.0) | v0.12.0 |
| MUML 1.0 HIQ | Text-to-music audio | v0.13.0 |
| Temmo 1.0 | Game maker (prototype, not released) | - |
| TER-AI-0.5 | Intent model inside TERM AI (limited-time trial) | v0.14.0 |

`terai --version` prints `terai-router 0.16.0 / model TERAI1BETA`; `terai models` lists every model id.

The name: TER comes from the Thai word "เธอ" (you), and it works both ways. TER-AI calls the user เธอ, and the user calls TER-AI เธอ.

## Links

- Repository: https://github.com/klanarongz2009-sketch/terai-router
- Live demo: https://klanarongz2009-sketch.github.io/terai-router/
- README: https://github.com/klanarongz2009-sketch/terai-router#readme
- Issues (ask GET IDEAS for ideas): https://github.com/klanarongz2009-sketch/terai-router/issues

## Pages

- [Getting Started](Getting-Started): install and the `terai` commands
- [Chat](Chat): `terai chat`, memory, tools, knowledge answers
- [Router](Router): the 15 intents, the model, accuracy
- [Web Demo](Web-Demo): the browser page, offline use, the Web search switch
- [Web Search](Web-Search): opt-in Wikipedia search and what is sent
- [Knowledge Pack](Knowledge-Pack): the Thai Wikipedia data and its license
- [Evaluation](Evaluation): test sets, parity checks, test counts
- [GET IDEAS](GET-IDEAS): the ideas bot on GitHub Issues
- [History](History): the full history of TER-AI, from the first terminal chatbot to v0.13.0
- [Roadmap](Roadmap): what is done and what comes next
- [Domain](Domain): terai.eu.org
- [FAQ](FAQ)

## License

Code: MIT. The knowledge pack (`src/terai_router/data/knowledge_th.json`) is adapted from Thai Wikipedia and is licensed under CC BY-SA 4.0; see [Knowledge Pack](Knowledge-Pack) and `DATA_LICENSE`.
