# Northstar Static · PS4 HEN 14.04

A no-companion-server build of the supplied 14.04 HEN project. A PS4 browser page hosts the UI and chain assets; after the browser primitive is ready, the user starts the seven gated stages from the page. There is no Python server, laptop, or phone required at the console end.

## Target and status

- PS4 system software **14.04** only. The console model number does not determine firmware compatibility.
- The browser chain and gated HEN stages have **not** been tested end to end from this static build on a real PS4. The source archive notes that the button runner was only tested against a fake console. Do not treat the first run as proven.
- Kernel exploitation can freeze or restart the console. The source notes say to cold boot before another attempt and not to refresh or go Back during a run.

## Publish as a static site

The folder is ready for a static host: `index.html` is at the root and all imports, stage scripts, and binary assets are relative to it. Netlify Drop accepts a ZIP or folder; Cloudflare Pages Direct Upload also accepts a ZIP through its dashboard. Uploading publishes the exploit assets to a publicly reachable URL, so do not do that unless you have permission to redistribute every bundled file. The source ZIP had no `LICENSE` file; see [NOTICE.md](NOTICE.md).

## Run from a PS4

1. Deploy this folder to a static host that serves `.js` as JavaScript and preserves the `stages/` and `patches/` paths.
2. On a PS4 running system software 14.04, open the resulting HTTPS site URL.
3. Wait for **Ready on PS4 system software 14.04**, then press **START HEN** once.
4. Leave the page open while the checks run. The PS4 browser may close if the system shell restarts.

The page runs locally in the PS4 browser and fetches its assets from the static host. Stage log messages are routed to the page instead of an HTTP logging endpoint. The static chain copy sequences the same seven response gates in the browser; it does not depend on `/cmd`, `/result`, `/t`, or `serve_1404.py`.

## Validation boundary

The static UI scripts pass Node syntax checks and all copied exploit and payload files match the supplied archive. The exploit was not executed during packaging. Syntax checks do not prove that the chain works on a PS4 or that the HEN will launch. I tested exploit and it runs on ps4 14.04 without kernel panic in future i will add goldhen support