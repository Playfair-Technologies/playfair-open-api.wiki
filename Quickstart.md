# ⚡ Quickstart

30 seconds. No signup, no key.

## 1️⃣ Fetch the live feed

```bash
curl https://www.playfairapp.com/markets/data.json
```

You get one JSON document: `generated_at`, `predictions` (the scored calls), `prices` (the tape each call is judged against), and `books` (per-ticker price series with calls pinned).

## 2️⃣ Read a prediction

```json
{
  "prediction": "Costco wins back its $30 dividend in 3 days: record at 1,123?",
  "speaker": "EdoLab-Markets",
  "sentiment": "Bullish",
  "ticker": "COST",
  "strategy": "Long",
  "date": "2026-11-29T18:06:07Z",
  "source": "tradingview",
  "url": "https://www.tradingview.com/chart/COST/ND6lTvS5-Costco-wins-back-its-30-dividend-in-3-days-record-at-1-123/"
}
```

Every field is defined in the [[Data Dictionary]].

## 3️⃣ Try it in your language

- 🐚 [curl examples](https://github.com/Playfair-Technologies/playfair-open-api/blob/main/examples/curl.sh)
- 🟨 [JavaScript](https://github.com/Playfair-Technologies/playfair-open-api/blob/main/examples/javascript.js)
- 🐍 [Python](https://github.com/Playfair-Technologies/playfair-open-api/blob/main/examples/python.py)

## ⏭️ Next

- [[Endpoints]] — filter by ticker, trader, and streaks
- [[Scoring]] — how correctness is decided
- 🛠️ [Playground](https://www.playfairapp.com/developers) — run it in your browser
