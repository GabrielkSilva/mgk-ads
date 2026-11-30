# mgk-ads

House ads for Magikon games: when the ad network (AdMob) has no ad, `@magikon/mobile` shows a banner, interstitial or rewarded ad for one of our own games instead.

- Feed: https://gabrielksilva.github.io/mgk-ads/ads.json (GitHub Pages, no build step)
- Dashboard: https://gabrielksilva.github.io/mgk-ads/admin/
- Images: `img/` (uploaded from the dashboard, converted to WebP when smaller)

## Dashboard key

The dashboard has no login. Its key is a GitHub **fine-grained personal access token**:
GitHub > Settings > Developer settings > Fine-grained tokens > Generate:
- Repository access: Only select repositories > `mgk-ads`
- Permissions: Contents = Read and write

The key stays in the browser (localStorage). Anyone with it can edit the feed, so do not share it. Revoke it on GitHub to lock the dashboard.

## Feed (`ads.json`)

```json
{
  "version": 1,
  "enabled": true,
  "rewardedSec": 5,
  "closeSec": 3,
  "off": ["com.magikongames.some-game"],
  "campaigns": [{
    "id": "mergebound", "name": "Mergebound", "game": "com.magikongames.mergeboundidledefense", "active": true, "weight": 1,
    "link": "https://short.link/mb", "cta": "Play",
    "banner": "img/mergebound-banner.webp", "portrait": "img/mergebound-portrait.webp", "landscape": "img/mergebound-landscape.webp",
    "formats": ["banner", "interstitial", "rewarded"], "hosts": [], "start": "2026-12-01", "end": "2027-01-01"
  }]
}
```

- `game`: appId of the promoted game (`config.appId`, e.g. `com.magikongames.mergeboundidledefense`); never shown inside that game.
- `hosts`: appIds of games that may show it (empty: all). `off`: appIds of games that show no house ads.
- `formats`: default every format with art (banner needs `banner`; interstitial and rewarded need `portrait` or `landscape`).
- `weight`: share among eligible campaigns.

Games cache the feed for 6 hours. No click or install tracking: use short links that count clicks.
