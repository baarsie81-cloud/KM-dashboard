# Moonshot Radar — V24 Standalone Migration / Losweek Plan

## Scope

This document captures the practical migration plan to make **Radar V24** run as a **fully standalone product** next to the existing **V2 / Neon** radar.

It is intentionally a planning document only.

## Hard rules

- V24 must not import or rely on Neon.
- V24 must not require V2 data.
- V24 must be able to run if V2 / Neon is deleted.
- V2 remains untouched during validation.
- Do not remove V2 yet.
- No V2 -> V24 bridge.
- No shared push storage.
- No shared cron logic.

---

## Current state

### V2

Current intended role:

- Existing dashboard / repo / Vercel project
- Existing Neon database
- Existing live benchmark system
- Remains online temporarily for validation and comparison

Current planning assumption:

- V2 contains the existing live ingest / cron / lifecycle flow
- V2 push delivery remains separate during the transition
- V2 should not be changed while V24 is being validated

### V24

Verified in the `radar-turso-database` repository:

- Turso / libSQL schema exists
- Radar 2.4 decision engine exists
- Lifecycle snapshot storage exists
- Decisions storage exists
- Outcome labels exist
- Hono API exists
- Push subscription and push delivery persistence exist in Turso
- V24 does **not** use Neon

What V24 currently is:

- A strong Turso-first core
- A data + decision + read API layer
- A push persistence layer

What V24 currently is **not**:

- Not yet a full live standalone radar
- Not yet an independently running ingest system
- Not yet an independently scheduled lifecycle worker
- Not yet a complete push sending system

### Important current gap

The main missing piece is:

- **V24 has no independent ingest / lifecycle worker that discovers tokens and writes cases, snapshots, and decisions into Turso**

Without that worker, V24 is not yet a self-sufficient live product.

---

## Verified V24 backend state

Repository analyzed:

- `baarsie81-cloud/radar-turso-database`

Implemented there:

- `token_cases`
- `snapshots`
- `decisions`
- `social_calls`
- `push_subscriptions`
- `push_deliveries`

Implemented logic there:

- `evaluateRadar24()` decision engine
- outcome labeling on close
- Hono read API
- authenticated push subscription write endpoints

Missing there:

- token discovery
- live ingest
- scheduled lifecycle advancement
- snapshot scheduler
- decision orchestration worker
- push sender
- deployment structure for a production worker

Important architectural note:

- V24 backend already follows the desired direction because it explicitly avoids Neon.

---

## What currently lives where

## 1. What currently lives in the V2 / Neon dashboard repo

Based on the product context, the V2 dashboard repo currently represents the old live system and is expected to contain:

- the existing dashboard
- the existing Neon-connected runtime
- the existing live ingest / cron / lifecycle flow
- the current benchmark logic used in production
- the old push infrastructure

Operationally, V2 remains:

- the benchmark
- the fallback
- the untouched validation reference

## 2. What currently lives in the V24 / Turso backend repo

Verified in `radar-turso-database`:

- Turso schema
- migrations
- decision engine
- case / snapshot / decision repositories
- outcome labeling
- Hono API
- push subscription storage
- push delivery bookkeeping

This repo currently behaves like:

- the V24 core data layer
- the V24 decision layer
- the V24 read API
- part of the future push infrastructure

## 3. What V24 pieces were temporarily built inside the old dashboard repo

Per the known context, these V24 pieces already exist outside the backend repo and were temporarily built inside the old dashboard setup:

- `/v24` dashboard pages
- replay / detail UI
- independent Web Push infrastructure
- Turso push subscriptions and deliveries

These pieces should be treated as:

- transitional UI and integration work
- useful building blocks
- not the final desired architecture if they remain inside the old V2 app

## 4. What should move into the final V24 standalone project

The final V24 standalone product should contain only V24-owned parts:

- V24 dashboard UI
- V24 API
- V24 Turso database
- V24 ingest / lifecycle worker
- V24 push sending pipeline
- V24 cron / scheduling
- V24 configuration and env vars
- V24 Vercel project(s)

Nothing in the final V24 runtime should require:

- Neon
- V2 data
- V2 cron
- V2 push storage
- V2 dashboard routes

---

## Target architecture

## V2 target role during transition

V2 remains online as:

- benchmark
- comparison system
- rollback reference

But V2 should not be used as:

- dependency for V24
- data source for V24
- push source for V24
- cron source for V24

## V24 target role

V24 should become a fully independent product with:

- its own repo ownership
- its own deployment pipeline
- its own database
- its own dashboard URL
- its own API URL
- its own push subscriptions
- its own push delivery records
- its own cron / ingest / lifecycle worker

---

## Recommended repo / Vercel structure

## Decision: choose option B

Recommended structure:

- **B) separate backend + dashboard repos / projects**

### Why option B is the better fit

Because V24 has two clearly different responsibilities:

1. **Backend / worker responsibility**
   - ingest
   - scheduling
   - lifecycle transitions
   - case creation
   - snapshot writes
   - decisions
   - push sending

2. **Dashboard responsibility**
   - list / detail / replay UI
   - read API usage
   - push opt-in / subscription UX
   - product-facing presentation

Keeping them separate makes it easier to guarantee:

- no Neon leakage
- no V2 coupling
- independent deployment
- independent deletion of V2 later

### Recommended final structure

#### Repo 1: V24 backend

Suggested role:

- Turso schema and migrations
- Hono API
- shared decision / repository layer
- ingest worker
- lifecycle scheduler
- push sender

This can stay in:

- `radar-turso-database`

or evolve into a renamed V24 backend repo later.

#### Repo 2: V24 dashboard

Suggested role:

- standalone V24 dashboard UI
- `/cases`, detail, replay, outcome views
- subscription UI for push
- all V24-only front-end logic

This should be:

- its own repo
- its own Vercel project
- its own URL

#### Vercel projects

Recommended:

- **V24 dashboard project**
- **V24 API / backend project**

Optional:

- a separate worker deployment target if the cron / worker model benefits from it

### Why not option A

A single fullstack repo / project is possible, but it increases the risk of:

- mixing dashboard and worker concerns
- accidental V2 carry-over
- deployment coupling
- harder cleanup later

The current direction of `radar-turso-database` already favors a separated architecture.

---

## Missing pieces before V24 can replace V2

### Critical blockers

1. **Independent token discovery**
   - V24 must find tokens by itself.

2. **Independent ingest**
   - V24 must create token cases in Turso by itself.

3. **Lifecycle scheduler**
   - V24 must advance through:
     - `INITIAL`
     - `PLUS_5`
     - `PLUS_10`
     - `PLUS_15`
     - `PLUS_30`
     - `PLUS_60`
     - `CLOSED`

4. **Snapshot capture worker**
   - V24 must collect and write lifecycle snapshots at the required checkpoints.

5. **Decision orchestration**
   - V24 must run Radar 2.4 evaluations automatically and store decisions.

6. **Independent push sender**
   - V24 already stores subscriptions and deliveries, but still needs its own delivery process.

7. **Standalone dashboard extraction**
   - V24 UI must be able to run outside the old dashboard repo / project.

### Important supporting gaps

8. Production deployment structure for API + worker
9. Cron scheduling and monitoring
10. Operational health checks and logging
11. Complete environment-variable separation from V2
12. Validation checklist for side-by-side comparison

---

## Exact steps to get V24 live independently

## Phase 1 — inventory and freeze

1. Inventory the current V2 dashboard repo.
2. List every V24-related piece currently living inside the old dashboard repo:
   - `/v24` pages
   - replay / detail views
   - API clients
   - push registration code
   - service worker assets
3. Document current V2-only responsibilities that must stay untouched:
   - Neon usage
   - V2 cron
   - V2 push
   - V2 benchmark data
4. Freeze V2 during the migration week except for operational emergencies.

## Phase 2 — define the V24 standalone backend boundary

1. Confirm `radar-turso-database` as the V24 backend base.
2. Keep this backend Neon-free.
3. Treat this backend as owner of:
   - Turso schema
   - lifecycle data
   - decision data
   - push subscription storage
   - push delivery records
4. Add the missing worker responsibilities only inside the V24 backend side, not inside V2.

## Phase 3 — build the missing V24 worker layer

This is the most important missing work.

The V24 backend needs an independent worker that:

1. discovers new candidate tokens
2. creates `token_cases`
3. writes `INITIAL` snapshots
4. schedules due checkpoints
5. writes `PLUS_5`, `PLUS_10`, `PLUS_15`, `PLUS_30`, `PLUS_60` snapshots
6. runs the Radar 2.4 decision engine at the appropriate checkpoints
7. stores decisions in Turso
8. closes cases after the final lifecycle stage
9. assigns outcome labels
10. triggers independent V24 push delivery for relevant results

This worker must:

- read and write only Turso
- use no Neon client
- use no V2 tables
- use no V2 cron
- use no V2 push records

## Phase 4 — split the V24 dashboard out of the old dashboard

1. Create a standalone V24 dashboard project.
2. Move only V24 UI pieces into it:
   - cases list
   - detail / replay pages
   - push subscription UX
   - V24-specific styling and API calls
3. Remove any V2 assumptions from that extracted dashboard.
4. Point it only at the V24 API.
5. Give it its own Vercel project and URL.

## Phase 5 — deploy V24 independently

1. Provision the production Turso database.
2. Configure V24-only environment variables.
3. Deploy the V24 API.
4. Deploy the V24 dashboard.
5. Deploy the V24 worker / cron process.
6. Verify that V24 can ingest and progress lifecycles without V2.

## Phase 6 — side-by-side validation

Run both systems in parallel:

- V2 as benchmark
- V24 as candidate replacement

Validation checks:

- V24 discovers tokens independently
- V24 writes cases independently
- V24 writes snapshots on time
- V24 creates decisions correctly
- V24 closes cases correctly
- V24 labels outcomes correctly
- V24 sends push notifications from its own storage
- V24 dashboard works from its own project and API
- V24 continues working even if V2 is ignored

## Phase 7 — post-validation cleanup

Only after V24 is proven healthy:

1. remove temporary V24 code from the old dashboard repo
2. stop V2-only comparison usage
3. remove V2 push if no longer needed
4. remove V2 cron if no longer needed
5. remove V2 / Neon only after confidence is high

Important:

- **Do not remove V2 before V24 has already proven it can run alone**

---

## What can only be removed after validation

These V2 / Neon parts must remain until V24 is proven healthy:

- V2 Neon database
- V2 Vercel project
- V2 dashboard routes
- V2 ingest / cron worker
- V2 benchmark logic
- V2 push system
- any V2 operational dashboards used for comparison

These can be removed only after all of the following are true:

- V24 runs independently
- V24 ingest is stable
- V24 lifecycle progression is stable
- V24 push is stable
- V24 dashboard is stable
- V24 can survive without any V2 dependency

---

## Risks

### 1. Hidden V2 coupling

Risk:

- some temporary V24 UI or flow may still assume old dashboard paths, env vars, or services

Mitigation:

- inventory every `/v24` file and every env var before extraction

### 2. Worker gap is larger than expected

Risk:

- the missing ingest / lifecycle worker may contain more logic than currently documented

Mitigation:

- treat worker extraction / redesign as the primary migration task

### 3. Push is only partially standalone today

Risk:

- push subscriptions and delivery records exist in Turso, but sending may still depend on old logic or infra

Mitigation:

- verify end-to-end V24 push from subscription to delivery

### 4. Dashboard split misses backend assumptions

Risk:

- temporary `/v24` pages may still rely on old routing, auth, or hosting structure

Mitigation:

- test V24 dashboard in isolation against only the V24 API

### 5. Premature V2 removal

Risk:

- losing the benchmark too early removes the safe comparison path

Mitigation:

- keep V2 online until V24 has already passed live validation

---

## What to do first

The first practical step is:

### 1. Inventory the real V2 Moonshot Radar dashboard repo

Need to identify exactly:

- what V24 pages exist there now
- what V24 push code exists there now
- what worker / ingest logic still only lives in V2
- what can be copied, moved, or rewritten

### 2. Define the standalone V24 worker boundary

Before any cutover, define the worker as the owner of:

- token discovery
- lifecycle timing
- snapshot writes
- decision writes
- case closing
- push sending

### 3. Extract V24 UI into its own project boundary

Do this so V24 can eventually survive complete V2 deletion.

### 4. Keep V2 untouched while validating

V2 remains:

- benchmark
- safety net
- comparison reference

---

## Final recommendation

Use this end state:

- **V2** stays online temporarily as benchmark on **Neon**
- **V24** becomes a fully separate product on **Turso / libSQL**
- **V24 backend** owns API, data, ingest, lifecycle, decisions, and push sending
- **V24 dashboard** lives in its own repo / Vercel project
- **No Neon dependency**
- **No V2 dependency**
- **No shared data bridge**
- **No shared cron**
- **No shared push storage**

The single biggest missing piece before V24 can replace V2 is:

- **the independent V24 ingest / lifecycle worker**

Until that exists and is validated live, V24 is not yet a full standalone radar.
