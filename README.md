# Metabuild · Meta Build City

**We build software for construction, virtual events and AI agents — from Santiago, Chile.**
Most of our product code is private (it runs real customers), so this page is the map of what we ship. Each product links to its live site.

🌐 [metabuild.city](https://metabuild.city)

## Products

| Product | What it does | Live | Code |
|---|---|---|---|
| **Metabuild Agents** | AI agents that answer on WhatsApp, Instagram and Gmail for each organization, with per-org access, alerts and human handoff | [agents.metabuild.city](https://agents.metabuild.city) | 🔒 private |
| **Metabuild HUB** | Virtual fairs and metaverses in the browser: venues, stands, sponsor graphics, missions and a visitor passport | [hub.metabuild.city](https://hub.metabuild.city) | 🔒 private |
| **Metabuild BIM** | Construction coordination on the BIM model: IFC viewer, 4D/5D, issues, per-project access | [bim.metabuild.city](https://bim.metabuild.city) | 🔒 private |
| **Metabuild Sport** | Training and longevity platform for sports centers, web + mobile | [sport.metabuild.city](https://sport.metabuild.city) | 🔒 private |
| **Metabuild Smart** | A company operating system on Notion + Claude + skills, installed as a service | [metabuild.city](https://metabuild.city) | 🔒 private |
| **Metabuild Media** | Internal publishing factory: Notion → Instagram and LinkedIn | [media.metabuild.city](https://media.metabuild.city) | 🔒 private |

## Engineering behind the products

| Project | What it is | Code |
|---|---|---|
| **Lens** | MCP server + CLI for AI agents to analyze websites, mobile apps, Electron apps, binaries and Unity WebGL builds **statically, without executing them**. Target output is tagged as untrusted to stop prompt injection through tools. | 🟢 [open source (MIT)](https://github.com/marketingMBC/lens) |
| **Venue engine** | Pipeline that turns rescued 3D venues into playable Unity WebGL builds with our own player, cameras and HUD | 🔒 private |
| **Platform starter** | The mold every product is born from: Next.js + Supabase, multi-tenant, row-level security fail-closed | 🔒 private |
| **Agent OS** | Our own team of AI agents (Claude Code) with skills, evals and a council that votes blind on decisions | 🔒 private · open kit planned |
| **Motion factory** | Videos as code (HTML + GSAP → MP4) for every brand | 🔒 private |
| [mbc-uptime](https://github.com/marketingMBC/mbc-uptime) | Uptime monitor for our sites, on GitHub Actions | 🟢 public |

## Stack
Next.js · Supabase (Postgres + RLS) · Vercel · three.js · Unity WebGL / Meta Quest · Claude & MCP · n8n · Twilio / WhatsApp

---
Meta Build City SpA · Santiago, Chile · [metabuild.city](https://metabuild.city)
