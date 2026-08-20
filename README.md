# Vipin Chandra Sao

**Full-stack engineer, backend-leaning — marketplace API integrations, data pipelines,
and LLM-backed features in production.**
TypeScript · Node.js · React · PostgreSQL · Amazon SP-API · Claude & Gemini APIs

🌍 **Open to remote roles worldwide — full-time, available now.**
Based in India (UTC+5:30). I work 10:00–19:00 IST as standard, which gives
**~6.5h daily overlap with Central European hours** and **~4.5h with Japan**.
For US teams I'll take East Coast mornings — 09:00–12:00 ET is 18:30–21:30 my
time. US Pacific hours I can't cover honestly, so I won't claim them.

📧 [vipinc.sao@gmail.com](mailto:vipinc.sao@gmail.com) · [LinkedIn](https://linkedin.com/in/vipinsao) · [Portfolio](https://portfolio-latest-y5jf.vercel.app)

**Merged into projects I don't maintain**

- **[kestra](https://github.com/kestra-io/kestra/pull/12605)** (27.9k★) — PR #12605, merged Nov 2025.
  Picked up filed issue #12583: the Gantt view rendered "Invalid date" for executions that never
  started. Added defensive date parsing.
- **[trufos](https://github.com/EXXETA/trufos/pull/416)** — PR #416, merged Jun 2025.
  HTTP header autocomplete for an open-source Electron REST client. +495/−74 across 8 files, over
  several rounds with the maintainer: a `useMemo` pass for re-render cost, then a rework from a
  portal-based dropdown to shadcn's combobox. `React · TypeScript · shadcn/ui`

---

### What I've built

Three years writing software; the last eight months full-time at **Tailwind Marketing** as an
AI Software Developer, on an internal multi-channel e-commerce operations platform — marketplace
API integrations, catalog data pipelines, an email/SMS notification service, and a fifteen-tab
analytics frontend.

- **Ownership** — sole author of five production subsystems; 97% of that analytics frontend and
  86% of its backend; 180 merged PRs and 149 SQL migrations; second of thirteen contributors.
- **Specialisation** — roughly two `fix:` commits for every `feat:` commit. I work on the class of
  bug that returns a *plausible wrong answer* instead of an error.

---

### Production work

*Product lines and internal system names omitted; the mechanisms and methods are mine to describe.*

**A dashboard that was confidently wrong for months**

A paginated query looped over ranged offsets with no `ORDER BY`. Postgres guarantees no stable row
order across separate queries, so successive pages overlapped — the loop returned the expected row
count, but after de-duplication it was 11.4% short. The dashboard under-reported, and the
period-over-period trend read −8.2% when the truth was −14.9%. The bug imitated a business story.
It was identical across five consecutive runs, which is exactly why nobody caught it: a stable
wrong query plan looks like data, not like a defect. Fixed, then written up as a standing rule and
an audit method for every other ranged pagination loop in the codebase.

**A vendor plan that died on day two of every month**

A 5,000-request monthly API plan, burned in about 48 hours by an uncapped five-minute refresh job,
then dead for four weeks. I built a Postgres-backed atomic budget governor — a usage table plus
consume/remaining stored procedures — and routed all seven consumers through it.

- Per-consumer daily caps summing to ~99% of plan, sized to survive a 32-day billing cycle.
- Serving every consumer daily is arithmetically impossible inside that budget, so the allocation
  rotates rather than covers.
- Fixed a starvation bug on the way: one job had no per-item cursor, re-fetched the same first N
  items every run, and had never reached most of the set.

Continuous month-long coverage, no plan upgrade.

**A fail-closed gate for automated writes to live listings**

Automated writes to live marketplace listings had no fail-closed gate — one unguarded write could
collapse a whole product range's images from nine to two. I traced every live-write path to the
single writer they converge on and enforced the gate there rather than patching each caller: a
feature flag that refuses on false and on a missing or unreadable row, provenance required on every
write, fan-out detection on all fields rather than media only, and schema validation where an
unfetchable schema is a refusal, not a warning.

The original design had also missed a second fan-out axis — parent/child listing variations, where
one write silently changes every child while the log records a single write.

**Saying no, with numbers**

Asked whether we could automatically mirror listing content across every sales channel, I measured
it instead of estimating it and returned a documented *no*, with three ceilings:

- **Write access** — 1 of 5 channels. I probed each write surface live rather than trusting the
  docs; one API introspected to zero mutations under every grantable scope.
- **Source coverage** — 33% of target listings had complete source content.
- **Image compliance** — 10%. The destination wants a ≥2000px hero; the median source asset's
  longest side was 720px. That's a photography budget, not an engineering task.

The work went to the layers that were actually automatable.

**Shorter ones**

- A timezone double-offset that made every "day" run 07:00→07:00. Rewrote the function to be
  timezone-independent, covered by 44 tests across four zones including the 23- and 25-hour DST days.
- A metric I shipped flagged as untrustworthy rather than silently corrected. A plausible fixed
  number would have been worse than an honest gap.
- The discovery that the repo's type-check gate was a no-op. I proved it by planting a broken file
  and watching the check exit 0.

**LLM work.** Claude and Gemini APIs in production for classification, extraction, and content and
review analysis — outputs source-fenced to stored data, so the feature reports a gap instead of
inventing a figure, and human-in-the-loop approval on the write paths.

---

### Personal projects

**[Smart Ingredient Analyzer](https://github.com/vipinsao/Smart-Ingredient-Analyzer)**
Scan a food label, get a grounded verdict per ingredient plus allergen flags. OCR runs server-side
with a pre-processing pass that lifted Tesseract's confidence from 57 to 67 on the sample label.
Each ingredient is then looked up by **hybrid retrieval (BM25 + dense embeddings)** over an 839-chunk
corpus built from Open Food Facts taxonomies, and the model must cite a passage that was actually
retrieved — a citation that doesn't resolve is rejected evidence, and anything the corpus doesn't
cover is refused rather than guessed. Allergen flags and the health score are computed in code, never
asked of the model.

A `npm run eval` harness over 58 labelled questions gates CI. Measured: **recall@5 95%**, abstention
precision 100% / recall 72%. The ablation table is in the README — including the result that hybrid
did **not** beat BM25 alone on this corpus.
`React · Vite · Node/Express · Tesseract.js · Transformers.js · Groq`

**[AI Interview Platform](https://github.com/vipinsao/ai-interview-platform)**
Voice-based mock interviews with an AI interviewer, scored per answer against explicit criteria.
Speech in and out runs on the browser-native Web Speech API — no vendor key in the client, nothing
to pay for, and 76.8 kB of route JS became 13.5 kB when the paid voice SDK came out of the project.
`Next.js · Supabase · Web Speech API · shadcn/ui`

**[Social Share](https://github.com/vipinsao/ai-saas-webapp)**
Upload an image once and get every social platform's crop back, processed locally with `sharp`
rather than a hosted media API. Owner-scoped storage with path-traversal validation, upload
sniffing by binary signature, and a quota. 179 tests run in about five seconds with no accounts,
no database and no network.
`Next.js · TypeScript · Prisma · sharp · Clerk`

**[Auth Service](https://github.com/vipinsao/mern-auth-service)**
A production-shaped authentication service: access and refresh tokens with rotation and reuse
detection, bcrypt credential handling, request validation at the edge, layered
controller/service/entity separation, structured logging, and integration tests that run against a
real database.
`TypeScript · Express · PostgreSQL · TypeORM · JWT · Jest`

---

### Stack

| | |
|---|---|
| **Languages** | TypeScript · JavaScript · Python · SQL |
| **Backend** | Node.js · Express · PostgreSQL · Supabase · REST APIs · webhook signature validation · stored procedures |
| **Frontend** | React · Next.js · Tailwind CSS · shadcn/ui |
| **Integrations** | Amazon SP-API · Twilio · Shopify · scheduled jobs · Playwright |
| **AI** | Claude · Gemini · Groq — source-fenced output, human-in-the-loop write paths, OCR pipelines |
| **Infra** | Docker · DigitalOcean · Vercel |

---

**What I'm looking for:** a full-time remote backend or full-stack role, ideally somewhere that
cares about data correctness. Open to APAC, EU and US-remote; particularly interested in Japan.
Available immediately.

📧 [vipinc.sao@gmail.com](mailto:vipinc.sao@gmail.com) — I reply within 24 hours.
