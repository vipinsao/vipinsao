# Vipin Chandra Sao

**Full-stack developer** with 1 year of production experience in TypeScript, React, Node.js, Express
and PostgreSQL, working on a US e-commerce operations platform. Strongest in backend work:
marketplace API integrations (Amazon SP-API, Shopify), SQL performance and production debugging. I
also build LLM features with the Claude API, with rules in code and human approval around the model.

`TypeScript · React · Node.js · PostgreSQL · Claude API` · RAG & LLM evals

🌍 **Remote from India (UTC+5:30)**, working 09:00–18:00 IST. Open to full-time remote roles.

📧 [vipinc.sao@gmail.com](mailto:vipinc.sao@gmail.com) · [LinkedIn](https://linkedin.com/in/vipinsao) · [Portfolio](https://portfolio-latest-y5jf.vercel.app) · [Freelance on Contra](https://contra.com/vipinsao)

---

### Now: AI Software Developer at CR Fence & Rail (Dec 2025 – present, remote)

- Build and maintain a production operations platform that runs sales, ads, pricing and fulfillment
  across five marketplaces in the US and Canada.
- Cut a monitoring dashboard's load time from **26.4s to 2.7s**: it was fetching 32,000+ rows page by
  page only to count them. Moved the counting into PostgreSQL functions and ran independent queries
  in parallel.
- Stopped Shopify from selling **1,457 units** it could not ship: traced them to locations that only
  mirror other warehouses, then corrected those with a script that has a dry run, a snapshot,
  rollback and read-back checks.
- Fixed shipping-label purchases that failed on API rate limits (HTTP 429): moved all 70 call sites
  to one throttled client that only retries when a repeat purchase is impossible.
- Main developer of a competitor-tracking dashboard (Amazon, Wayfair, Home Depot); replaced estimated
  sales for the company's own products with real Amazon SP-API data.
- Wrote about 150 SQL migrations, and built SKU profit reports whose sales totals match Amazon Seller
  Central.
- Built an AI pricing tool on the Claude API: code holds every suggested price to margin and
  daily-change limits, and a person must approve it before it can be sent to Amazon.
- Fixed AI competitor matching after the model rated spray paint a 0.99 match for a handrail cover:
  rules in code now reject unrelated products first.

**Before this:** I finished my degree in 2023 and spent the next two and a half years teaching
myself and building, including a two-month research internship in late 2024 and the two
open-source pull requests below.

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
instead of guessing. On a 58-question test set, the right passage is in the top 5 for 38 of the 40
answerable questions (95%), and 13 of the 18 unanswerable ones are refused. That measures retrieval,
not answer quality; keyword search alone does just as well, and the repo says so. 113 tests.
`React · RAG · Tesseract.js OCR · Transformers.js · Groq`

**[Social Share](https://github.com/vipinsao/ai-saas-webapp)**: upload an image once and get every
social platform's crop, processed locally with `sharp`, scoped per user and quota-capped; 195
tests in about five seconds. `Next.js · TypeScript · Prisma · sharp · Clerk`

---

### Open source (projects I don't maintain)

- **[kestra](https://github.com/kestra-io/kestra/pull/12605)** (30k+★): PR #12605, merged Nov 2025.
  Investigated issue #12583 ("Invalid date" in the Gantt view) and opened the pull request; the
  maintainer replaced my guards with a simpler fix and merged it.
- **[EXXETA/trufos](https://github.com/EXXETA/trufos/pull/416)**: PR #416, merged Jun 2025. Built
  the first version of HTTP header autocomplete for an Electron REST client; the maintainer refined
  it and merged it.

---

### Skills

| | |
|---|---|
| **Languages** | TypeScript · JavaScript · SQL · Python |
| **Frontend** | React.js · Next.js · Tailwind CSS |
| **Backend** | Node.js · Express.js · REST APIs · GraphQL · webhooks · job queues · JWT authentication |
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
