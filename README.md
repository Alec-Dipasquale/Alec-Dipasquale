# Hi, I'm Alec 👋

**Software Engineer · Android, AI agents & cloud** · New Jersey

[**Portfolio**](https://alec-dipasquale.com) · [**LinkedIn**](https://www.linkedin.com/in/alec-t-dipasquale/) · alecdipasquale@gmail.com

I shipped an Android launcher to Google Play on my own, cloud backend included. Right now I'm the sole software engineer at a large construction company, building its internal tools on Microsoft 365 (TypeScript, C#/.NET, Power Platform). Before that I built Android launchers at ReachMobi, including News Home (5M+ installs).

Most of that work lives in private repos, so this page shows what I can share. Full write-ups, demos and diagrams are on [my portfolio](https://alec-dipasquale.com).

---

## 📱 NextUp Launcher · shipped solo

<div align="center">
  <img src="assets/nextup-carousel.webp" width="560" alt="NextUp Launcher themes sweeping across a row of phones"/>
</div>

A custom Android home screen that re-themes every icon on the phone. I designed, built and shipped it on my own: the Kotlin/Compose app, the Firebase backend that renders the themes, Play Billing, the store listing and user support.

- Real-time drag & drop with hover highlights, folders with in-place renaming, multi-cell spanning grid
- Swipe-to-reveal content feed, DataStore Proto persistence
- Fully Compose UI with event-based MVVM

🔗 [Showcase repo](https://github.com/Alec-Dipasquale/NextUp-Launcher-Showcase) · [Product page](https://glacira-ltd.com/nextup-presentation.html) · [Write-up](https://alec-dipasquale.com/work/nextup.html)

---

## 🎨 Icon-Theming Engine · NextUp's backend

<div align="center">
  <img src="assets/icon-pipeline.png" width="760" alt="Discord's icon going through the pipeline: source, edges, distance field, then carved gold, blueprint, neon and pixel retro themes"/>
</div>

Every app on a user's phone gets re-rendered into a theme, including apps no icon pack has ever drawn. The engine analyzes each icon with classical computer vision, then redraws its structure in a material.

- **Edges:** Canny edge detection traces the lines that make the logo recognizable
- **Distance field:** a Euclidean distance transform turns that flat drawing into depth for bevels, glows and rim shading
- **Themes:** each theme is its own effect function over the same structure, so one analysis feeds every style
- **Delivery:** Firebase Cloud Functions, with a Firestore transaction lock so an icon + theme is only ever rendered once, a versioned cache, and on-device caching

🛠 TypeScript · Node.js · sharp · Firebase Cloud Functions · Firestore — 👉 [**How it works, stage by stage**](https://alec-dipasquale.com/work/icon-engine.html)

---

## 🎙️ Agentic Meeting Assistant

```mermaid
flowchart LR
  A["Meeting audio<br/>WASAPI loopback"] --> B["Whisper<br/>local GPU"]
  B --> C["Claude agent<br/>action items, noise filter"]
  C --> D["MCP server<br/>16 tools"]
  D --> E["Other agents<br/>follow-ups, tasks"]
```

Live meeting transcription on my own GPU, a Claude agent that pulls out action items while people talk, and an MCP server so other LLM agents can search the transcripts and act on them. Built solo.

👉 [Write-up](https://alec-dipasquale.com/work/meeting-assistant.html)

---

## 🏋️ Lifting Ledger · Kotlin Multiplatform

<table>
<tr>
<td align="center"><img src="assets/lifting-start.webp" width="200" alt="Starting a workout"/><br/><sub>Start a workout</sub></td>
<td align="center"><img src="assets/lifting-search.webp" width="200" alt="Exercise search with muscle-group filters"/><br/><sub>Search by muscle group</sub></td>
<td align="center"><img src="assets/lifting-finish.webp" width="200" alt="Finishing a workout and the calendar log"/><br/><sub>Finish &amp; calendar log</sub></td>
</tr>
</table>

A workout logger with one shared Kotlin core behind a Jetpack Compose Android app and a SwiftUI iOS client: session logging, calendar history and filtered exercise search.

🛠 Kotlin Multiplatform · Compose · SwiftUI · Room — 🔗 [Showcase repo](https://github.com/Alec-Dipasquale/Lifting_Ledger_Showcase) · [Write-up](https://alec-dipasquale.com/work/lifting-ledger.html)

---

## 🎬 Automated Ad Pipeline

<table>
<tr>
<td align="center"><img src="assets/ad-carousel.webp" width="200" alt="Generated carousel ad: themes sweeping across a curved arc"/><br/><sub>Carousel ad</sub></td>
<td align="center"><img src="assets/ad-neon.webp" width="200" alt="Generated hybrid ad with a neon theme reveal"/><br/><sub>Hybrid ad · neon</sub></td>
<td align="center"><img src="assets/ad-glass.webp" width="200" alt="Generated hybrid ad with a glass theme reveal"/><br/><sub>Hybrid ad · glass</sub></td>
</tr>
</table>

Every one of these ads came out of code, not an editor. You describe an ad in a JSON spec and the pipeline renders it in each aspect ratio, pairing AI-generated lifestyle footage (Kling) with NextUp's real theme renderer for the product shots, composited with ffmpeg.

🛠 Node.js · ffmpeg · sharp · generative video — 🔗 [Write-up](https://alec-dipasquale.com/work/ad-pipeline.html)

---

## More projects

<table>
<tr>
<td width="50%" valign="top" align="center">
  <img src="assets/stellar-chat.webp" width="200" alt="Stellar AI home screen and chat"/>
  <br/><b><a href="https://github.com/Alec-Dipasquale/stellarai">Stellar AI</a></b>
  <br/>OpenAI-powered Android astrology app: chat, personalized horoscopes and daily fortunes.
  <br/><sub>Compose · OpenAI API · Firebase Auth · Room · Koin</sub>
</td>
<td width="50%" valign="top" align="center">
  <img src="assets/wordpath.webp" width="200" alt="WordPath word-puzzle game, solved board"/>
  <br/><b><a href="https://alec-dipasquale.com/work/wordpath.html">WordPath</a></b>
  <br/>Browser word-puzzle game with a fully tested rules engine. <a href="https://alec-dipasquale.com/work/wordpath.html">Play it →</a>
  <br/><sub>JavaScript · node:test · Playwright</sub>
</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">
  <img src="assets/job-search-hq.webp" width="100%" alt="Job Search Command Center dashboard, shown with demo data"/>
  <br/><b><a href="https://alec-dipasquale.com/work/job-search-agent.html">Job Search Command Center</a></b>
  <br/>An agent system built on Claude Code that scans job boards, verifies openings, maps application forms and drafts answers every morning. I make every final submit. <sub>(Shown with demo data.)</sub>
</td>
<td width="50%" valign="top">
  <img src="assets/reachmobi.webp" width="100%" alt="News Home and Weather Mode launcher screens"/>
  <br/><b><a href="https://alec-dipasquale.com/work/reachmobi.html">News Home &amp; Weather Mode</a></b> · ReachMobi, 2022–2024
  <br/>Android launchers I built on a small team. News Home reached 5M+ installs; Weather Mode lives on as All Weather Mode on Google Play.
</td>
</tr>
</table>

---

**Stack:** Kotlin · Jetpack Compose · Kotlin Multiplatform · TypeScript · C#/.NET 8 · Firebase · Azure Functions · Claude / MCP

⚡ Off the clock: lifting, and theorycrafting the most broken *Path of Exile* builds possible.
