# 📏 Scoring

How Playfair decides whether a call was right. The record never changes after the fact — no edits, no deletes, no hiding. ✅

## ✅ The bar

A call counts as **correct** when the price moves **≥ ????% in the called direction within one week** of the call.

- Bullish / Long: price up ≥ ????% within ???? days.
- Bearish / Short: price down ≥ ????% within ???? days.
****PRECISE SCORING METRICS TO COME IN THE MEANTIME MAKE YOUR OWN****

## 💵 Entry price

`entry` is the price at the moment of the call — the first close on or after the call date. It is `null` until the call is priced.

## 🏆 Streaks

A streak is consecutive correct calls by one predictor, newest first, judged by the bar above. Hot boards rank current correct streaks; cold boards rank current wrong streaks — being wrong in public is part of the record too.

> ⚠️ v0.1: the public feed does not carry a scored streak field yet — see [[Endpoints]] for what the playground returns in the meantime.
