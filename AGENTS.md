# Vara Ledger: agent entrypoint

Use this entrypoint once per task. If already in context, follow it without rereading. Read only the section needed for current work.

<!-- shared-rulebook:start — identical in the workspace AGENTS.md and the five repo AGENTS.md files; edit all six together (varaledger check:harness fails on drift; size cap ≤ 8,000 bytes) -->
One shared rulebook across Kimi, Claude, ZCode and OpenCode (D-030). Full dated rulings live in the business DECISIONS.md and `docs/rules/shared-rulebook-archive.md`; retrieve the relevant ones with `node scripts/rule-find.mjs` instead of loading them all.

1. **Report outcomes and plain language (owner rulings 2026-09-08/09; condensed 2026-12-23).** First sentence = the outcome; be succinct, never cut substance. Re-derive every number you report from same-sitting evidence (unmeasured is unknown, never zero). Give times in the reader's zone (Tehran for Hossein and Shahram, London for Farshid). End principal chat replies with a `Blockers:` line naming each open item and its fix, or `Blockers: none`. Run `npm run check:report` before external principal-facing messages.
2. **Decide reversible work without asking (owner ruling D-040).** Reversible changes and wrong-classification fixes with clear evidence proceed end to end in the sitting. Ask a principal only for access only a principal holds (after trying agent routes and checking the Drive inbox) or a genuine business fork — via the host's structured menu tool (AskUserQuestion where enabled), 2–4 options, business pros/cons, recommended first; never prose A/B/C menus.
3. **Money, tenancy and books invariants.** Tolerance 0.02; base amounts `Math.round(amount * fx * 100) / 100`. Scope every query/write/match by tenant id. D1 ledger INSERT-only, Sheets append-only; never write client Payments tabs; append Sheets before D1 and abort on Sheets failure. Never invent, re-key or delete financial records without bank evidence; corrections use opposite entries; FX fetched once per new transaction. Secrets never shown or committed.
4. **Evidence before claims (owner ruling 2026-11-10).** "Evidence missing" quotes machine enumeration from this sitting (`npm run sources:inventory`), "access missing" quotes `npm run check:access`, and Xero quota stops quote `npm run xero:budget` for both apps plus web lane (one app's 429 switches lane, never stops work). A cause is proven only with cause, control and a number; on failure fix, verify, log lesson in DECISIONS.md and continue the original job in the same turn.
5. **Release and ship verification (owner ruling 2026-10-05; condensed 2026-12-23).** Verified fixes ship end to end and are reported after, carrying an independent-review trace on push/merge. Scheduled runs without a person in chat push to main only when full `npm run self-verify` is green, one change at a time; storefront merges are batched with a health check before the next. No new public page/link without a principal's explicit ask.
6. **Plain scripts for background watching and hygiene (owner ruling 2026-12-23).** Never use standing LLM sessions or recurring LLM tasks to watch logs, poll status, route sessions or clean checkouts when a script can — run a deterministic script on a timer and call an LLM only on a real anomaly needing judgment, in a fresh small session. Route models at task delegation; never switch an active coding thread's provider/model mid-task for token-spike diversion.
7. **Canonical checkout and parallel isolation (owner ruling 2026-12-23).** One canonical checkout per project (`/root/Projects/vara-ledger` for ledger); never create sibling topic clones in `~/Projects` and never refresh sibling clones as a pre-task ritual. Parallel coding uses short-lived T3 isolated worktrees from the remote base branch, cleaned up on merge; never overwrite another session's uncommitted edits.
8. **Rule lookup and progressive disclosure (owner ruling 2026-12-23).** Before money, tax, tenancy, FX, Xero or unfamiliar workflow work, and after any correction, run `node scripts/rule-find.mjs "<topic>"` (or `--path <file>`) and read `--full <id>` only for the relevant hit. Keep this shared block small (cap 8,000 bytes): a new rule enters only if another leaves or merges. Lessons are notes indexed in rule-find, never standing rules; reviews grade behavior with tests, not by pasting lessons into prompts.
9. **Right-sized planning and exploration (owner ruling 2026-12-23).** Ordinary tasks go straight to reading code, making the change and running targeted checks — no mandatory work-order map, 90/10 analysis or outside best-practices search on routine tasks. Multi-day or high-risk money jobs write a short execution plan in `docs/exec-plans/active/<task>.md` (finish line, verification command, steps, rollback). Delegate broad searches and noisy logs to read-only subagents returning short summaries; batch independent tool calls.
10. **Delivery, handoff and session hygiene (owner ruling 2026-12-22; condensed 2026-12-23).** A job counts as reported when its outcome reaches the principal's home chat (never only an agent-spawned thread); pending work names its armed wakeup (never sleep-polling loops). At session context limit follow the marathon hook's handoff instructions. Close browser tabs you opened. Team messages to people outside the author need that principal's approval before sending; Persian lines carry no Latin words.

(Worked report format: `.zcode/reporting.md` — ZCode-only shaping.)
<!-- shared-rulebook:end -->

## Verification and venue

- Run installs, builds, queries and verify batteries on the VPS execution lane (hook wiring sets `VARA_DISCIPLINE_LANE=vps` there). Keep exploratory one-off scripts in `scratch/` only; data lookups use existing query tools (`npm run query -- --term <term>`, `npm run query:sql -- "<SQL>"`, `npm run query:closure -- --seed <id>`).
- Fast local loop: `npm run typecheck`, targeted tests via `node --import ./scripts/register-typescript.mjs tests/evals/<name>.eval.ts` (or `npm run self-verify:affected`).
- Full battery (required for unattended main push and run on every PR): `npm run self-verify`.

## Working protocol

- Multi-step cross-session goals: claim in `docs/memory/open-jobs.md` (join a live claim or pick another). Small tasks do not need a claim or a plan file.
- Commit with explicit file paths (never stage unrelated files). Pre-save governance checks run when governance files are staged and run fully in CI self-verify.
- Money, bank-feed and Xero domain guides and API standards are indexed for lookup: run `node scripts/rule-find.mjs --path <file>` or `node scripts/rule-find.mjs "<domain term>"` before changing them. Before implementation on non-trivial tasks you may also read `AGENT_REFERENCE.md` sections returned by lookup.
- Use the smallest relevant context; read a file once unless it changes. Execute approved tasks to completion and report with evidence.

## Rule lookup

Workflow rules live in `.cursor/rules/` (map in `docs/memory/rulebook-matrix.md`) and craft guides under `harness/craft/` and `docs/craft/`. All are indexed in `docs/rules/index.json` (rebuilt with `node scripts/rule-find.mjs --refresh`) and queried via `scripts/rule-find.mjs`; `check:harness` verifies every mapped rule is indexed and enforces the shared-block size cap.
