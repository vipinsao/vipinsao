# Vipin Chandra Sao

**Full-stack developer** with 1 year of production experience building and maintaining TypeScript
applications with React, Node.js, Express and PostgreSQL. Experienced in developing REST APIs,
integrating platforms such as Amazon SP-API and Shopify, and improving database performance. Strong
focus on backend engineering, automated testing and end-to-end feature ownership.

`TypeScript · React · Node.js · PostgreSQL · Claude API` · RAG & LLM evals

🌍 **Remote from India (UTC+5:30)**, working 09:00–18:00 IST. Open to full-time remote roles.

📧 [vipinc.sao@gmail.com](mailto:vipinc.sao@gmail.com) · [LinkedIn](https://linkedin.com/in/vipinsao) · [Portfolio](https://portfolio-latest-y5jf.vercel.app) · [Freelance on Contra](https://contra.com/vipinsao)

---

### Now: AI Software Developer at CR Fence & Rail (Dec 2025 – present, remote)

- Build and maintain a production e-commerce operations platform (TypeScript, React, Node.js,
  Express, PostgreSQL) that runs sales, advertising, pricing and fulfillment on five marketplaces in
  the US and Canada.
- Cut the API health dashboard's load time from **26.4s to 2.7s**: timed each step, moved the
  counting of 32,000+ rows from Node.js into PostgreSQL functions, and ran independent queries in
  parallel.
- Main developer of the Marketing Intelligence dashboard: tracks competitors on Amazon, Wayfair and
  Home Depot alongside real Amazon SP-API sales data, and uses AI to find recurring complaints in
  1- to 3-star competitor reviews.
- Built an Amazon Ads (PPC) console that suggests bids from each product's profit margin, and a
  pricing tool with guardrails, what-if previews and human approval before any write (48
  recommendations on live data, 0 guardrail violations).
- Own order tracking and shipping: fixed 19 tracked production bugs, mostly in marketplace and
  inventory syncs, and stopped Shopify from advertising 1,457 units that could not be shipped.
- Built SKU profit reports on Amazon DataKiosk with sales totals that match Seller Central; wrote
  150+ SQL migrations.
- Built a supplier messaging page that shows SMS, WhatsApp and email in one thread; the module ships
  with 433 passing tests.
- Added Claude API features backed by checks in code: rules reject wrong competitor matches, a
  weekly image check flags wrong product photos, and review summaries drop any number not in the
  source.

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

**[Smart Ingredient Analyzer](https://github.com/vipinsao/Smart-Ingredient-Analyzer)** · [live demo](https://smart-ingredient-analyzer.vercel.app).
RAG app that reads a food-label photo and explains each ingredient with a cited source, or says it has none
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
| **Databases** | PostgreSQL · MongoDB · Supabase · data modeling · SQL migrations · query optimization |
| **AI / LLM** | Claude API (tool use, vision) · RAG · embeddings · prompt engineering · LLM evals · AI guardrails |
| **Testing & Engineering** | Jest · Playwright · unit, integration and E2E testing · Docker |
| **Tools** | Git · GitHub Actions · Linux |

---

### Where I can work

My standard day is 09:00–18:00 IST. That gives about 4.5–5.5h of overlap with Central Europe
(depending on daylight saving), 6.5h with Singapore and 3.5–4.5h with the UK. US teams work best
with me where the team is async-first.

📧 [vipinc.sao@gmail.com](mailto:vipinc.sao@gmail.com): I reply within 24 hours.
