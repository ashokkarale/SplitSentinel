# SplitSentinel

**Catch split purchases before they become purchase orders.**

A purchase split into several requisitions breaks no rule, so approval workflows that check one requisition at a time never catch it. SplitSentinel is a UiPath **Maestro Automate** Flow that checks every purchase requisition (PR) the moment it is created. It asks whether this PR and recent related PRs are really one purchase split to stay under an approval threshold, and if so, it sends the case to the approver of the **combined** amount before any PO is issued.

Deterministic rules score the risk, an AI agent judges whether the PRs are one need, every answer is validated against the data, and a person makes the final call. Nothing is ever auto-approved on failure.

![SplitSentinel architecture](docs/architecture.png)

**Example:** a requester needs three laptops at ₹95,000 each (₹2,85,000). Policy says that amount needs the department head and three quotations. Raised as three separate PRs, each stays under ₹1 lakh and is approved by the line manager. SplitSentinel scores the group, the agent recognises one need, and the case goes to the department head.

## How it works

1. **Start.** Data Fabric's `record-created` event on `PurchaseRequisition` starts the Flow, so the ERP doesn't change. A manual start with `whatIf: true` re-checks a PR without changing anything (used for evaluations).
2. **Context.** Reads the PR, the approval matrix, recent PRs, employees, vendors and blanket POs. Only `Submitted` PRs are checked; a PR that already has a case is skipped.
3. **Rules.** [`rules/score.js`](rules/score.js) groups related PRs from the last 30 days and scores 11 signals (same requester and vendor, amounts just under a limit, a 72-hour burst, similar descriptions, a combined amount that crosses a tier, a habitual near-limit requester…), with deductions for recurring vendors, blanket POs and emergencies.

   | Score | Route |
   |---|---|
   | 0–29 | Released by rules; the agent is not called |
   | 30–59 | Agent; may release only as NOT_SPLIT with a legitimate exception |
   | 60–100 | Agent explains; a human always decides |

4. **Agent.** An inline agent (Claude Sonnet 4.6, temperature 0, procurement policy in the prompt) returns a structured verdict: SPLIT / LIKELY_SPLIT / NOT_SPLIT, related PRs, combined amount, required tier, legitimate exception and reasoning.
5. **Validation.** Unknown PR ids are dropped; amount and tier are recalculated from the data and logged. An invalid answer is retried once with the errors; a second failure goes to a human with the rule evidence only.
6. **Humans** (two coded Action Center apps, React + TypeScript):
   - **SplitSentinelExplain:** with mixed evidence, the requester explains or merges their PRs, and the agent judges once more.
   - **SplitSentinelReview:** the approver of the combined amount's tier sees the related PRs, the signals and the agent's reasoning, and chooses Merge PRs, Keep separate, Reject or Not a split (comment required).
7. **Apply and record.** Every related PR is updated (Released, Consolidated, Rejected or On hold), a `SplitCase` audit record is written with a step-by-step run log, and a Gmail draft explains the outcome to the requester.

## Results

| Check | Result |
|---|---|
| Rule engine unit tests | 15 / 15 |
| Planted scenarios on their expected route (rules) | 9 / 9 |
| End-to-end cloud runs | 10 / 10 |
| Split recall (SPLIT + LIKELY_SPLIT) | 4 / 4 |
| False positives on clean or legitimate PRs | 0 / 5 |
| Agent answers needing correction by validation | 0 / 9 |
| PRs settled without calling the agent | 33% |
| Guardrail evals (agent clears a high-risk case; agent fails twice) | both end with a human |

Details, the tuning round and the live tests: [`docs/evaluation-results.md`](docs/evaluation-results.md).

## What's in the repo

| Path | What it is |
|---|---|
| `SplitSentinel/` | UiPath solution (v1.0.6): the Flow plus two coded Action Apps |
| `SplitSentinel/SplitSentinel/.flow-sdk/SplitSentinel.flow.ts` | **Flow source** (TypeScript builder SDK), compiled to `SplitSentinel.flow` |
| `SplitSentinel/SplitSentinelReview/`, `SplitSentinelExplain/` | Approver and requester Action Apps (`source/`, `action-schema.json`) |
| `rules/` | Rule engine (inlined into the Flow at compile time) and its tests |
| `agent/` | System prompt, output schema, labelled eval set, offline rule eval runner |
| `data/` | Entity schema, deterministic seed generator, seed data, procurement policy |
| `dummy-erp/` | **Open ERP**: a separate Coded Web App that creates PRs by form or CSV upload (not part of the solution) |
| `tools/postcompile.js` | Post-compile fix-ups (see `AGENTS.md` §5) |
| `templates/notifications.md` | Notification text |
| `docs/` | Architecture, Claude Code build log, evaluation results |
| `AGENTS.md` | Technical guide for coding agents working on the repo |

## Setup

Requires a UiPath Automation Cloud tenant with Maestro, Agents, Data Fabric, Action Center and Integration Service, plus Node.js 20+.

1. Install the CLI and Flow SDK, then sign in (interactive):
   ```bash
   npm install -g @uipath/cli @uipath/maestro-builder-sdk
   uip login
   ```
2. Run the tests and regenerate the seed data:
   ```bash
   node --test rules/
   node agent/evals/run-rule-evals.js
   node data/generate-seed.js
   ```
3. Create the six Data Fabric entities from `data/entities.schema.json` (see `data/entities.md`) and import the seed CSVs from `data/seed/`.
4. Build and validate the Flow:
   ```bash
   cd SplitSentinel/SplitSentinel
   uip maestro flow check .flow-sdk/SplitSentinel.flow.ts --source
   uip maestro flow compile .flow-sdk/SplitSentinel.flow.ts -o SplitSentinel.flow
   cd ../.. && node tools/postcompile.js SplitSentinel/SplitSentinel/SplitSentinel.flow
   cd SplitSentinel && uip maestro flow validate SplitSentinel/SplitSentinel.flow
   ```
5. Run one case in the cloud (`whatIf: true` changes nothing):
   ```bash
   uip maestro flow debug SplitSentinel --inputs '{"requisitionId":"PR-2003","whatIf":true}'
   ```
6. Deploy: build both apps (`npm ci && npm run build` in each `source/`), then `uip solution pack` → `publish` → `deploy config get`, link the Data Fabric and Gmail connections to authenticated connections in a **shared** folder with `deploy config link`, and `deploy run`. Full commands in [`AGENTS.md`](AGENTS.md) §5.

Once deployed, creating a PR (for example in Open ERP, see [`dummy-erp/README.md`](dummy-erp/README.md)) starts the Flow within seconds.

## Scenarios in the seed data

| Anchor PR | Scenario | Result |
|---|---|---|
| PR-2081 | Single clean PR | Released by rules, no agent call |
| PR-2003 | 3 × ₹95k laptops, same requester and vendor, 3 days | SPLIT → department head review |
| PR-2013 | Laptops, chargers and docks for one project from 3 vendors | Agent groups them (rules alone score 30) |
| PR-2025 | Monthly stationery, recurring vendor | Released |
| PR-2034 | Call-offs against a valid blanket PO | Released |
| PR-2042 | Two marketing requesters, same vendor, same day | SPLIT → CFO, RFQ required |
| PR-2052 | Same vendor, genuinely separate projects | Agent clears it (SEPARATE_PROJECT) |
| PR-2065 | Requester habitually at 92–99% of the limit | Asked the requester, then approver review |
| PR-2072 | Two emergency repair PRs | Agent clears it (EMERGENCY) |

## Built with Claude Code

The whole project (Flow source, rule engine and tests, both Action Apps, Open ERP, seed data and evaluations) was built with **Claude Code** using the UiPath CLI and skills, with `check → compile → validate` after every edit. Every iteration, including where things went wrong and how they were fixed, is in [`docs/claude-code-log.md`](docs/claude-code-log.md).

## Known limits

- **No SLA timers in the Flow.** Maestro Flow human tasks have no timeout, so escalation is configured in Action Center.
- **Data Fabric reads have no error port.** A failed read stops the run and nothing is released; empty reference data is held as `Unverified`.
- **Notifications are Gmail drafts** (`SaveAsDraft: true`), so nothing is sent without review.
- **Never save the Flow from the Studio Web designer.** It rewrites the compiled `.flow` (app-task routing and agent error handling); edit `SplitSentinel.flow.ts` and recompile instead.
- **Demo-scale reads.** The Flow reads up to 1,000 PRs and filters them in the rule engine; production would filter on the server.
