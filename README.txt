RUNE TACTICS — UPDATED GAME

Files:
- index.html: Playable browser game with custom SVG rune pieces, Options tab, appearance controls, bot difficulty, ranked mode, and online/friends panel.
- supabase_setup.sql: Supabase database setup for accounts, friends, and online invitations.

Run:
1. Open index.html in a modern browser, or upload the folder contents to your static website host.
2. Open Options to customize board themes, square colors, team piece colors/outlines, move hints, coordinates, and bot personality. Settings save on this device.
3. For online friends, run supabase_setup.sql in your Supabase SQL Editor, then enter your project URL and publishable key in the Online & Friends panel.

Security:
Use only the Supabase project URL and publishable key in the browser. Never expose a service-role key or Supabase secret key in frontend code.

Ranked:
Ranked opponents use stronger adaptive bot difficulty. Casual mode keeps the selectable difficulty levels.
