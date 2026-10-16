# FAQ

### Is there a language model inside?
No. The intent router is a small linear model (1.1 MB) and Chat is rule based: tools, memory, the Thai Wikipedia pack and, if you turn it on, Wikipedia search. It does not generate free text, which is why it says "I don't know" instead of guessing.

### Does it need the internet?
No. Everything runs offline on CPU. The network is used only when you turn on web search (`terai chat --web` or the switch in the demo). See [Web Search](Web-Search).

### What is sent when web search is on?
Only the question text (minus question words), to th.wikipedia.org and en.wikipedia.org, and to your SearXNG instance if you set one. Your name, memory and chat history are never sent.

### Does the model have a context window?
Not in the language-model sense. The intent router reads one message at a time. `Chat` keeps the conversation: the last 200 turns, the facts the user told it and the context for follow-ups such as "แล้ว 5 ล่ะ", saved to a JSON session file. There is no token limit.

### Can I download the model?
Yes. `pip install git+https://github.com/klanarongz2009-sketch/terai-router.git`, or download the repository. The model is one JSON file, `src/terai_router/data/model.json` (1.1 MB).

### How accurate is it?
97.6% (121/124) on the frozen test set and 99.1% (111/112) on the held-out set. A 1B general model asked zero-shot got 44.4% on the same test set. See [Router](Router) and [Evaluation](Evaluation).

### Does it understand English?
Only a little today: all three test-set errors are English sentences. English is the first language planned for v1.0; see [Roadmap](Roadmap).

### Why are some web answers wrong or cut oddly?
The ranking sometimes picks the wrong article, and Thai has no sentence marks, so a passage can be cut in the middle of a name. Every web answer names its source so you can check it. See the known limits in [Web Search](Web-Search).

### Can I use the knowledge pack in my own project?
Yes, under CC BY-SA 4.0: keep the attribution and share changes under the same license. See [Knowledge Pack](Knowledge-Pack).

### How do I suggest an idea or report a problem?
Open an issue: https://github.com/klanarongz2009-sketch/terai-router/issues. [GET IDEAS](GET-IDEAS) replies with ideas every hour at minute 15.

### What does the name mean?
TER comes from the Thai word "เธอ" (you). TER-AI calls the user เธอ, and the user calls TER-AI เธอ.
