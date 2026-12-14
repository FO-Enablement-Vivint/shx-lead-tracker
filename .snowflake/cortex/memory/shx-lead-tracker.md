# shx-lead-tracker — project memory

> If it can be derived from a `canonicalDocs` entry or the codebase, it does
> NOT belong here. Memory stores ephemeral state only.

## Session State
- 2026-11-11 (s3, `main`): authz/role/date fixes landed and Admin "Recalculate counts" now runs via the Airtable automation "Refresh Admin Counts" (`wflJUtakpR1SeJVEc`, on, tested at 53,227); gate green, pushed through `2e826e5` (conventions in AGENTS.md).

## Gotchas
- `authz:check` and anything paging NIS Leads is slow (~3 min full script; 5 req/s, AGENTS.md). Run it in the background and poll a file; a foreground run looks hung and gets cancelled.
- `.env` (git-ignored) holds all local secrets and writes to the **live** Airtable base; `preinstall` sources it as shell, so values containing `&` must stay single-quoted.
- `.env` still carries an unused `APP_USER_EMAIL`; `npm run schema:generate` doesn't load `.env` itself, so run `(set -a; . ./.env; set +a; npm run schema:generate)`.
- Vercel env vars for this project are all Sensitive/hidden: `vercel env pull` returns only `VERCEL_OIDC_TOKEN`. Get secrets from the owner, not Vercel. `NPM_AUTH_TOKEN` is shared across Magistrate apps; Magistrate client ID/secret/session key are per-app.
- `AGENTS.md`'s Next.js block is rewritten by `next dev`; project sections live below its END marker only.
- The semantic-registry checker greps the whole repo on word boundaries, so don't add `bannedSynonyms` for "rep" or "user" — existing code names (`getReps`, `RepsContext`) would fail the gate.
- `neverStage` includes `.env.*`, which also matches the tracked, secret-free `.env.example`; stage it deliberately, never by glob.
- Pushing `main` triggers a Vercel deploy of `shx-lead-tracker.vercel.app`. `.snowflake/`, `docs/`, `CONTEXT.md`, `DESIGN.md` and `AGENTS.md` don't affect the build, but keep the build gate green before pushing.
- The Airtable MCP can read and write the live base (Control Panel, automations, runs), which is how automations here get built and verified.

## Next Session
- On the deployed site: click Admin "Recalculate counts" (should show 53,227 within seconds), and re-check an activity date and a lead's Assigned date for the `formatDate` fix.
- Still unverified in a real browser: any save made with a real Pro identity (covered offline by `npm run authz:saves`).
- The browser tool inherits the user's Manager session and can drive View-as (Radix selects open via a dispatched `pointerdown`), but cannot sign in as a Pro, and a reload clears the in-memory proxy.
