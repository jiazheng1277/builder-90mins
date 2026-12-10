# 🧻 Chope Your Seat La!

Built in 90 minutes at **Supabase Builder Day Singapore** (10 Dec 2026).

Singapore's national sport — "choping" a kopitiam table with a tissue packet — as a 100-player live physics brawl.

- **Big screen** (`/screen.html`): top-down kopitiam. Each round 3 glowing *god tables* appear (aircon seat, facing the famous stall…).
- **Phones** (`/index.html`): scan the QR, your phone becomes a tissue packet. Swipe UP to fling it onto the big screen.
- **Power-ups**: ☂️ umbrella counts double · 👵🧹 cleaning aunty sweeps a whole table · 🍜 land in the soup and you're out.
- **AI commentator**: after each 10-second round, a Supabase Edge Function roasts the results in Singlish.

## Supabase under the hood
- **Realtime Broadcast** — one channel carries every throw from every phone to the screen at low latency.
- **Realtime Presence** — live player count.
- **Postgres + RLS** — `scores`, `rounds`, `leaderboard` view.
- **Edge Functions** — `commentary` (OpenAI gpt-4o-mini, Singlish fallback when no key).

Static site, no build step. Open `screen.html` on the projector, everyone else scans the QR.
