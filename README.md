# Github Repo Scanner

> Personal project exploring workflow automation, LLM integration, and REST API orchestration that monitors multiple GitHub repositories, analyzes activity with **Google Gemini 2.0 Flash AI**, and delivers formatted daily reports directly to **Discord**.

![n8n](https://img.shields.io/badge/n8n-self--hosted-orange?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-2.0%20Flash-blue?style=flat-square)
![Discord](https://img.shields.io/badge/Discord-Webhook-5865F2?style=flat-square)
![GitHub API](https://img.shields.io/badge/GitHub-REST%20API-181717?style=flat-square)

---

## What It Does

Runs on a configurable schedule, fetches the latest **commits**, **pull requests**, and **issues** from multiple GitHub repositories simultaneously, sends the structured data to Gemini AI for analysis, and delivers a clean formatted report to a Discord channel — fully automated, zero manual effort.

---

## Workflow Architecture

```
[Schedule Trigger]
        ↓
[Set Node] — define target repos as array
        ↓
[Split Out] — iterate one repo at a time
        ↓
[Commits API] ──┐
[Pulls API]   ──┼──→ [Merge] → [Structure Data] → [Gemini 2.0 Flash] → [Clean Text] → [Discord] → [Wait]
[Issues API]  ──┘
```

Each repo runs through the **entire pipeline independently**, producing one dedicated Discord report per repository per schedule run.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| **n8n** (self-hosted) | Workflow automation engine |
| **GitHub REST API** | Source of repository activity data |
| **Google Gemini 2.0 Flash** | AI-powered analysis |
| **Discord Webhook** | Automated report delivery |

---

## Project Structure

```
github-pulse-discord-bot/
├── workflow.json        # n8n workflow — importable into any n8n instance
├── README.md            # This file
└── screenshots/
    └── preview.png      # Sample Discord report screenshot
```

---

## ⚡ Rate Limits

| Service | Free Tier Limit |
|---|---|
| GitHub API | 5,000 requests/hour (authenticated) |
| Gemini 2.0 Flash | 15 requests/minute, resets daily |
| Discord Webhook | 30 requests/minute per webhook |

> For daily/weekly scheduled runs, free tiers are more than sufficient.

---

## License

MIT — free to use, modify, and distribute.
