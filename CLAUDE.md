# CLAUDE.md — Project Context & Conventions

> This file is the shared brain for this project. Both team members run Claude Code locally,
> and this file ensures every session starts with the same context.
> **Keep this updated** as decisions are made.

---

## 🧭 Project Overview

- **Product:** AI-powered GCC (Global Capability Center) Sales Enablement Platform for the Mortgage Industry
- **Stage:** Early — migrating from Claude.ai conversations into a structured codebase
- **Core Problem:** Mortgage companies running or setting up GCCs lack intelligent sales enablement tooling — reps are under-equipped to sell, onboard, and retain GCC clients effectively
- **Who it's for:** Sales teams, account managers, and leadership at mortgage GCCs — and the enterprises evaluating or running them
- **Core Value Prop:** Give mortgage GCC sales teams AI-native tools to move faster, close better, and operate smarter — from prospecting to post-sale enablement

---

## 👥 Team

| Person | Role | Tool |
|---|---|---|
| [Your name] | Technical co-founder / builder | Claude Code (terminal) |
| Priyanka | Co-founder (strategy / non-technical) | Cowork (desktop) + Claude Code |

### Collaboration Setup
- **Shared repo:** GitHub (private) — single source of truth
- **AI context:** This `CLAUDE.md` + `/docs` folder — read by both Claude Code instances
- **PRD & strategy docs:** Drafted in Notion/Google Docs → committed to `/docs/PRD.md`
- **Sync workflow:** Always `git pull` before starting a Claude Code session

---

## 🎯 Product Scope

### What it does
- Enables GCC sales teams in the mortgage space to run structured, AI-assisted sales motions
- Surfaces relevant mortgage industry intelligence, deal context, and competitive positioning at the point of sale
- Automates sales collateral generation, proposal building, and follow-up workflows
- Tracks GCC-specific KPIs (staffing ramp, cost-per-seat, SLA performance) to support value-selling conversations
- Helps reps navigate complex mortgage regulatory and operational context without deep domain expertise

### Key Use Cases
1. **Prospect intelligence** — AI-generated briefs on target mortgage firms, their GCC maturity, pain points
2. **Pitch & proposal generation** — Auto-generated, customised decks and proposals for GCC engagements
3. **Objection handling** — AI assistant trained on mortgage GCC-specific objections and responses
4. **Onboarding playbooks** — Structured ramp guides for new GCC sales reps
5. **Deal coaching** — Real-time guidance on deals in-flight based on stage, stakeholder, and risk signals

---

## 🛠️ Tooling Decisions

### Claude Code (primary dev tool)
- Both team members run Claude Code locally in their terminals
- Claude Code reads this file automatically at the start of every session
- Used for: writing features, refactoring, debugging, running tests

### Cowork (for Priyanka)
- Anthropic's desktop agent for non-technical knowledge work
- Runs locally on macOS (Claude Max subscription required)
- Used for: managing files, drafting docs, strategy work, market research

### GitHub
- All code and context lives here
- Branches per feature, PRs for review
- Committing decisions and docs = updating shared AI context

---

## 📁 Repo Structure

```
/
├── CLAUDE.md                ← You are here. Shared AI context.
├── docs/
│   ├── PRD.md               ← Full Product Requirements Document
│   ├── decisions.md         ← Key decisions log (date + rationale)
│   ├── architecture.md      ← Tech architecture notes
│   ├── market-research.md   ← GCC + mortgage industry research
│   └── personas.md          ← ICP and buyer personas
└── [source code]
```

---

## 👤 Target Customer (ICP)

- **Industry:** Mortgage — originators, servicers, title companies, wholesale lenders
- **Segment:** Companies running or evaluating GCCs (typically 500+ employee firms)
- **Buyer:** VP Sales, Head of GCC Operations, Chief Revenue Officer
- **User:** Sales reps, account managers, GCC delivery leads
- **Geography:** US-headquartered mortgage firms with GCCs in India, Philippines, or Eastern Europe

---

## ⚙️ Tech Stack

> 📝 To be finalised — update once decided.

- **Frontend:** TBD (likely React or Next.js)
- **Backend:** TBD (likely Node.js or Python/FastAPI)
- **Database:** TBD (likely PostgreSQL + vector DB for AI features)
- **AI Layer:** Anthropic Claude API (claude-sonnet-4-6)
- **Hosting:** TBD (AWS / Vercel / Railway)
- **Auth:** TBD (Clerk / Auth0)

---

## 🔧 Key Commands

> 📝 Fill in once repo is bootstrapped.

```bash
# Install dependencies
npm install

# Run dev server
npm run dev

# Run tests
npm test

# Build for production
npm run build
```

---

## 📐 Conventions

- Branch naming: `feature/`, `fix/`, `docs/`
- Commit style: conventional commits (`feat:`, `fix:`, `chore:`, `docs:`)
- PRs reviewed before merging to `main`
- All major product/architecture decisions logged in `/docs/decisions.md`
- Keep language accessible — Priyanka reviews strategy docs, avoid jargon

---

## 🗒️ Decisions Log

| Date | Decision | Rationale |
|---|---|---|
| Apr 2026 | Product: AI GCC Sales Enablement for Mortgage | Identified gap in mortgage GCC market for intelligent sales tooling |
| Apr 2026 | Migrate project to Claude Code | Faster development, agentic coding, shared context via repo |
| Apr 2026 | Use GitHub as shared context layer | CLAUDE.md = shared AI memory across both team members |
| Apr 2026 | Priyanka uses Cowork, builder uses Claude Code | Right tool per role |
| Apr 2026 | PRD lives in /docs, committed to repo | Single source of truth for both Claude Code instances |
| Apr 2026 | Use Claude API (Sonnet) as AI backbone | Already in Claude ecosystem, best-in-class for enterprise reasoning |

---

## 🚀 Session Startup Checklist

Before every Claude Code session:
1. `git pull` — get latest context and code
2. Skim this file and `/docs` for any updates from Priyanka
3. Check `/docs/decisions.md` for anything new
4. Tell Claude Code what you're building today

---

## 📌 Notes for Claude

- This is an AI sales enablement platform for the mortgage GCC market — keep domain context in mind
- Mortgage GCCs are offshore/nearshore operations (India, Philippines, Eastern Europe) serving US mortgage firms
- Priyanka is non-technical — any shared docs should be plain English, no jargon
- We are a two-person founding team — prioritise shipping over perfect code
- When making architectural decisions, log them in `/docs/decisions.md`
- Always ask before introducing new dependencies
- The AI features are powered by the Anthropic Claude API — lean into this for all intelligence features
