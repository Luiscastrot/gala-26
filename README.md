# Batalla de Exs

The original "Batalla de Exs" bracket (same design and behaviour), plus live voting from phones. Guests need no account or app.

## How it works

- **Host screen** (the plain URL): the original bracket, the 1 vs 1 view, the contestants and the manual +/− votes. Everything is saved in that browser.
- **📱 Móviles** opens a panel with a QR code, a link and a room code. In the **1 vs 1** view, **📱 Abrir votación** starts a countdown. Phone votes add up live on the big screen. When the time runs out, the duel closes on its own and the winner gets the ¡PEOR! stamp. A tie shows the original tie message, so you can break it with +/−.
- **Phones** (`?sala=CODE`): two big buttons in the same comic style. Each guest can change their vote until time runs out, then sees the result.

The live part uses Supabase Realtime *broadcast*. There are no tables, no database and no logins. The host's browser keeps the scores.

## Setup (once, about 5 minutes)

1. Create a free project at https://supabase.com.
2. In the dashboard, go to **Project Settings → API** and copy the **Project URL** and the **anon public** key.
3. Paste them into `index.html`:
   ```js
   const SUPABASE_URL='https://xxxx.supabase.co';
   const SUPABASE_KEY='eyJ...';
   ```
   The anon key is meant to be public. With no tables, it can only send and receive messages on the room's channel.
4. Host the file anywhere static, such as GitHub Pages, Vercel or Netlify. The QR code needs an `http(s)` URL.

Without Supabase the page still works as the original, with manual voting only.

`original.html` is the untouched original, kept for reference.
