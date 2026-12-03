# Play Reports for Jellyfin — by McDonaldGroup

![Play Reports](assets/thumb.jpg)

Play Reports shows what actually gets played on your Jellyfin server — and what never does:

- **Top content** — ranked play counts for movies, TV series, episodes, artists, albums, tracks, audiobooks, music videos and other videos, with the number of users, top user, last played and hours. All time or last 30 days.
- **Users** — plays per user split by type, and each user's own top lists.
- **Unplayed** — movies, series, albums, audiobooks and videos no one has ever played, sorted by how long they've waited, plus **series in progress** with episodes still to watch.
- **Activity** — plays per day, a day × hour heatmap, clients, devices and recent sessions with minutes played.
- **Export** — every list exports to CSV.

All-time counts come from Jellyfin's own per-user play counts, so your existing history is included. Dates, clients and times of day are recorded from the moment the plugin is installed.

Requires **Jellyfin 12.x**.

## Install (recommended): add the McDonaldGroup repository
1. In Jellyfin go to **Dashboard → Plugins → Repositories** and click **+**.
2. Name: `McDonaldGroup Play Reports` — URL:
   ```
   https://raw.githubusercontent.com/mcdogrp/jellyfin-plugin-playreports/main/manifest.json
   ```
3. Open **Catalog**, find **Play Reports**, click **Install**, then restart Jellyfin.

New versions install themselves: auto-update is on by default. Turn it off under **Settings → Updates → Install new versions automatically** in the plugin.

## First run
Open **Dashboard → Play Reports** and click **Build report**. To keep it current, add a schedule under **Dashboard → Scheduled Tasks → Build play report**. Settings let you leave out test or kiosk users.

## Privacy
Everything stays on your server. Play Reports doesn't contact any outside service.

---
Not affiliated with the Jellyfin project.
© McDonaldGroup — [mcdonaldgroup.ca/jellyfin](https://mcdonaldgroup.ca/jellyfin)
