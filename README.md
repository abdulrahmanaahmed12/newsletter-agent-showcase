# Newsletter Agent

> Weekly news research on the Gulf: from 3–5 hours to about 12 minutes.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Claude API](https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square) ![Tavily](https://img.shields.io/badge/Tavily-444444?style=flat-square) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=black) ![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

## Overview

A tool that turns a week of Gulf business and government news into a short, checked list. A person still approves every story.

## Features

- Collects news for the dates you choose
- Removes repeats and keeps what matters to the Gulf
- Checks each date
- The Claude API checks each story, writes a short summary and gives it a score
- You approve or reject, and it learns from your choices
- Saves to Word, Excel or HTML

## How it works

```mermaid
flowchart TD
    A[News feeds and web search] --> B[Remove repeats]
    B --> C[AI filter]
    C --> D[Date check]
    D --> E[Claude API: review, summary, score]
    E --> F{Approve?}
    F --> G[Word, Excel or HTML]
    F -. choices guide the next run .-> C
```

## Screenshots

<table>
<tr>
<td width="50%" align="center"><img src="images/news1.jpg" alt="Home"><br><sub>Home</sub></td>
<td width="50%" align="center"><img src="images/news2.jpg" alt="Results"><br><sub>Results</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/news3.jpg" alt="Analytics"><br><sub>Analytics</sub></td>
<td width="50%" align="center"><img src="images/news4.jpg" alt="History"><br><sub>History</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/news5.jpg" alt="Feedback"><br><sub>Feedback</sub></td>
</tr>
</table>

## Tech stack

- Node.js
- Express
- Claude API
- Groq
- Tavily
- Supabase
- HTML
- CSS
- JavaScript

> [!NOTE]
> The screens show demo data.
