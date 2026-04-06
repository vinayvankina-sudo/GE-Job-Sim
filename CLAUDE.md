# GE Associate Job Sim — CLAUDE.md

## Project Overview

This is an AI-powered job simulation game for **Growth Equity Associate** candidates. The player steps into the role of a junior associate at a growth equity fund that makes **minority investments** (typically 10–40% stakes) in high-growth, capital-efficient businesses. The fund does NOT take control positions.

The game is designed to teach and test the real skills used in GE associate roles: evaluating founders, analyzing unit economics, building growth models, and writing investment memos — all within the constraints and dynamics unique to minority GE investing.

**Target users:** People preparing for GE associate interviews, analysts looking to break in, or anyone curious about what GE work actually looks like day-to-day.

---

## Fund Context (Stay Consistent Across All Scenarios)

- **Fund name:** Meridian Growth Partners
- **Fund size:** $800M Fund III
- **Strategy:** Minority growth equity — 10–40% stakes, no board control, pro-rata rights
- **Check size:** $15M–$60M
- **Target companies:** $5M–$30M ARR, growing 40%+, B2B SaaS, tech-enabled services, vertical software
- **Hold period:** 5–7 years, exit via strategic M&A or IPO
- **Key constraint:** Because we take minority positions, founder alignment and relationship quality matter enormously — we can't force outcomes

---

## Core Game Loop (One Full Session = One Deal)

1. **Briefing** — Player receives a deal memo stub: company name, sector, headline metrics, and a one-line pitch from the founder
2. **Diligence Phase** — Player has a limited "question budget" (e.g., 10 questions) to ask about the business. AI responds as the founder/CFO. Player must prioritize wisely.
3. **Model Phase** — Player inputs assumptions into a simplified growth model (ARR bridge, unit economics, implied valuation). Pre-built UI inputs, not a spreadsheet.
4. **Decision Phase** — Player writes a short investment recommendation (pass/proceed to IC) with a thesis and 3 key risks
5. **Scoring & Debrief** — AI evaluates the full session and gives structured feedback across 4 dimensions

---

## Scoring Rubric (Used by AI Judge)

Score each dimension 1–10, then give an overall score and a 2–3 sentence narrative verdict.

| Dimension | What's Being Evaluated |
|---|---|
| **Diligence Quality** | Did the player ask the right questions given limited budget? Did they probe minority-specific risks (founder control, drag-along, info rights)? |
| **Financial Logic** | Are their model assumptions reasonable? Do they understand ARR growth drivers, NRR, CAC payback? |
| **Risk Identification** | Did they flag the real risks? Minority-specific: lack of control, founder misalignment, cap table complexity |
| **Investment Thesis** | Is the recommendation clear, well-reasoned, and appropriately humble given minority position constraints? |

---

## GE-Specific Concepts to Embed Throughout

- **Minority dynamics:** No forced exits, no control rights, dependent on founder execution
- **Pro-rata rights:** Right to follow-on in future rounds to maintain ownership %
- **Information rights:** Negotiated right to receive monthly/quarterly financials
- **Drag-along / tag-along:** Protections in exit scenarios
- **NRR (Net Revenue Retention):** The north star metric for SaaS GE deals — should be >110% for strong businesses
- **Rule of 40:** Growth rate + EBITDA margin should exceed 40 for healthy SaaS
- **ARR bridge:** New ARR = Expansion + New Logo ARR − Churn
- **CAC payback period:** Months to recover customer acquisition cost — target <18 months
- **Founder alignment:** Critical in minority deals — we're betting on the jockey, not the horse

---

## First Scenario: "CloudShift"

**Company:** CloudShift
**Sector:** B2B vertical SaaS — cloud cost optimization for mid-market engineering teams
**HQ:** Austin, TX | **Founded:** 2020
**ARR:** $12M | **YoY Growth:** 67% | **NRR:** 108% | **Gross Margin:** 74%
**Burn:** $400K/month | **Runway:** 18 months | **Employees:** 62
**Founder:** Maya Patel, ex-AWS solutions architect, first-time CEO
**Ask:** $25M primary, pre-money valuation $120M (~10x ARR)
**Cap table:** Seed (Founder 58%, Employees 12%, Seed investors 30%)

**Hidden red flags:**
- NRR of 108% is pulled down by two large churned customers (a $1.2M logo left last quarter)
- Maya has never managed a team larger than 20 — org showing strain at 62 people
- The $120M valuation is being shopped to 3 other funds simultaneously
- Two seed fund investors have 1.5x liquidation preferences

---

## Tech Stack

- **Frontend:** React (Vite)
- **Styling:** Tailwind CSS
- **AI:** Anthropic API via fetch to `https://api.anthropic.com/v1/messages`
- **Model:** `claude-sonnet-4-20250514`
- **State:** React useState — no backend
