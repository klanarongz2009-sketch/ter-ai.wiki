# Web Search

Added in v0.9.0. Chat is offline by default; web search is opt-in.

## Turn it on

```
terai chat --web
terai chat --web --searx https://searx.example.org   # also ask your own SearXNG instance
```

`--searx` turns on `--web` by itself.

```python
from terai_router import Chat
c = Chat(web=True)                                   # or Chat(web=True, searx='https://searx.example.org')
```

In the browser: the **Web search (Wikipedia)** switch in the chat; see [Web Demo](Web-Demo).

## How it decides

- The [Knowledge Pack](Knowledge-Pack) answers first when it has a confident match. The web is used only when the pack has no answer, or when the question asks for something current (ปัจจุบัน, ล่าสุด, ตอนนี้, current, latest, now), where the pack may be out of date.
- Sources, in order, stopping at the first good result:
  1. Thai Wikipedia
  2. English Wikipedia
  3. your SearXNG instance, if you set one (command line only)
- Wikipedia is queried through the MediaWiki API (search plus article intro in one request), free and with no API key. The command line sends a descriptive User-Agent; the browser uses `origin=*` for CORS.
- The sources are data only. TER-AI ranks the results and picks the passage itself, by character-trigram coverage of the question. A result must contain at least 60% of the question's trigrams (`MIN_COVER = 0.6` in `src/terai_router/websearch.py`), otherwise it is dropped. That is why a made-up word still gets "I don't know".
- Passages are cut only where a new clause can start (never at ๆ, ฯ, an open bracket, a number or a linking word such as และ, หรือ, คือ, ซึ่ง). Thai has no sentence marks, so a cut can still split a name or a list now and then.
- Every web answer starts with `[ค้นเว็บ]` and names the source: article title, URL and license (Wikipedia text is CC BY-SA 4.0).
- Timeout: 5 seconds. Command-line cache: `~/.terai/webcache`, 24 hours, at most 200 files.
- Offline or an error: Chat falls back to the knowledge pack and says that the web search failed. It never guesses.

## Real output (v0.9.0, 2026-10-16)

```
$ printf 'ซาบาริโนวาลิกซ์คืออะไร\nใครคือนายกรัฐมนตรีคนปัจจุบันของญี่ปุ่น\n' | terai chat --web --session /tmp/w.json
you> ซาบาริโนวาลิกซ์คืออะไร
terai> ผมไม่รู้ครับ/ค่ะ ในความรู้ที่ผมมี (Wikipedia ภาษาไทย 8,192 บทความ) ไม่มีข้อมูลที่ตอบคำถามนี้ได้ ค้น Wikipedia ไทยและอังกฤษแล้วก็ไม่พบบทความที่ตรงพอ ผมเลยไม่เดา
you> ใครคือนายกรัฐมนตรีคนปัจจุบันของญี่ปุ่น
terai> [ค้นเว็บ] นายกรัฐมนตรีญี่ปุ่น (อังกฤษ: Prime Minister of Japan) นายกรัฐมนตรีคนปัจจุบัน คือ ซานาเอะ ทากาอิจิ ดำรงตำแหน่งตั้งแต่ 21 ตุลาคม พ.ศ. 2568 (ที่มา: Wikipedia ภาษาไทย "นายกรัฐมนตรีญี่ปุ่น", https://th.wikipedia.org/wiki/นายกรัฐมนตรีญี่ปุ่น, CC BY-SA 4.0)
```

An answer is only as current as the Wikipedia article at the time of the search.

## What is sent

- Without `--web` (or with the browser switch off), TER-AI never opens a network connection for answers.
- With web search on, only the question (minus question words) is sent to th.wikipedia.org and en.wikipedia.org, and to your SearXNG instance if you set one.
- Never sent: the session, your name, your memory, the chat history.

## Known limits

- The ranking can pick a wrong article for some questions. For example, "ใครคือผู้ก่อตั้ง Linux" returned an article about TLWG, not the right answer. JavaScript and Python make the same mistake, because it comes from the ranking itself.
- The browser demo does not send the `Api-User-Agent` header, to avoid a CORS preflight.

## Tests

`tests/test_websearch.py` mocks the network: a test that tries a real connection fails. `eval/parity.py` feeds the same recorded Wikipedia API responses (`eval/web_fixtures_v09.json`) to `docs/chat.js` and to the Python `Chat` for the 8 conversations in `eval/chat_web_v09.json`, including one that simulates being offline: 24/24 turns identical. See [Evaluation](Evaluation).
