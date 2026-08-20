# Vipin Chandra Sao

**I build the measurement, not just the feature.** Retrieval systems, evaluation harnesses,
and the correctness apparatus that tells you whether something is actually right rather than
whether it merely looks right.
TypeScript · Node.js · PostgreSQL · React · RAG & retrieval evaluation · Amazon SP-API

🌍 **Remote from India (UTC+5:30) — 5.5h of daily overlap with Tokyo *and* with Central
Europe, on one ordinary working day.** Full-time, available now. Arithmetic at the bottom.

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

### The work I'd want to be hired for

A system that returns a *plausible wrong answer* fails the same way whether that answer came out
of a SQL query or a language model. Most of what I've shipped is the apparatus that catches it:
labelled eval sets, coverage reporting, abstention rules, citation checks, gates that fail closed.

**[Smart Ingredient Analyzer](https://github.com/vipinsao/Smart-Ingredient-Analyzer)** —
hybrid retrieval over an 839-chunk Open Food Facts corpus, with the evaluation wired into CI.
BM25, dense embeddings and reciprocal rank fusion are written by hand: at 839 chunks × 384
dimensions a brute-force scan is ~322k multiply-adds against a model call measured in hundreds of
milliseconds, so an index would buy an operational dependency and save nothing. That scan is
linear, so the argument expires in the low hundreds of thousands of chunks — and the code says so
rather than pretending the choice generalises.

The eval set is the part I'd want to be asked about. 58 hand-written questions: 40 with a
known-correct passage, 10 plainly out of corpus, and 8 whole-food ingredient names lifted off a real
label — `water`, `sugar`, `wheat flour` — that the corpus cannot answer *and* that share vocabulary
with passages which look like it should. Those 18 test refusal, not recall.

What it measures, and what it publishes anyway:

- **`npm run eval` gates CI** against a recall@5 floor — the build fails under it. Hybrid hits 95%.
- **Hybrid does not beat BM25 alone here** — not one query that lexical misses at k=5 and
  dense finds. Short entity-shaped passages whose titles contain the query terms almost
  verbatim is the situation lexical search was built for. That ablation table is in the repo
  README rather than deleted from it, and dense stays at reduced weight with the three
  questions where it earns its place printed by name.
- **The fusion weight is the middle of the flat region, not its argmax.** The sweep is flat
  from 0.2 to 0.7, and the argmax scores one question higher out of forty — noise, not a
  result. What does survive: weighting both retrievers equally costs 13 points of recall@1.
- **The abstention thresholds are deliberately not F1-optimal.** Tightening cosine from 0.42
  to 0.49 buys F1 0.88 over 0.84 — and starts refusing `carrageenan`, a real additive the
  corpus describes. Wrongly refusing an additive is worse than wrongly answering a whole
  food, so the shipped rule holds 100% abstention precision at 72% recall, and the five
  out-of-corpus questions it still answers are printed by name with what came back instead.
- Every verdict must cite a passage that was actually retrieved; a citation that doesn't
  resolve is rejected and the model asked again. Allergen flags and the health score are
  computed in code, never asked of the model.

`Node/Express · Transformers.js · Tesseract.js · React · Groq`

---

### Production work

I finished my degree in 2023 and spent the next two and a half years teaching myself and
building — including a two-month research internship in late 2024 and the two merged pull
requests above. Since December 2025 I've been full-time at **Tailwind Marketing** as an
AI Software Developer, on an internal multi-channel e-commerce operations
platform — marketplace API integrations, catalog pipelines, an email/SMS notification service, a
fifteen-tab analytics frontend, and Claude and Gemini in production for classification, extraction and
review analysis, source-fenced to stored data so the feature reports a gap rather than inventing a
figure. Sole author of five production subsystems; 97% of that frontend and 86% of its backend; 180
merged PRs and 149 SQL migrations; second of thirteen contributors. About two `fix:` commits per `feat:`.

*Product lines and internal system names omitted; the mechanisms are mine to describe.*

**A dashboard that was confidently wrong for months.** A paginated query looped over
ranged offsets with no `ORDER BY`. Postgres guarantees no stable row order across
separate queries, so successive pages overlapped: the loop returned the expected row count,
and after de-duplication it was 11.4% short. The period-over-period trend read −8.2% when
the truth was −14.9% — the bug imitated a business story. It was identical across five runs,
which is exactly why nobody caught it: a stable wrong query plan looks like data, not like a
defect. Fixed, then written up as a standing rule and an audit method for every other ranged
pagination loop in the codebase.

**Checks that never ran, reported as zero issues.** I'd built automated listing-quality checks across
three marketplaces; the reporting layer then treated a check that never executed identically to one
that found nothing. Per-check coverage reporting put true coverage at 19.3% of what the dashboard
claimed to inspect — the same shape as an eval suite that skips half its cases and reports green.

**A vendor plan that died on day two of every month.** 5,000 requests, burned in about 48 hours
by an uncapped five-minute refresh job, then dead for four weeks. I built a Postgres-backed atomic
budget governor — a usage table plus consume/remaining stored procedures — routed all seven
consumers through it, and sized per-consumer daily caps to ~99% of plan against a 32-day cycle.
The interesting part was the allocation: serving every consumer daily is arithmetically impossible
inside that budget, so it **rotates rather than covers**. One job turned out to have no per-item
cursor — it re-fetched the same first N items every run and had never reached most of the set,
which is starvation wearing the costume of throughput. Month-long coverage, no plan upgrade.

**A fail-closed gate for automated writes to live listings.** One unguarded write could collapse a
product range's images from nine to two — and had. I traced every live-write path to the single writer
they converge on and gated there rather than patching callers: refusal on a false, missing or unreadable
flag row; provenance required on every write; fan-out detection across all fields, not media only; an
unfetchable schema treated as refusal, not warning. The original design had missed a second fan-out axis
too — parent/child variations, where one write changes every child while the log records one.

**Saying no, with numbers.** Could we mirror listing content across every sales channel automatically? I
measured rather than estimated, and returned a documented *no*: write access on 1 of 5 channels (I probed
each surface live; one API introspected to zero mutations under every grantable scope), 33% of targets with
complete source content, and 10% image compliance against a ≥2000px hero requirement where the median
source asset's longest side was 720px — a photography budget, not an engineering task.

**Shorter ones.** A timezone double-offset that made every "day" run 07:00→07:00, rewritten
timezone-independent and covered by 44 tests across four zones including the 23- and 25-hour DST
days. · A metric I shipped and flagged untrustworthy rather than silently correcting — a plausible
fixed number is worse than an honest gap. · The repo's type-check gate was a no-op, which I proved
by planting a broken file and watching the check exit 0.

---

### Also on this profile

- **[AI Interview Platform](https://github.com/vipinsao/ai-interview-platform)** — voice mock interviews
  scored per answer against explicit criteria, on the browser-native Web Speech API; 76.8 kB of route JS
  became 13.5 kB when the paid voice SDK came out. `Next.js · Supabase · shadcn/ui`
- **[Social Share](https://github.com/vipinsao/ai-saas-webapp)** — every platform's crop from one upload,
  processed locally with `sharp`. Owner-scoped storage, path-traversal validation, upload sniffing by
  binary signature, 179 tests in five seconds with no accounts, database or network.
  `Next.js · TypeScript · Prisma · sharp · Clerk`
- **[Auth Service](https://github.com/vipinsao/mern-auth-service)** — access and refresh tokens with rotation
  and reuse detection, layered controller/service/entity separation, integration tests against a real
  database. `TypeScript · Express · PostgreSQL · TypeORM · Jest`

---

### Stack

| | |
|---|---|
| **AI / retrieval** | BM25 · dense embeddings · reciprocal rank fusion · labelled eval sets · abstention & citation enforcement · Claude · Gemini · Groq · Transformers.js |
| **Languages** | TypeScript · JavaScript · Python · SQL |
| **Backend** | Node.js · Express · PostgreSQL · Supabase · REST APIs · webhook signature validation · stored procedures |
| **Frontend, infra, integrations** | React · Next.js · Tailwind · shadcn/ui · Docker · DigitalOcean · Vercel · GitHub Actions · Amazon SP-API · Twilio · Shopify · Playwright |

---

### Where I can work

My standard day is 09:00–18:00 IST — an ordinary Indian working day, not a shifted one. Tokyo is only
+3:30 from here, so against a 09:00–18:00 Tokyo office and a 09:00–17:00 European one, that day buys
**5.5h with Japan and 5.5h with Central Europe** (4.5h once CET moves to winter time), 6.5h with
Singapore and 4.5h with the UK. An hour earlier makes Japan 6.5h; an hour later makes Europe 6.5h.

**Japan is where I'm trying to get to** — I'd relocate for the right team, and until then Tokyo
hours cost me nothing from here. Europe and the UK are the live remote track. US roles only work
where the company is genuinely async-first: from India I reach US Eastern for about half an hour a
day and the rest of the US not at all, and I won't pretend otherwise.

**Looking for:** a full-time remote role building or evaluating LLM-backed systems — retrieval,
evals, grounding — or backend work somewhere that cares about data correctness.

📧 [vipinc.sao@gmail.com](mailto:vipinc.sao@gmail.com) — I reply within 24 hours.
