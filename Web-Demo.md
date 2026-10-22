# Web Demo

https://klanarongz2009-sketch.github.io/terai-router/

One self-contained page in dark mode. It has four tabs: a chat, the intent router, SANKPUP (since v0.11.0: pictures from code with the offline generator, download as PNG, JPG or SVG; see [[SANKPUP]]) and MuML (since v0.12.0: music with the Web Audio API, download as .wav or .mid; see [[MuML]]). Since v0.15.0 the MuML tab writes notes with the trained MuML 1.0 network (code inlined; weights `muml-1.0-int8.bin`, 3.4 MB, GPL-3.0, downloaded once on first write) and falls back to Markov v1, whose note table is loaded as a separate file (`docs/muml_wa_table.js`, GPL-3.0 data).

## What runs where

- Everything runs in your browser. There is no server behind the page; GitHub Pages only serves the files.
- **Router mode:** the model and `docs/terai.js` are inlined in `docs/index.html`, so the router works offline once the page is loaded.
- **Chat mode:** `docs/chat.js`, a JavaScript port of the Python `Chat`: tools, follow-ups, memory and knowledge answers.
- **Memory:** saved in your browser (localStorage key `terai.chat.session.v1`). The **Clear session** button erases it.
- **Knowledge pack:** `docs/knowledge_th.json` (11.9 MB; 2,782,344 bytes, about 2.8 MB, over the network with GitHub Pages gzip) is downloaded only the first time you ask a knowledge question.

The JavaScript and Python versions give the same answers; see the parity numbers in [Evaluation](Evaluation).

## Web search switch

Under the message box there is a **Web search (Wikipedia)** switch.

- It is **off by default**. Your choice is saved in localStorage (key `terai.chat.web.v1`) and stays after a reload.
- **Off:** the page makes no request except loading itself and the knowledge pack from GitHub Pages. The footer says: "nothing is sent anywhere unless you turn on Web search".
- **On:** for questions the pack cannot answer, or that ask for something current, only the question text (minus question words) goes from your browser to th.wikipedia.org and en.wikipedia.org. Your name, memory and chat history stay in your browser and are never sent.
- SearXNG is not available in the browser (most instances do not allow CORS); use the command line for that.
- The browser cache for web results lives only in the open page.

Details of the search: [Web Search](Web-Search).

## Rebuild

```
python docs/build_demo.py
```

GitHub Pages builds from the `docs/` folder on `main`.
