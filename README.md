# Live Bot Map

Animated map of Jonny's bots, grouped by the org chart. Names, roles, last-active time, 24h event counts and a generic "doing now" label only — no message text, prompts, emails, URLs or client data.

- `clusters.json` – the one editable file: groups, positions, reporting lines, retired bots. Unmapped new bots land in *Unassigned*.
- `generate.py` – builds `status.json` from `agents/*/profile.json` + message *timestamps and sender role only* from `search-index.db`.
- `site/` – static page (`index.html` map, `list.html` cards, `robots.txt`, noindex meta).
- `publish.sh feed|site` – force-pushes the single-commit orphan `feed` branch (status.json) / the site to `main` (GitHub Pages).
- `refresher.sh` – every 90 s regenerates; publishes the feed if changed, and at least every 10 min.
- `setup-github.sh` – one-time repo + Pages setup (needs a GitHub token in `.gh-token`, which is git-ignored/never published).

## Restart the refresher
```
pkill -f live-bot-map/refresher.sh; cd /workspace/live-bot-map && nohup ./refresher.sh >/dev/null 2>&1 &
```
Log: `/workspace/live-bot-map/refresher.log`

## Notes
- Page re-fetches the feed every 60 s from `raw.githubusercontent.com/<owner>/live-bot-map/feed/status.json` (GitHub's CDN caches up to ~5 min).
- Pages rebuilds only when `site/` changes (`./publish.sh site`), never for feed updates.
- Repo must be public for free GitHub Pages.
