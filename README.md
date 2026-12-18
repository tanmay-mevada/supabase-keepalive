
# Supabase KeepAlive

Automatically keeps your Supabase free tier project alive by pinging the database every few days via GitHub Actions.

Supports Supabase's new publishable API keys (`sb_publishable_...`).

> **[Read the full step-by-step tutorial](./docs/TUTORIAL.md)**

---

## How it works

Supabase free projects may pause after 7 days of inactivity.
This repo runs a scheduled GitHub Action every Monday and Thursday that inserts a row into a `keep_alive` table — helping prevent inactivity-based pausing.

---

## Steps

### 1. Fork the repo

Click → [Fork supabase-keepalive](https://github.com/tanmay-mevada/supabase-keepalive/fork) → Hit **Create fork**

### 2. Create the table in Supabase

Go to your Supabase project → **[SQL Editor](https://supabase.com/dashboard/project/_/sql)** → paste this and hit run:

```sql
CREATE TABLE IF NOT EXISTS keep_alive (
  id SERIAL PRIMARY KEY,
  pinged_at TIMESTAMPTZ DEFAULT NOW()
);
ALTER TABLE keep_alive DISABLE ROW LEVEL SECURITY;
```

### 3. Add GitHub Secrets

Go to your forked repo → **Settings → Secrets and variables → Actions → New repository secret**

| Secret Name | Value |
|---|---|
| `SUPABASE_URL` | Your Supabase project URL *(Dashboard home)* |
| `SUPABASE_PUBLISHABLE_KEY` | Your publishable key (`sb_publishable_...`) *([Settings → API Keys](https://supabase.com/dashboard/project/_/settings/api-keys))* |

> **Important:** Use the publishable key, not the legacy `anon / public` key or the secret key (`sb_secret_...`).

### 4. Test it

Go to **Actions** tab → **Keep Supabase Alive** → **Run workflow**

Select the `new-version-with-publishable-keys` branch if it has not yet been merged into the default branch.

Green checkmark = your keep-alive request was successful.

Scheduled workflows run automatically from the repository's default branch.

---

## Migrating from Legacy API Keys

If you are already using an older version of this repository with the legacy `anon / public` key, follow these steps:

1. Open your Supabase project.
2. Go to **Settings → API Keys**.
3. Copy your new publishable key (`sb_publishable_...`).
4. Update your repository with the latest workflow.
5. Create a GitHub repository secret named `SUPABASE_PUBLISHABLE_KEY`.
6. Paste your new publishable key into the secret.
7. Run the workflow manually to verify that it works.
8. Remove the old `SUPABASE_ANON_KEY` secret once no active workflows depend on it.

No changes to your existing database table or Supabase project URL are required.

For more information, see the [official Supabase API key migration guide](https://supabase.com/docs/guides/getting-started/migrating-to-new-api-keys).

### Legacy Version

The previous version of this repository is available on the [old-version-with-anon/public-keys](https://github.com/tanmay-mevada/supabase-keepalive/tree/old-version-with-anon/public-keys) branch.

The legacy version is retained for reference and may stop working once Supabase retires legacy API keys.

---

## Schedule

Runs every **Monday and Thursday at 9:00 AM UTC** by default.

To change the frequency, edit the cron in `.github/workflows/keep-supabase-alive.yml`:

```yaml
- cron: '0 9 * * 1,4'  # Mon and Thu — change this to whatever you want
```

---

## Detailed Tutorial

For a full step-by-step guide with screenshots, see [TUTORIAL.md](./docs/TUTORIAL.md)

---

## Issues

Found a bug or stuck on a step? [Open an issue](https://github.com/tanmay-mevada/supabase-keepalive/issues) and I'll help you out.

## License

MIT
