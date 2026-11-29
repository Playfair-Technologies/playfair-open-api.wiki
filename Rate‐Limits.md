# 🚦 Rate limits

Simple rules, same for everyone. 😊

| Tier | Limit | How |
|---|---|---|
| Demo (no key) | 60 requests / minute | Just call it |
| Partner 🔑 | Higher, agreed per partner | Open an issue |

## Good manners 🙏

- 💾 **Cache the feed.** It refreshes on a cycle — polling every second helps nobody.
- 🔁 Retry with backoff if you get a `429`.
- 📦 Use `limit` — don't pull 500 records to show 5.

## If you hit a limit

You get HTTP `429` and a `Retry-After` header. Wait, then continue. No bans for honest use — if you're stuck, open an issue. 💬
