# Hi, I'm Oleksii 👋

Full-stack developer from Ukraine (TypeScript, React Native, Node.js, Python). I build products end to end, from the idea to production: AI agents with tool calling, backends, CRM integrations, mobile apps, and the security around them.

- 3+ years of commercial experience (Luxoft, WrenchTech, freelance)
- Co-founder & CTO of **GetAdminly**, an AI administrator running in production
- 3 own apps live in the App Store, built and shipped solo
- Open to remote roles in **AI agents / AI engineering** and **application security**

## GetAdminly: AI administrator for appointment-based businesses

Co-founder & CTO (team of 3), since November 2026 · [getadminly.com](https://getadminly.com/en/) · [demo bot](https://t.me/getadminly_demo_bot) · [how it is built](https://getadminly.com/case/) · [security](https://getadminly.com/en/security)

An AI agent in Telegram answers a salon's customers, books, reschedules and cancels appointments in free slots, sends reminders and hands tricky conversations to a human. The owner gets a CRM and a weekly ROI report.

- **Agent:** TypeScript (Fastify) with its own tool-calling loop on the Claude API. The model decides what to do; code validates every action. Evals run on the real model, prompt injection included.
- **Data:** PostgreSQL as the source of truth, tenant isolation with row-level security, a transactional outbox, Twenty CRM, n8n.
- **Ops & security:** Docker Compose on Hetzner, Caddy, threat model, signed webhooks, encrypted secrets and backups, log monitoring with alerts and IP blocking, incident response plan.

The product's code is private. A public sample is below, and I'm happy to walk through the architecture in an interview.

### Public code: [getadminly-mcp](https://github.com/alexDemche/getadminly-mcp)

A **Model Context Protocol (MCP) server** that lets Claude Desktop, Claude Code or any MCP client query a demo salon: free slots, the calendar, customers (masked phones) and a weekly report. It has 6 read-only tools over stdio with Zod-validated parameters. Least privilege by design: no secrets, no network, no personal data. Tests cover indirect prompt injection and an end-to-end stdio run.

<img src="https://raw.githubusercontent.com/alexDemche/getadminly-mcp/main/docs/demo.gif" alt="Claude Desktop querying the demo salon through the MCP server" width="720">

## Apps in the App Store

| App | What it is | Stack |
| --- | --- | --- |
| [**Stoic Trainer**](https://apps.apple.com/us/app/stoic-trainer/id6760027172) | Daily Stoic practice: decision simulator, AI mentor, breathing, journal. Comes with a [Telegram bot](https://t.me/StoicTrainerBot) and an ESP32 device synced over Bluetooth LE | Expo, React Native, TypeScript, FastAPI, PostgreSQL, aiogram, OpenAI, BLE |
| [**Cringe or Based**](https://apps.apple.com/us/app/cringe-or-based-ai-lore/id6762367544) | Swipe game with AI-generated stories, brain age and collectible cards | React Native, Reanimated, Skia, Firebase Cloud Functions, OpenAI, AdMob |
| [**The Illusion of Choice**](https://apps.apple.com/us/app/the-illusion-of-choice-game/id6760952262) | Noir detective text RPG about manipulation in a 1960s ad agency | Expo, React Native, Zustand, Reanimated, RevenueCat |

All apps: [developer page in the App Store](https://apps.apple.com/us/developer/oleksii-demchenko/id1882384388). Their source code is private.

## Security

- Security built into my products: threat modelling, least privilege, PostgreSQL row-level security, HMAC webhooks, AES-256-GCM, OAuth, log analysis and incident response
- [**homelab**](https://github.com/alexDemche/homelab): my security lab with intentionally vulnerable apps (Juice Shop, DVWA, WebGoat) in Docker, bound to localhost; practice with Burp Suite
- Learning path: TryHackMe, OWASP Top 10, LLM security (prompt injection, tool permissions)

## Tech stack

**AI:** Claude API (tool calling, prompt caching), AI agents, MCP servers, evals, OpenAI API, structured output  
**Backend:** Node.js, Fastify, TypeScript, Zod, Python / FastAPI, PostgreSQL, Firebase, GraphQL, REST, webhooks  
**Frontend & mobile:** React, Next.js, React Native, Expo, Redux, MobX, Zustand, Reanimated  
**Integrations:** Twenty CRM, HubSpot API, n8n, Telegram Bot API  
**DevOps:** Docker Compose, Linux VPS, Caddy, Cloudflare (Workers, R2, DNS), GitHub Actions, Vitest, Jest  
**Other:** AdMob, RevenueCat, Bluetooth LE, ESP32

## Contact

- Telegram: [@erick_demche](https://t.me/erick_demche)
- Email: alexeyydemchenko@gmail.com
