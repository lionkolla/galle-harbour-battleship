# Galle Harbour Battleship 3D

A 1v1 battleship game set in Galle harbour. Single `index.html`, no build step.

- Play against the CPU (Captain Aiya, easy/medium/hard), or
- Play online: one player creates a room and shares the 4-letter code.

## Turning on online play (Supabase + Vercel)

1. Create a free project at https://supabase.com.
2. In the project, open **Project Settings → API** and copy the **Project URL** and the **anon public** key.
3. In `index.html`, replace `YOUR_SUPABASE_URL` and `YOUR_SUPABASE_ANON_KEY` in the `NET_CFG` line with those values.
4. Push to GitHub. On https://vercel.com, click **Add New → Project**, import this repo, and deploy with no build settings (it is a static site).

The anon key is public by design; only fleet-revealing data is held back until a game ends.
