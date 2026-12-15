# Assets

Images used by `index.html`.

**Every slot on the page now carries real artwork — there are no placeholders
left.** To change any of them, replace the file at the path below (or point the
relevant `<img src>` somewhere else); the layout needs no other edit.

The two project diagrams are hand-authored SVGs in the site's own palette, so
they are editable as text — open them and change the labels directly.

## Certification badges — `assets/badges/`

Download the official badge PNG from the issuer (Credly for CompTIA and
Microsoft), save it under the filename below, then in `index.html` replace that
row's `<span class="badge-ph">…</span>` with:

```html
<img src="assets/badges/comptia-cysa-plus.png" alt="" width="48" height="48" loading="lazy">
```

| File | Size | Source | Status |
|---|---|---|---|
| `comptia-cysa-plus.png` | 256×256 | CompTIA CySA+ (CS0-004) | live |
| `wazuh-ambassador.png` | 128×128 | Wazuh square brand mark (wazuh.com) | live |
| `microsoft-certified-fundamentals.svg` | vector | Microsoft Learn official badge | live — used by **both** Microsoft rows |

Microsoft Learn issues a single *Fundamentals* badge covering all
fundamentals-level certifications, so SC-900 and AZ-900 share it; the text
beside each badge names the specific exam. If you'd rather show
certification-specific Credly art, drop the PNGs in here and point each row's
`<img src>` at them — no other change needed.

Badges display at 64×64, so supply at least 128×128 for retina screens, and
keep the PNG's transparency rather than flattening it onto a colour.

Two badge styles, because issuer artwork differs:

- `class="badge"` seats the image on a **white disc**. Use it for badges drawn
  for light backgrounds, like the CompTIA and Microsoft ones.
- `class="badge plain"` adds no backing. Use it for marks that already carry
  their own shape and colour, like the Wazuh blue roundel — a white disc would
  ring them in white.

If Wazuh ever issues an Ambassador-specific badge, it replaces
`wazuh-ambassador.png` with no markup change.

`alt=""` is correct here: the certification name is already in the text beside
the badge, so the image is decorative and screen readers should skip it.

## Project visuals — `assets/projects/`

Two screenshots per featured project, no more: the Projects section gets heavy fast.

| File | Size | Shows |
|---|---|---|
| `sigmaforge-architecture.svg` | 1200×216 | Rules in, five steps, results out |
| `sigmaforge-architecture-narrow.svg` | 420×560 | The same flow stacked, served below 58rem. Keep both in step |
| `sigmaforge/migrate.webp` | 1200×675 | Migrate page |
| `sigmaforge/rule-tree.webp` | 1200×675 | One rule with its parents and children |
| `sentinelguard/email-verdicts.webp` | 1200×675 | A phishing email opened to show its reasons and next steps |
| `sentinelguard/extension-warning.webp` | 1200×675 | Full-width warning on a fake verification page |

Screenshots are WebP at quality 82, under 70 KB each. The SigmaForge ones come from 4.0.0rc5 with
Wazuh's public rules and made-up examples. Never use a real ruleset: rules hold host names and
addresses. The SentinelGuard ones use fictional senders and a local test page.

SVG is preferred for diagrams (sharp at any zoom, tiny). In screenshots,
redact hostnames, IPs and client identifiers.

Give real images a descriptive `alt` — unlike the badges, these carry
information that isn't in the surrounding text.

## Social preview — `assets/`

| File | Size | Notes | Status |
|---|---|---|---|
| `og-image.png` | 1200×630 exactly | Link preview for LinkedIn, Slack, X | **live** |

The `og:image` meta tags in `<head>` are enabled and point at it. To regenerate:
render a 1200×630 HTML page in Chromium at `deviceScaleFactor: 1` and screenshot
it. Keep all text inside a 100px safe margin — LinkedIn crops the edges — and
keep type large, since the card is often seen at ~400px wide.
