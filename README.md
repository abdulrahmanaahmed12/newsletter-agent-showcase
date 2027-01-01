# Newsletter Agent

> Build a news digest from ready, tested sources or your own, with every story dated inside the range you choose.

**Live:** https://newsletter.abdulrahmanbh.com

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white) ![D1](https://img.shields.io/badge/D1-444444?style=flat-square)

## Overview

Anyone can set up their own newsletter from the site: countries, fields, language, sources and look. No code. The tool collects the news, keeps only what was published inside the chosen dates, and exports the result.

## Features

- Over 50 ready sources in Arabic and English, each labelled with its kind, plus your own feeds. Some give a headline and link only. "Tested" means the feed responds and its dates can be read
- Fields sit in seven sections that open into finer choices, such as football, volleyball or tennis under Sport
- Every source can be switched off, or reported with a reason
- Ready templates you can edit and save as your own: layout, colour, font, size, opening and closing lines
- One tap for all six Gulf countries, and leave out sport, greetings, obituaries, opinion or video
- Remove any story before sending, send by mail (opens in your own mail app), or add a weekly reminder to your calendar
- English headlines shown in Arabic in an Arabic newsletter, clearly labelled
- Stories are sorted by topic and country, with a free model filtering out foreign news
- A one-tap wider search when only a few stories match
- Ready issues in one tap: Bahrain news, Gulf economy, Gulf tech
- Follow a name or a word, and its stories come first
- Optional phone alert when a followed name is in the news
- Listen to the headlines with your device's voice
- First stories appear while the rest are still being checked
- The same story in Arabic and English is shown once, with both links
- Share an issue as a single link, with nothing stored on a server
- Saved issues open without a connection
- Strict date range based on the publisher's date; unclear dates are set aside for you to check
- Sources are refreshed automatically, with what is new and each source's status
- Filters for each run, search across issues, pinning and ordering
- Good or Not for me on each story; the tool learns your choices
- Charts by source, date and why stories were left out
- Export to Word, Excel, email page, copy or WhatsApp
- Optional Google sign-in to open your newsletter on any device
- Optional short summaries with your own free key
- Arabic and English, light and dark, phone and desktop

## How it works

```mermaid
flowchart TD
    A[Ready sources and your feeds] --> B[Publisher date check]
    B --> C[Remove repeats and apply your filters]
    C --> D[Review: keep, edit, order]
    D --> E[Word, Excel, email or WhatsApp]
    D -. your choices guide the next run .-> C
```

## Screenshots

<table>
<tr>
<td width="50%" align="center"><img src="images/news1.jpg" alt="Home"><br><sub>Home</sub></td>
<td width="50%" align="center"><img src="images/news2.jpg" alt="Results"><br><sub>Results</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/news3.jpg" alt="Analytics"><br><sub>Analytics</sub></td>
<td width="50%" align="center"><img src="images/news4.jpg" alt="Arabic interface"><br><sub>Arabic</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/news5.jpg" alt="Dark theme"><br><sub>Dark</sub></td>
<td width="50%" align="center"><img src="images/news6.jpg" alt="Templates"><br><sub>Templates</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/news7.jpg" alt="Sources"><br><sub>Sources</sub></td>
<td width="50%" align="center"><img src="images/news8.jpg" alt="Sections and finer choices"><br><sub>Sections</sub></td>
</tr>
</table>

## Tech

- Plain JavaScript in the browser, where data stays by default
- A small Cloudflare Worker that reads feeds on a schedule
- D1 for the refreshed sources and optional sync
