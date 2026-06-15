# NDC Scout — remote control

This repo is the **kill switch** for the NDC Scout app. The app fetches
`config.json` on launch and obeys it. End users never see this; only you
edit it.

## How to use

Edit `config.json` (GitHub web editor is fine — pencil icon, commit):

| Field | What it does |
|---|---|
| `enabled` | `true` = app works normally. `false` = every installed app shows the "unavailable" screen on next launch. |
| `minimumBuild` | Force-update gate. If a device's build number is below this, it's told to update. Leave `0` to allow all. |
| `message` | The text shown on the unavailable / update screen. |

Changes take effect the next time each app launches (the app re-fetches
this file). GitHub's CDN may cache for a few minutes.

**Fail-open:** if the app can't reach this file (your repo down, user
offline), it keeps working normally — a hiccup here never bricks anyone.
So the switch only takes effect while this file is reachable.
