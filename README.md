# LATCH

**The risk layer for tokenized equities · Robinhood Chain**

> Your collateral trades all week. Its price feed doesn't.

Stock Tokens trade 24/7 on-chain, but the Chainlink feeds that price them update 24/5, following US market hours. For ~80% of the week the collateral moves while its price feed sits frozen. LATCH measures that gap.

This repo is the marketing site — a single static `index.html`, no build step.

## Build status (honest)
- **Live / real:** week clock + feed-session state, driven by the real market calendar
- **Demo:** Gap Monitor (oracle-vs-market visualiser runs on synthetic data)
- **In progress:** on-chain Gap Risk Score engine, per-asset feed read (`oraclePaused()`, `uiMultiplier()`)
- **Planned:** metered Risk API
- **$LATCH:** launching on Virtuals — CA posted at launch

Nothing on the site is labelled live unless it reads real data right now.

## Deploy (GitHub Pages)

```bash
# from this folder
git init            # already initialised if you cloned the provided repo
git add -A
git commit -m "LATCH site"          # already committed in the provided archive
git branch -M main

# create the repo on github.com first (empty, no README), then:
git remote add origin https://github.com/USERNAME/latch.git
git push -u origin main
```

Then: **Settings → Pages → Source: `main` / `/ (root)`**. Site goes live at
`https://USERNAME.github.io/latch/`.

### Two things to do after the first deploy
1. In `index.html`, replace `REPLACE_WITH_YOUR_DOMAIN` in the two `og:image` / `twitter:image` tags with your live host (e.g. `USERNAME.github.io/latch`) so link previews render on X and Discord.
2. When `$LATCH` is live, drop the contract address into the `latch-ca` slot in the build-status section, and change the token row tag from *Launching today* to *Live · Virtuals*.

## Structure
```
index.html        the site
assets/           favicon + OG image the site references
brand/            full brand kit (logos, PFP, token logo, banner, launch card)
```

## Notes
- The site loads IBM Plex from Google Fonts at runtime — no local font files needed.
- Independent project. Not affiliated with, endorsed by, or connected to Robinhood.
- Before going public, verify the `@latch` handle on X and the `LATCH` name on Virtuals — the word "Latch" exists as a small unrelated interop project (ticker ATUSD); the `$LATCH` ticker appears open.
