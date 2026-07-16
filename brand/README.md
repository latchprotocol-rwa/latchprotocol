# LATCH — Brand asset kit

The risk layer for tokenized equities · Robinhood Chain

Every asset is provided as a scalable **master SVG** and, where a platform needs a fixed size, an exported **PNG** at the exact upload dimensions.

## Colours
| Role | Hex | Meaning |
|---|---|---|
| Void | `#0B0806` | Background (warm black) |
| Amber | `#FFA928` | Primary accent — "feed stale / market closed" |
| Cyan | `#5ED0E0` | "feed live / market open" — never green |
| Paper | `#F0EBE4` | Text |
| Muted | `#98897A` | Secondary text |
| Danger | `#F2545B` | High risk only |

Rule: amber = blind, cyan = live. Colour carries meaning, not decoration. No Robinhood green anywhere.

## Type
- **IBM Plex Mono** — wordmark, all numbers, labels, code
- **IBM Plex Serif** — headlines and human claims
- **IBM Plex Sans** — body

## The mark
Two concentric open rings with aligned gaps — a **latch not yet closed**. The gap is the *blind window*: the hours the price feed is frozen while the token keeps trading. Amber core = the collateral being secured. No bird, no literal padlock.

## Files

### Logo
- `mark.svg` · `mark-512.png` · `mark-1024.png` — icon only, transparent
- `mark-amber.svg` · `mark-mono-light.svg` — single-colour versions
- `logo-horizontal.svg` · `logo-horizontal-1240.png` — mark + wordmark + descriptor
- `logo-stacked.svg` · `logo-stacked-840.png` — vertical lockup
- `wordmark.svg` — "LATCH" only

### Profile & icon
- `pfp.svg` · `pfp-1000.png` · `pfp-400.png` — X / Virtuals profile picture (square)
- `token-icon.svg` · `token-256.png` · `token-512.png` · `token-1024.png` — token logo for Virtuals / DEX listings
- `favicon.svg` · `favicon-32.png` · `favicon-64.png` · `favicon-180.png` — site favicon + Apple touch icon

### Social & launch
- `x-banner.svg` · `x-banner-1500x500.png` — X header
- `og-cover.svg` · `og-cover-1200x630.png` — link-preview / OG image
- `launch-card.svg` · `launch-card-1080.png` — "Now live on Virtuals" announcement (square)

## Notes
- The launch card reads **"$LATCH · CA in replies"** — the contract address goes in the pinned reply, not baked into the image (safer against fakes).
- Token logo for most DEX/registry listings: use `token-512.png`. If a transparent mark is required, use `mark-512.png`.
- Before committing publicly, verify the **`@latch` X handle** and the **LATCH name on Virtuals** — the word "Latch" exists as a small unrelated interop project (ticker ATUSD), but the `$LATCH` ticker appears open.
