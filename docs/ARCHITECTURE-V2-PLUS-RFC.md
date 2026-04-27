# RFC: Architecture v2+ — Collapsing dashboards into program management

**Status**: Draft
**Date**: 2026-04-27
**Author**: leadership team
**Supersedes**: portions of `ARCHITECTURE-V2-RFC.md` — specifically the `/dashboard:` category and its design questions. All other v2 decisions remain in effect.

---

## TL;DR

The v2 RFC proposed `/dashboard:` as a separate category for live state views. On reflection, dashboards are not a distinct concern — they are the rendering face of `/program:` data. This RFC scraps the `/dashboard:` category and expands `/program:metrics` to own metric definitions, computation, history, and all live views derived from program state. Operational briefings (`standup`, `weekly-security`, etc.) become first-class `/program:` commands rather than a thin `/dashboard:` or `/meeting:` wrapper.

**Net change to taxonomy**: nine categories → eight. `/dashboard:` is removed. `/program:` grows.

---

## Why dashboards don't deserve their own category

The v2 RFC defined `/dashboard:` as:

> render state, *not* deliverables. Dashboards answer "what is the current posture?" and "what changed recently?"

That's a rendering concern, not a data ownership concern. Every piece of data a dashboard would render is already owned by another `/program:` subcommand:

| Dashboard view | Data owner |
|---|---|
| Compliance % over time | `/program:metrics` |
| Open critical findings | `/program:risk-register` (via finding linkage) |
| Exceptions expiring soon | `/program:exception-tracker` |
| Vendor questionnaire status | `/program:vendor-management` |
| What changed in the last 24h | `/program:metrics` (delta query) |

A separate `/dashboard:` namespace would be a thin rendering layer over `/program:` data with no state of its own. That's not a category — that's a command pattern within a category.

The analogy: `git log`, `git status`, and `git diff` are not a separate tool called `git-dashboard`. They are views built into the tool that owns the state.

---

## Revised `/program:` category

### Intent

`/program:` owns **all stateful GRC program data** — its definition, computation, persistence, and live views. It is the only category that writes to `grc-data/` and reads back from it for operational purposes.

The category splits into two logical layers that share a namespace:

1. **State commands** — manage the underlying data (CRUD on risks, metrics, vendors, policies, exceptions, audit calendar).
2. **View commands** — render current state for an operational audience (live posture, daily brief, weekly pack). These are not reports (no archival artifact) and not meetings (no narrative wrapper) — they are live operational views.

### Complete command set

#### State commands (carried over from v2, unchanged)

| Command | Manages |
|---|---|
| `/program:risk-register` | Risks — likelihood × impact, owner, treatment, residual, linked findings |
| `/program:vendor-management` | Vendor lifecycle: onboard → assess → monitor → offboard |
| `/program:policy-lifecycle` | Policy catalog: version, owner, review cadence, approval status |
| `/program:exception-tracker` | Exceptions: rationale, owner, expiration, compensating controls |
| `/program:audit-calendar` | Upcoming audits, prep ownership, evidence readiness |

#### Metrics commands (expanded from v2)

`/program:metrics` is promoted from a single command to a sub-namespace of commands. All metric concerns live here.

| Command | Does |
|---|---|
| `/program:metrics:define` | Author a KPI or KRI — id, formula, data source, owner, thresholds (green/yellow/red) |
| `/program:metrics:compute` | Run the formula against current findings and program state; write a time-series row to `grc-data/metrics/` |
| `/program:metrics:history` | Query the time-series store — raw values, trends, percentile bands |
| `/program:metrics:alert` | Evaluate thresholds against latest values; emit alerts (stdout, Slack webhook, email) |

Data shape (unchanged from v2 Design Question 2):

```json
{
  "metric_id": "string",
  "timestamp": "ISO-8601",
  "value": "number",
  "dimensions": {}
}
```

#### View commands (new — replaces `/dashboard:`)

These commands render current program state for operational consumption. They are **read-only** — they write no artifacts, produce no archival output.

| Command | Renders | Primary audience |
|---|---|---|
| `/program:posture` | Framework-by-framework % green/yellow/red; top open findings; metric deltas | CISO, security lead |
| `/program:standup` | 5-line brief: what changed in the last 24h across findings, exceptions, metrics | Daily ops meeting |
| `/program:weekly-security` | Operational pack: control health, open exceptions, vendor queue, POA&M items, metric week-over-week | Weekly security review |
| `/program:vendor-posture` | Top-N risky vendors, questionnaire status, upcoming reviews | TPRM lead |
| `/program:exception-heat` | Exceptions by age, owner, and control domain — overdue highlighted | Risk/compliance team |

**Rendering modes** (all view commands support):

- `--terminal` (default) — colour-coded terminal output, no deps
- `--html` — single-file HTML with embedded CSS, opens in browser
- `--md` — plain Markdown, pipeable to `/report:` or `/meeting:` for archival

The `--md` flag is the integration seam: a meeting prep workflow runs `/program:weekly-security --md | /meeting:weekly-security` to wrap live state in narrative context. The view command provides data; the meeting command provides framing.

---

## What happens to `/meeting:` commands that wrapped `/dashboard:`

The v2 RFC proposed `/meeting:daily-standup` as "a one-screen brief from `/dashboard:standup` with talking points." With `/dashboard:` gone, the source shifts to `/program:standup --md`. The meeting command pattern stays intact — it just pulls from `/program:` instead.

Updated `/meeting:` integration table:

| Meeting command | Now pulls from |
|---|---|
| `/meeting:daily-standup` | `/program:standup --md` |
| `/meeting:weekly-security` | `/program:weekly-security --md` |
| `/meeting:quarterly-grc` | `/program:posture --md` + `/report:risk-summary` |
| `/meeting:board-quarterly` | `/report:board-deck` (unchanged — this was always a report, not a live view) |
| `/meeting:audit-kickoff` | `/program:audit-calendar` + framework scoping |

---

## Updated plugin taxonomy

Nine categories → eight. Row for `/dashboard:` is removed. `/program:` description updated.

| Category | Location | Data shape | Status |
|---|---|---|---|
| Persona | top-level (per A1.4) | commands / skills | existing |
| Framework | `plugins/frameworks/` | reference + workflow | existing, 21 plugins |
| Connector | `plugins/connectors/` | Findings | existing, 4 plugins |
| Reporting | `plugins/reporting/` | deliverables (PDF/DOCX/slides) | new, not yet built |
| ~~Dashboards~~ | ~~`plugins/dashboards/`~~ | ~~live state views~~ | **removed by this RFC** |
| Document transformation | `plugins/transforms/` | doc format conversion | new, not yet built |
| Program management | `plugins/programs/` | persistent GitOps state + live views | new, expanded by this RFC |
| Meetings | `plugins/meetings/` | narrative wrappers | new, not yet built |
| Bridges | `plugins/bridges/` | Findings (normalized from vendor MCPs) | new from A1.1 |
| Knowledge sources | `plugins/knowledge-sources/` | citations | new from A1.1 |
| OSCAL / FedRAMP showcase | top-level | OSCAL documents | existing |

---

## Revised design questions

### Design Question 1 (revised) — Historical state for metrics and views

The v2 RFC framed this as a dashboards problem. It is now a `/program:metrics` problem.

`/program:metrics:history` and all view commands need time-series data. Options are unchanged; recommendation is sharpened:

1. **Filesystem + glob** — scan `grc-data/metrics/*.json`. Free, zero deps, slow above a few hundred rows.
2. **SQLite index** (recommended) — background indexer maintains a local SQLite DB at `grc-data/.index.db`. View commands and `metrics:history` query the DB; fall back to glob if DB is absent. Matches the "thin connectors, no forced infra" principle.
3. **External store** — out of scope for v2+.

**Recommendation unchanged: (2) opt-in SQLite index with graceful degradation.** The index is an implementation detail of `/program:` — no other category depends on it.

### Design Question 3 (revised) — Where stateful data lives

GitOps-first recommendation from v2 is unchanged. `/program:` view commands read from the same `grc-data/` directory as state commands:

```
grc-data/
├── risks/
├── vendors/
├── policies/
├── exceptions/
├── audit-calendar/
├── metrics/              # time-series rows, one file per compute run
└── .index.db             # SQLite index (opt-in, gitignored)
```

All `grc-data/` content except `.index.db` is human-readable YAML/JSON and checked into version control. The `.index.db` is a derived artifact rebuilt on demand.

### Design Question 5 (revised) — Output formats

View commands add a rendering concern that the v2 RFC didn't fully address (it assumed a separate dashboards plugin would sort this out).

**Recommendation for view commands**:

- Terminal: use [`chalk`](https://github.com/chalk/chalk) (already a de-facto standard in the Node ecosystem; aligns with existing script language).
- HTML: single-file template with inline CSS — no build toolchain, opens anywhere.
- Markdown: raw Markdown with GitHub-flavoured tables — piped to `/report:` or `/meeting:` as needed.

No additional dependencies beyond what the existing Node scripts already pull in. `pandoc` and `python-pptx` remain for `/report:` only.

---

## What this RFC does not change

- The five other v2 categories: reporting, transforms, programs (state side), meetings, bridges, knowledge sources — unchanged.
- A1.1 through A1.6 from the original amendment — all still in effect.
- `grc-ciso` persona proposal — still open.
- Sibling schemas (`metric`, `risk`, `exception`, `vendor`, `policy`) — still proposed, unchanged.
- Directory layout — `plugins/programs/` still the home for the program management plugin. No new top-level dir needed since `/dashboard:` never shipped.

---

## Migration impact

`/dashboard:` was proposed but never built — there is nothing to migrate. The only change is:

1. Remove `plugins/dashboards/` from the target directory layout (it was never created).
2. Reference implementations for v0.2 (per the v2 migration plan step 5) change from `/dashboard:standup` to `/program:standup`.
3. Updated taxonomy table propagates to `ARCHITECTURE.md` when this RFC is accepted.

---

## Comment window

This RFC is an amendment to `ARCHITECTURE-V2-RFC.md`. It does **not** reopen the original comment window (closes 2026-05-02). Discussion on this specific change should go to the same tracking issue ([#38](https://github.com/GRCEngClub/claude-grc-engineering/issues/38)) under a dedicated thread.

If no blocking objections are raised before the original window closes, this RFC is considered accepted alongside the v2 base.
