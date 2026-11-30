# 📖 Data dictionary

Every field on a prediction record, in plain words. 😊

| Field | Meaning |
|---|---|
| `prediction` | The call, as a headline ✍️ |
| `quote` | What they actually said, verbatim 🗣️ |
| `speaker` | Who made the call 🧑‍💼 |
| `sentiment` | `Bullish` 🐂 or `Bearish` 🐻 |
| `company` | The company or asset name |
| `ticker` | The market symbol, e.g. `NVDA` |
| `strategy` | `Long` or `Short` |
| `asset_class` | Stocks, Crypto, Forex, Commodities… |
| `date` | When the call was made (UTC) 🕐 |
| `source` | Always `Playfair History` — Playfair's own verified record; origins are never labelled |
| `entry` | Price at the moment of the call (first close on/after the call date). `null` until priced ⏳ |
| `target` | The caller's stated target, if they gave one 🎯 |
| `stop` | The caller's stated stop, if they gave one 🛑 |

## 👤 One person, one record

Playfair merges all of a person's calls into a **single record** under their name. The public data **never labels where a call was first published** — the only source ever named is `Playfair History`, and no platform, channel, or origin fields exist on a public record. What you get is the person and their track record. 🏆

## 📏 How scoring works

A call counts as **correct** when the price moves **≥ 5% in the called direction within one week**. The record never changes after the fact — no edits, no deletes, no hiding. ✅