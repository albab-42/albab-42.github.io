# Assets

Drop-in images for `index.html`. Every slot in the page is a styled placeholder
with an HTML comment next to it giving the same path and dimensions listed here,
so you can swap one in without touching the layout.

Nothing here is required — the site renders correctly with all of these missing.

## Certification badges — `assets/badges/`

Download the official badge PNG from the issuer (Credly for CompTIA and
Microsoft), save it under the filename below, then in `index.html` replace that
row's `<span class="badge-ph">…</span>` with:

```html
<img src="assets/badges/comptia-cysa-plus.png" alt="" width="48" height="48" loading="lazy">
```

| File | Size | Source | Status |
|---|---|---|---|
| `comptia-cysa-plus.png` | 256×256 | CompTIA CySA+ (CS0-004) | **supplied — live on the page** |
| `wazuh-ambassador.png` | 128×128 | Wazuh square brand mark (wazuh.com) | **supplied — live on the page** |
| `microsoft-sc-900.png` | 128×128 or larger, square | Credly — Microsoft SC-900 | placeholder |
| `microsoft-az-900.png` | 128×128 or larger, square | Credly — Microsoft AZ-900 | placeholder |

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

Replace the matching `<div class="ph …">` with:

```html
<img src="assets/projects/sigmaforge-architecture.svg"
     alt="SigmaForge compile pipeline" width="1600" height="900"
     loading="lazy" style="width:100%;height:auto;border-radius:var(--r)">
```

| File | Size | What it should show |
|---|---|---|
| `sigmaforge-architecture.svg` | 1600×900 (21:9 crop is fine) | Compile pipeline: Wazuh 4 XML / ElastAlert / SigmaHQ in → parser → IR → Wazuh 5 emitter → blocked-logic report |
| `wazuh-misp-topology.png` | 1200×675 | Manager and worker nodes, Linux + Windows agents, MISP in Docker |

SVG is preferred for diagrams (sharp at any zoom, tiny). For PNG screenshots,
keep each under ~250 KB and redact hostnames, IPs and client identifiers.

Give real images a descriptive `alt` — unlike the badges, these carry
information that isn't in the surrounding text.

## Social preview — `assets/`

| File | Size | Notes |
|---|---|---|
| `og-image.png` | 1200×630 exactly | Link preview card for LinkedIn, Slack, X, etc. |

The `og:image` meta tags are commented out in `<head>` so nothing broken is
served while the file is absent. Add the file, uncomment those four lines, and
test with LinkedIn's Post Inspector. Keep text large — it is often seen at
~400 px wide.
