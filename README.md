# Vipin Chandra Sao

**Full-stack developer** with 1 year of production experience building TypeScript applications
(React, Node.js, PostgreSQL) for a US e-commerce business on five marketplaces: REST APIs, SQL
migrations, Amazon SP-API and Shopify integrations, and Claude API features with guardrails and
human approval. I build with Claude Code and test every change.

`TypeScript · React · Node.js · PostgreSQL · Claude API` · RAG & LLM evals

🌍 **Remote from India (UTC+5:30)**, working 09:00–18:00 IST. Open to full-time remote roles.

📧 [vipinc.sao@gmail.com](mailto:vipinc.sao@gmail.com) · [LinkedIn](https://linkedin.com/in/vipinsao) · [Portfolio](https://portfolio-latest-y5jf.vercel.app) · [Freelance on Contra](https://contra.com/vipinsao)

---

### Now: AI Software Developer at CR Fence & Rail (Dec 2025 – present, remote)

- Build and maintain the company's internal operations platform (TypeScript, Node.js, Express,
  React, PostgreSQL) that runs sales, ads, pricing and fulfillment on five marketplaces in the US
  and Canada.
- Primary author of the Marketing Intelligence dashboard: a competitor tracker for Amazon, Wayfair
  and Home Depot built on real SP-API sales data, plus an AI miner that pulls recurring complaints
  from competitors' 1- to 3-star reviews.
- Built an Amazon Ads (PPC) console and a margin-based pricing flow where AI only recommends:
  guardrails, what-if previews and human approval before any write to Amazon (48 live price
  recommendations, 0 guardrail violations).
- Built SKU profitability reports from Amazon DataKiosk that match Seller Central; cut the API
  health scorecard's load time from 26.4s to 2.7s; wrote 140+ SQL migrations.
- Own order tracking and shipments: closed 16 tracked production bugs, removed 1,457 units of
  phantom stock from Shopify listings, and shipped a supplier messaging module with 433 tests.
- Added Claude API features with safety checks: competitor matching that falls back to rules, a
  weekly vision check that flags wrong product images, and review summaries that drop any number
  not in the source text.
- Build daily with Claude Code (AI coding agent), and review and test every change before release.

**Before this:** I finished my degree in 2023 and spent the next two and a half years teaching
myself and building, including a two-month research internship in late 2024 and the two merged
open-source PRs below.

---

### Projects

**[Campaign Engine](https://github.com/vipinsao/Campaign_project)** · [live demo](https://campaign-project-ke4v.onrender.com/shop)
(first load can take ~30s on free hosting). Email/SMS campaign engine: AI reply sorting can only
add people to the do-not-contact list; prompt changes must pass a golden eval set; quiet hours in
the recipient's own timezone; each message is claimed by one worker. 610 tests in CI (unit,
integration, invariants). `TypeScript · Node.js · PostgreSQL · React · Claude API`

**[Auth Service](https://github.com/vipinsao/auth-service)**: login service with a React demo UI.
JWT in httpOnly cookies, refresh tokens that rotate on every use (reusing an old one ends the
session), role-based access (RBAC) and login lockout; 104 tests on PostgreSQL. I also found and
fixed a bug in my own code that let any password log in: a missing `await` on `bcrypt.compare`.
`TypeScript · Express · PostgreSQL · TypeORM · JWT · React · Docker`

**[Smart Ingredient Analyzer](https://github.com/vipinsao/Smart-Ingredient-Analyzer)**: RAG app
that reads a food-label photo and explains each ingredient with a cited source, or says it has none
instead of guessing. A 58-question eval in CI finds the right source in the top 5 results 95% of the
time (keyword and hybrid search tied, and the comparison is published in the repo); 113 tests.
`React · RAG · Tesseract.js OCR · Transformers.js · Groq`

**[Social Share](https://github.com/vipinsao/ai-saas-webapp)**: upload an image once and get every
social platform's crop, processed locally with `sharp`, scoped per user and quota-capped; 187
tests in about five seconds. `Next.js · TypeScript · Prisma · sharp · Clerk`

---

### Open source (merged into projects I don't maintain)

- **[kestra](https://github.com/kestra-io/kestra/pull/12605)** (30k+★): PR #12605, merged Nov 2025.
  Diagnosed issue #12583 and added defensive date parsing to fix the Gantt view's "Invalid date"
  for never-started executions.
- **[EXXETA/trufos](https://github.com/EXXETA/trufos/pull/416)**: PR #416, merged Jun 2025. Built
  HTTP header autocomplete for an Electron REST client (+495/−74 lines, 8 files), refined through
  maintainer review.

---

### Skills

| | |
|---|---|
| **Languages** | TypeScript · JavaScript · SQL · Python |
| **Frontend** | React.js · Next.js · Tailwind CSS |
| **Backend** | Node.js · Express.js · REST APIs · GraphQL · webhooks · job queues |
| **Databases** | PostgreSQL · MongoDB · Supabase · data modeling · SQL migrations |
| **AI / LLM** | Claude API (tool use, vision) · RAG · embeddings · prompt engineering · LLM evals · Claude Code |
| **Tools** | Git · Docker · Jest · Playwright (E2E) · GitHub Actions · Linux |

---

### Where I can work

My standard day is 09:00–18:00 IST. That gives about 4.5–5.5h of overlap with Central Europe
(depending on daylight saving), 6.5h with Singapore and 3.5–4.5h with the UK. US teams work best
with me where the team is async-first.

📧 [vipinc.sao@gmail.com](mailto:vipinc.sao@gmail.com): I reply within 24 hours.
