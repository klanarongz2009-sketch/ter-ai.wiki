# Chat

`Chat` keeps one conversation: facts about the user, the history and the context for follow-ups. There is no language model inside. Every reply comes from a rule-based step, and the steps are tried in this order until one answers:

1. forget (erase the memory)
2. memory questions ("ผมชื่ออะไร", "จำอะไรเกี่ยวกับผมได้บ้าง")
3. new facts the user tells it
4. greeting, thanks, help, "who are you", chat statistics
5. date and time
6. random (numbers, dice, coin)
7. text tools (count characters, reverse, upper case)
8. calculator
9. unit conversion
10. follow-ups ("เล่าต่อ")
11. small talk
12. the Thai Wikipedia knowledge pack (and web search, if turned on)
13. the intent router
14. "I don't know" (ไม่รู้ / ไม่มีข้อมูล)

## Use it

Python:

```
from terai_router import Chat

c = Chat(path='session.json')      # memory is saved to this file after every turn
c.reply('ผมชื่อบอส')               # 'ยินดีที่ได้รู้จักครับ/ค่ะ คุณบอส ผมจำชื่อไว้แล้ว'
c.reply('12*7')                    # '12 × 7 = 84'
c.reply('แล้ว 5 ล่ะ')               # '12 × 5 = 60'
c.facts                            # {'name': 'บอส', ...}
c.forget()                         # erase every fact and the history
```

`Chat(now=..., seed=...)` fixes the clock and the random seed; the tests and evals run this way. `Chat(web=True)` and `Chat(web=True, searx=URL)` turn on [Web Search](Web-Search).

Command line:

```
terai chat                         # session in ~/.terai/session.json
terai chat --session s.json        # another session file
terai chat --reset                 # start from an empty memory
terai chat --web                   # opt-in web search
```

## Memory

- The session is a JSON file, saved after every turn, so the memory survives a restart.
- Facts it keeps: name, age, where the user lives, school grade, likes, dislikes, plans, and other key-value facts the user states.
- History: the last 200 turns (older turns are dropped).
- "ลืมทั้งหมด" or `c.forget()` erases every fact and the history.
- "คุยกันไปกี่ครั้งแล้ว" reports how many messages were exchanged and how many facts it holds.

## Tools

- **Calculator:** expressions such as `(3+4)*2`, percentages ("15% ของ 200"), square roots ("รากที่สองของ 144"), and follow-ups that change one number ("แล้ว 5 ล่ะ").
- **Date and time:** the current time and date, and date arithmetic ("อีก 10 วันเป็นวันที่เท่าไร").
- **Unit conversion:** length (km, m, cm, mm, mile, inch, foot, yard), mass (kg, g, pound, ounce, tonne), volume (L, mL, gallon), time (second to week) and temperature (Celsius, Fahrenheit, Kelvin). Thai and English unit names both work: "100 กิโลเมตรเป็นกี่ไมล์".
- **Random:** random numbers, dice, coin flips.
- **Text tools:** count characters, reverse, upper case.

## Knowledge answers

Questions such as "ดาวอังคารคืออะไร" are answered from the bundled [Knowledge Pack](Knowledge-Pack) of 8,192 Thai Wikipedia articles. Every answer ends with the article title and "CC BY-SA 4.0". You can ask a follow-up ("มัน...", "เล่าต่อ"). The pack has no live data, so questions about prices, news or today's results get an honest "no data" reply unless web search is on.

Real output (v0.8.0):

```
you> ดาวอังคารคืออะไร
terai> ดาวอังคาร เป็นดาวเคราะห์ลำดับที่สี่จากดวงอาทิตย์ และยังเป็นที่รู้จักในชื่อ "ดาวเคราะห์แดง" ... (ที่มา: Wikipedia ภาษาไทย "ดาวอังคาร", CC BY-SA 4.0)
you> ซาบาริโนวาลิกซ์คืออะไร
terai> ผมไม่รู้ครับ/ค่ะ ในความรู้ที่ผมมี (Wikipedia ภาษาไทย 8,192 บทความ) ไม่มีข้อมูลที่ตอบคำถามนี้ได้ ผมเลยไม่เดา
```

## Quality

The chat evals pass 81/81, 37/37 and 16/16 turns; see [Evaluation](Evaluation).
