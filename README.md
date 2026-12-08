# Box Score

A mobile-first basketball stat tracker. One file (`index.html`), no build step.

- Tap 2PT / 3PT / FT as made or missed. FG%, 3P%, FT% and points are calculated for you.
- Switch between 2s & 3s and 1s & 2s scoring with the toggle above the shot buttons (saved per game).
- Track off/def rebounds, assists, steals, blocks, turnovers, fouls.
- Undo, save games, season averages, game log.
- Works offline on your phone; optional account sync across devices.

## Host it on GitHub Pages

1. Create a repo and add `index.html` and this README.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Open the Pages URL on your phone and use "Add to Home Screen".

## Turn on accounts and multi-device sync (optional, free)

GitHub Pages is static, so accounts need a backend. This uses Supabase.

1. Create a project at supabase.com.
2. SQL editor → run:

```sql
create table games (
  id text primary key,
  user_id uuid not null references auth.users(id) on delete cascade,
  data jsonb not null,
  created_at timestamptz default now()
);
alter table games enable row level security;
create policy "own games" on games
  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

3. Click **Connect** at the top of your project (or Project Settings → API Keys). Copy the **Project URL** and the **Publishable key** (starts with `sb_publishable_`). If you only see an `anon` key, that works too; or click **Create new API keys** to get a publishable one.
4. Paste them into `SUPABASE_URL` and `SUPABASE_ANON_KEY` near the top of the `<script>` in `index.html`. Never paste a `secret` or `service_role` key.
5. Authentication → URL Configuration → set Site URL to your GitHub Pages URL.

The publishable (or anon) key is meant to be public. Row level security (the policy above) is what keeps each person's games private, so don't skip that SQL.

Without Supabase the app still works; use Export/Import to move games between devices.
