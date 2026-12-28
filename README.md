# albab-42.github.io

Source for my portfolio at **[albab-42.github.io](https://albab-42.github.io)**.

A single static page — no build step, no dependencies. GitHub Pages serves
`index.html` straight from the repository root, so a push to the default branch
is the deploy.

```
index.html                      the whole site (inline CSS + ~40 lines of optional JS)
Muhammad_Albab_Hussain_CV.pdf   résumé, linked from the nav and hero
cv-source.html                  one-page HTML version of the résumé
sentinel-manual.pdf             redacted SIEM operations manual, linked from Projects
assets/                         drop-in images — see assets/README.md
```

## About me

Security Engineer (Security Analyst L2) at Ebryx, working at the detection end of the
SOC. I write and tune Wazuh and ElastAlert rules, build the decoders and
integrations that feed them, and investigate what they catch. Deployed to
Pakistan's telecom regulator (PTA), and a Wazuh Ambassador.

**What I work with**

- Detection: Wazuh rules and decoders, ElastAlert, Sigma, MITRE ATT&CK mapping
- Telemetry and integrations: Sysmon, Windows event logs, Suricata, Palo Alto, Barracuda, MISP, VirusTotal, SOAR (SIRP)
- Automation: Python, Flask, NSIS

CompTIA CySA+ · Wazuh Ambassador

Open to freelance Wazuh and SIEM deployment work.

[LinkedIn](https://www.linkedin.com/in/muhammadalbab42) · [email](mailto:m.albab.4.2@gmail.com)

## Editing

- **Add a project** — copy one `<article class="card">` block inside `#projects`.
- **Add a job** — copy one `<li class="job">` block inside `#experience`.
- **Swap an image** — every placeholder carries an HTML comment with the exact
  path and pixel dimensions. `assets/README.md` lists them all.
- **Colours and spacing** — the design tokens are at the top of `<style>`
  (section 1). Accents are semantic: blue = detection, cyan = telemetry,
  amber = ATT&CK, green = verified, rose = alerts, violet = tooling.

**Updating the résumé PDF** — `Muhammad_Albab_Hussain_CV.pdf` is exported from the Word master CV. To
update it, replace the file and keep the name. To print the one-page HTML version instead, edit
`cv-source.html`, then run this (it overwrites the PDF):

```bash
node -e "const{chromium}=require('playwright');(async()=>{const b=await chromium.launch();const p=await b.newPage();await p.goto('file://'+process.cwd()+'/cv-source.html',{waitUntil:'networkidle'});await p.pdf({path:'Muhammad_Albab_Hussain_CV.pdf',format:'A4',printBackground:true,preferCSSPageSize:true});await b.close();})()"
```

It is tuned to land on exactly one A4 page; check the page count after editing.

To preview locally:

```bash
python3 -m http.server 8000
```
