<h1 align="center">Our Projects</h1>

<p align="center">
  <b>Our education apps, products for organisations and city work for municipalities.</b><br>
  A single-page showcase plus the apps' privacy policies.
</p>

<p align="center">
  <a href="https://suleymanelbir.github.io/projeler/"><img alt="Live page" src="https://img.shields.io/badge/live-suleymanelbir.github.io%2Fprojeler-D9A54F?logo=githubpages&logoColor=white"></a>
  <img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub%20Pages-auto%20deploy-222?logo=github">
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-none%20(single%20HTML)-2E7D32">
  <img alt="No tracking" src="https://img.shields.io/badge/tracking%20%2F%20analytics-none-2E7D32">
  <img alt="Projects" src="https://img.shields.io/badge/projects-17-1B2A22">
</p>

<p align="center">
  <a href="README.md">Türkçe</a> · <b>English</b>
</p>

<table>
<tr>
<td width="68%" valign="top"><img src="docs/img/projeler-masaustu.webp" alt="Projects page, desktop view"></td>
<td width="32%" valign="top"><img src="docs/img/projeler-mobil.webp" alt="Projects page on mobile with a Details section expanded"></td>
</tr>
<tr>
<td align="center"><sub>Desktop: category headings and project cards</sub></td>
<td align="center"><sub>Mobile: a card's "Details" section expanded</sub></td>
</tr>
</table>

> The page itself is in Turkish. This file describes the repository.

---

## What this repository is

The "Get to know our projects" (*Projelerimizi tanıyın*) page linked from the **Mümin Kur'an** and **Tecvid Okulu** apps, plus the apps' privacy policies. It is published with GitHub Pages; every push to `main` goes live within a few minutes.

| File | URL |
|---|---|
| `index.html` | https://suleymanelbir.github.io/projeler/ |
| `muminquran-gizlilik.html` | https://suleymanelbir.github.io/projeler/muminquran-gizlilik.html |
| `tecvidokulu-gizlilik.html` | https://suleymanelbir.github.io/projeler/tecvidokulu-gizlilik.html |
| `arabamnerede-gizlilik.html` | https://suleymanelbir.github.io/projeler/arabamnerede-gizlilik.html |
| `arabamnerede-flags.json` | https://suleymanelbir.github.io/projeler/arabamnerede-flags.json (remote config for Arabam Nerede) |

The old URLs (`elbirbot.web.tr/muminquran/projeler.html` etc.) are embedded in installed app versions, so they stay on the server as redirects.

Veilo Authenticator and Veilo Enterprise do **not** link here; they link to https://auth.veilo.tr/#ecosystem, which shows Veilo products only (source: `docs/index.html` in the `veilo-authenticator` repo). When a Veilo product is added, both pages need updating.

---

## 🗂️ What's on the page

**17 projects** in six sections. Each card has a one-line summary, an expandable **Details** section and a link button.

<table>
<tr><td width="50%" valign="top">

### 📖 Education
<sub>Free; no account, no ads.</sub>

| Project | What it does | Link |
|---|---|---|
| **Mümin Kur'an** | Qur'an reading, memorisation and spoken review; root analysis and quizzes | [Google Play](https://play.google.com/store/apps/details?id=com.selbir.hafizapp) |
| **Tecvid Okulu** | Shows the 30 tajweed rules in colour, plays them, reinforces with tests | [Google Play](https://play.google.com/store/apps/details?id=com.selbir.tecvidokulu) |
| **Git Macerası** | Story game teaching Git and GitHub in a real terminal: 7 worlds, 49 levels | [Play the game](https://git-oyunu.elbirbot.web.tr/) |
| **Mucitkent** | Kids learn the internet, robots and digital safety by inventing them: 3 acts, 33 quests | [Play the game](https://mucitkent.elbirbot.web.tr/) |

</td><td width="50%" valign="top">

### 🛡️ Enterprise: Veilo products
<sub>Security and management products running on the organisation's own infrastructure.</sub>

| Project | What it does | Link |
|---|---|---|
| **Veilo** | Self-hosted, end-to-end encrypted business messaging | [veilo.tr](https://veilo.tr/) |
| **Radar** | Real-time attack detection and response | [radar.veilo.tr](https://radar.veilo.tr/) |
| **Axon** | Server and computer fleet management, Zero-Trust | [axon.veilo.tr](https://axon.veilo.tr/) |
| **Voltbox** | Zero-knowledge enterprise password vault | [volt.veilo.tr](https://volt.veilo.tr/) |
| **Veilo Authenticator** | Personal 6-digit verification code app | [Play](https://play.google.com/store/apps/details?id=tr.veilo.authenticator) · [site](https://auth.veilo.tr/) |
| **Veilo Enterprise** | Corporate sign-in approval connected to Gateway | [site](https://auth.veilo.tr/#gateway) |
| **Veilo Gateway** | Phone approval for VPN and internal app sign-ins | [gateway.veilo.tr](https://gateway.veilo.tr/) |

</td></tr>
<tr><td valign="top">

### 🏙️ City and municipality
<sub>Satellite-based city monitoring and city apps.</sub>

| Project | What it does | Link |
|---|---|---|
| **KentNabzı** | Measures from satellite where, how fast and on what ground a city grows | [kentnabzi.veilo.tr](https://kentnabzi.veilo.tr/) |
| **Mobil Uygulamalar** | Showcase of all our mobile apps with screenshots | [open](https://kentnabzi.veilo.tr/mobil-uygulamalar/) |

### 🚗 Everyday life
<sub>Free; no account, no ads.</sub>

| Project | What it does | Link |
|---|---|---|
| **Arabam Nerede** | Saves where you parked, walks you back, reminds you before paid parking runs out | Test build · [privacy](https://suleymanelbir.github.io/projeler/arabamnerede-gizlilik.html) |

### 💻 Desktop tools
<sub>Free and open source; no account, no ads.</sub>

| Project | What it does | Link |
|---|---|---|
| **ekran** | Lightweight Windows screen recorder: one hotkey to record, then trim, make a GIF, blur secrets, upload to your own server | [Download](https://github.com/suleymanelbir/ekran/releases/latest) · [source](https://github.com/suleymanelbir/ekran) |

</td><td valign="top">

### 🔒 Restricted access
<sub>Not publicly available; access on request.</sub>

| Project | What it does |
|---|---|
| **İhale Arama** | Searches public tender notices, keeps a watch list, summarises tender documents |
| **Repo Analyzer** | Scans GitHub repos for security issues (secrets, risky code, OSV), discovers and compares repos |

</td></tr>
</table>

<details>
<summary><b>How the remote config file works</b></summary>

`arabamnerede-flags.json` turns Arabam Nerede features on or off without an app release:

```json
{"marketplace": false}
```

- The app downloads the file at most **once every 12 hours** and caches it; if it can't reach it, it uses the last cached value, or **off** if there is none.
- Setting `marketplace` to `true` and pushing to `main` enables the sales module for users within about 12 hours.
- The file is public, so it holds no personal data and never should.

</details>

---

## 🔗 How the apps link here

```mermaid
flowchart LR
  MQ["📖 Mümin Kur'an"] -- "Get to know our projects" --> IDX["🌐 index.html"]
  TO["📖 Tecvid Okulu"] -- "Get to know our projects" --> IDX
  MQ -. privacy .-> MQP["muminquran-gizlilik.html"]
  TO -. privacy .-> TOP["tecvidokulu-gizlilik.html"]
  AN["🚗 Arabam Nerede"] -. privacy .-> ANP["arabamnerede-gizlilik.html"]
  AN -- "reads at launch" --> FL["arabamnerede-flags.json"]
  OLD["elbirbot.web.tr/muminquran/…<br>(old versions)"] -- redirect --> IDX
  VA["🛡️ Veilo Authenticator<br>Veilo Enterprise"] --> ECO["auth.veilo.tr/#ecosystem<br>(separate page)"]
```

These URLs are built into published apps. **Don't rename or delete the files**: users on older versions would get a blank page, and Google Play may flag an app whose privacy policy URL is broken.

---

## ✏️ Updating

| What changed | What to do |
|---|---|
| New project | Add a card to the right section in `index.html` (title, summary, `<details>`, button) |
| New Veilo product | Add it here **and** in `veilo-authenticator/docs/index.html` (#ecosystem) |
| An app processes new data | Add a clause to that app's `*-gizlilik.html` and update the date |
| Toggle an Arabam Nerede feature | Edit `arabamnerede-flags.json` |

The page is a single HTML file: no build step, no JavaScript libraries, no cookies or analytics. To try it locally, open the file in a browser. GitHub Pages publishes a few minutes after a push to `main`.

---

<p align="center"><sub>Idea and development: Süleyman Elbir and Ertuğrul Elbir</sub></p>
