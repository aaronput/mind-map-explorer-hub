# Mind Map Explorer Hub

A static page linking to a set of mind maps, each in its own `mind-map-explorer-*` repo and each
deployed on Vercel. This repo is public, so keep personal details and secrets out of it.

## How updates work

Two separate jobs. Only the first one fetches new posts.

1. **Map refresh, on the Mac.** `sync_all.sh` runs `refresh.sh` in the Chartbook, Navnoor Bawa and
   Moontower repos (scrape, rebuild `data.json`, push), then updates this hub.
2. **Hub manifest, on GitHub.** `.github/workflows/sync.yml` runs daily, clones the map repos and
   updates counts and dates here. It never scrapes.

So a new "Last synced" date or a fresh `mindmap-bot` commit does **not** mean the maps are current.
Check each map's own `refreshed_at` in `manifest.json`, or its last "Refresh dataset" commit.

## Decisions to keep

- **The Mac does the scraping.** Chosen over a cloud setup that needs a GitHub token. Being able to
  trigger or monitor it from a phone or GitHub is still wanted.
- **One map failing must not stop the others.**
- **The daily change email** should always list new posts and what to read, even if the sync fails.
- **Money Stuff (Matt Levine)** is a requested map, built from the newsletter emails, without podcast
  episodes. It is not in the manifest yet.

## Editing

- `manifest.json` is also inlined in `index.html`. After editing it, run `python3 regen_manifest.py`
  on the Mac, or the page won't change. Run it only where every map repo is present: a missing one
  gets its date replaced with a dash.
- Names, taglines, colors and knowledge-base `node_count` are edited by hand. Post counts, concept
  counts and dates are generated.
- A new map needs entries in `manifest.json`, `LOCAL_PATHS` in `regen_manifest.py`, the clone list in
  `sync.yml` and, if it scrapes, `MAPS` in `sync_all.sh`.
- `sync.yml` patches two lines of `regen_manifest.py` by exact text. If you change those lines, update
  the workflow too.
- The bot commits here daily, so pull before you push.

## Open problem: the maps are stale (as of 31 Dec 2026)

- Moontower was last refreshed on 17 Dec, Navnoor Bawa on 21 Dec and Chartbook on 28 Dec.
- 17 Dec was the last time all three ran together. The two later runs were Monday mornings, one map
  each, which suggests a separate weekly job.
- The scripts expect every map in `~/Desktop`, but the Navnoor Bawa copy was found in `~/Apps`. That
  can't be the whole cause, because Moontower stopped too.
- Next step, on the Mac: find what schedules the sync (`crontab -l`, `launchctl list`,
  `~/Library/LaunchAgents`) and read its log before changing any script.
