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

Both are live, wired with `class="diagram"` (full width, rounded, hairline
border). To swap one for a screenshot instead, keep the same class:

```html
<img class="diagram" src="assets/projects/wazuh-misp-topology.png"
     alt="…" width="1200" height="675" loading="lazy" decoding="async">
```

| File | Size | What it should show | Status |
|---|---|---|---|
| `sigmaforge-architecture.svg` | 1200×600 | Rules in, the five steps, rules, monitors and report out | **live** — hand-editable SVG |
| `sigmaforge-architecture-narrow.svg` | 500×1180 | Same flow stacked, served below 58rem | **live** — keep its content in step with the wide file |
| `wazuh-misp-topology.png` | 1200×675 | Manager and worker nodes, Linux + Windows agents, MISP in Docker | placeholder |

### SigmaForge screenshots — `assets/projects/sigmaforge/`

1600×900 PNG, dark theme, taken from SigmaForge 4.0.0rc4 with Wazuh's public ruleset, eight example
rules and a made-up alert count. Never use a real ruleset here: rules hold host names and addresses.

| File | Shows |
|---|---|
| `migrate.png` | Migrate page, in the browser frame at the top of the card |
| `rule.png` | One rule opened from the results |
| `convert.png` | A counting rule turned into an alerting monitor |
| `explore.png` | The rule tree |
| `check.png` | A rule that can never fire |

### SentinelGuard screenshots — `assets/projects/sentinelguard/`

Cropped to 16:9 (1200×675, JPEG q82) from the SentinelGuard repo's
`docs/screenshots/`, which were taken on sample data (fictional senders, a
local test page, the EICAR test file). The gallery in the SentinelGuard card
links each one to itself at full size.

| File | Shows |
|---|---|
| `email-verdicts.jpg` | Email log: a phishing verdict with its reasons, and a verified sender marked safe |
| `extension-warning.jpg` | The extension's warning bar on a fake verification page |
| `dashboard.jpg` | Dashboard with mailbox and extension status |
| `virustotal-hash.jpg` | VirusTotal hash lookup of the EICAR test file |

SVG is preferred for diagrams (sharp at any zoom, tiny). For PNG screenshots,
keep each under ~250 KB and redact hostnames, IPs and client identifiers.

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
