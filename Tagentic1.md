# Tagentic1 (beta)

Tagentic1 is TER-AI's thinking + agentic model on local Gemma 4 E2B (CPU). It thinks in short lines, uses tools, reads and edits files in a workspace, and asks before every write or run. **Beta**, released for the first time as the release candidate [v0.18.0-rc1](https://github.com/klanarongz2009-sketch/ter-ai/releases/tag/v0.18.0-rc1). Answers can be wrong; on an 8-vCPU machine without GPU the first reply after a model load takes about 1 to 3 minutes. Free, like everything in TER-AI.

## Run it

```sh
pip install "terai-router[llm] @ git+https://github.com/klanarongz2009-sketch/ter-ai.git@v0.18.0-rc1"
terai tagentic --setup
terai tagentic "hello"
```

## Telegram bot

`terai tagentic telegram` runs Tagentic1 as a Telegram bot with your own token from @BotFather. Owner chats get the full model with Allow / Deny buttons; every other chat and every group gets a public mode restricted in code (no `User.md` or `Memory.md`, only calculator, datetime, units and add_knowledge, per-chat limits). Every text the bot writes itself is English and starts with `[System]`; the model's replies are sent as written. Setup: [docs/TAGENTIC_TELEGRAM.md](https://github.com/klanarongz2009-sketch/ter-ai/blob/main/docs/TAGENTIC_TELEGRAM.md).

## Shared knowledge

`Knowledge.md` holds facts checked against real sources. Anyone can propose one with the `add_knowledge` tool or `/add` on Telegram; it waits in `Knowledge-inbox.md` until it is checked.

## Community and support

[Tagentic telegram bot community](https://github.com/klanarongz2009-sketch/ter-ai/discussions/categories/tagentic-telegram-bot-community) on GitHub Discussions: questions, bug reports, ideas. **Teemate**, an automated support assistant, may answer first; it follows the docs, can be wrong, and tags anything that needs a person for the maintainer. Add the `no-ai` label to a post for no automated reply. The maintainer is a boarding-school student and may answer late ([PROJECT_NOTICE](https://github.com/klanarongz2009-sketch/ter-ai/blob/main/PROJECT_NOTICE.md)).

## License

New Tagentic1 files from v0.18.0-rc1 (`telegram.py`, `knowledge.py` and their tests) are under the TER-AI License 1.0 (`LicenseRef-TER-AI-1.0`). Gemma 4 is Google's model under its own terms; TER-AI did not train it.
