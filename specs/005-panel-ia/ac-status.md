# Acceptance criteria status — 005 panel-IA (T-034)

**Feature**: `specs/005-panel-ia` · **Spec**: v1.4.0 · **Recorded**: 2026-09-30 ·
**Gate**: `npm run verify` green — build → lint → typecheck → **1455 tests / 84 files**.

One row per criterion, quoted by number, with the evidence that closes it. *Met*
means an assertion exists in the offline suite; nothing here is claimed from
code inspection alone. Two rows carry a reading note where a later amendment
superseded the literal text — both notes cite the amendment.

| AC | Status | Evidence |
| --- | --- | --- |
| AC-101 | Met | `tests/tabs.test.ts` — six tabs in FR-010 order with Status active; bodies mount on first activation |
| AC-102 | Met | `tests/service-status.test.ts` — running loop ⇒ `paused: false`, future `nextPollAt`, empty `pausedReason` |
| AC-103 | Met | `tests/service-status.test.ts` — stopped loop, no active binding ⇒ `paused: true`, `null`, `no-active-bindings` |
| AC-104 | Met | `tests/service-status.test.ts` — zero/one/five bindings rowed, each with stamp, reason, and pending count |
| AC-105 | Met | `tests/service-status.test.ts` + `tests/status-tab.test.ts` — unreadable binding renders `readable: false`, never omitted |
| AC-106 | Met | `tests/status-tab.test.ts` — agent pin reads *not checkable by the panel* until a dispatch has verified it |
| AC-107 | Met | `tests/status-tab.test.ts` — unmeasured budget reads *not measured yet*, never `0 of 0` |
| AC-108 | Met | `tests/status-tab.test.ts` + `tests/handoff-dom.test.ts` — storage-blocked notice names the handoff consequence; token input stays disabled |
| AC-109 | Met | `tests/status-tab.test.ts` — unsupported surface raises the top-level notice and no tab claims operation |
| AC-110 | Met | `tests/prerequisites.test.ts` — unmet checkable prerequisite raises a notice *and* carries its own remediation line |
| AC-111 | Met | `tests/prerequisites.test.ts` — every prerequisite met and checkable ⇒ no notice |
| AC-112 | Met | `tests/bindings-ui.test.ts` — *not listed?* names the three manual routes and leaves the binding recoverable |
| AC-113 | Met | `tests/dispatches.test.ts` + `tests/dispatches-actions.test.ts` — every state gets a label, a reason, and the state table's affordance |
| AC-114 | Met | `tests/dispatches-actions.test.ts` — `pending` offers no retry and renders *waiting for a panel* |
| AC-115 | Met | `tests/dispatches-actions.test.ts` + `tests/dispatches-paging.test.ts` — `unconfirmed` offers no retry, offers Resolve, and names what to check |
| AC-116 | Met | `tests/dispatches-actions.test.ts` — `blocked:project-missing` retry disabled, project named, no budget spent |
| AC-117 | Met | `tests/dispatches-actions.test.ts` — *Return to waiting* states the attempt reset before it happens |
| AC-118 | Met | `tests/dispatches-actions.test.ts` — a refused retry renders the service's distinct reason and changes no row |
| AC-119 | Met | `tests/dispatches.test.ts` + `tests/agent-verify.test.ts` — mismatch renders a warning naming the observed agent; never blocks |
| AC-120 | Met | `tests/dispatches-paging.test.ts` — row detail lists every reference with kind, origin, link, time, late ones marked |
| AC-121 | Met | `tests/dispatches-paging.test.ts` — 250 dispatches page through with none dropped at a boundary |
| AC-122 | Met | `tests/dispatches-paging.test.ts` — an empty filter match says so and offers *Clear filters* |
| AC-123 | Met | `tests/bindings-prompt.test.ts` (cross-tab authority) + `tests/containment-proof.test.ts` — exactly one element carries the prompt; the row shows presence and length only |
| AC-124 | Met | `tests/bindings-prompt.test.ts` — a credential-shaped prompt is refused with a field-level remediation and the previous one stays in force |
| AC-125 | Met | `tests/bindings-removal.test.ts` — a refused submission leaves every other binding byte-identical |
| AC-126 | Met | `tests/bindings-removal.test.ts` + `tests/render-a11y.test.ts` — the first click arms, names the cascade, and sends nothing |
| AC-127 | Met | `tests/bindings-removal.test.ts` — a removed account's bindings render present, disabled, each stating the reason |
| AC-128 | Met | `tests/accounts-ui.test.ts` + `tests/service-accounts.test.ts` — an upstream login rename updates the login and leaves `displayName` alone |
| AC-129 | Met | `tests/accounts-ui.test.ts` + `tests/containment-proof.test.ts` — no credential member, and a planted token stays out of every rendered string and storage value |
| AC-130 | Met | `tests/accounts-ui.test.ts` + `tests/service-accounts.test.ts` — credential-shaped display name refused by field and remediation; previous value stays |
| AC-131 | Met | `tests/tabs.test.ts` + `tests/panel-state.test.ts` — the runtime opens on Status and the active tab is never persisted |
| AC-132 | Met | `tests/settings-rows.test.ts` + `tests/about-tab.test.ts` — with the service unreachable both tabs keep static content and name what could not be read |
| AC-133 | Met (reading note) | `tests/about-tab.test.ts` — About renders the service's `SERVICE_VERSION`, which equals `package.json`; the *one* version literal in the product is the service's own, and the panel source carries **zero** (FR-074 forbids the panel any literal of its own; the AC's "one" is the product-wide count) |
| AC-134 | Met | `tests/about-tab.test.ts` — unreachable ⇒ exactly `unknown (service unreachable)`, no digit on the version line |
| AC-135 | Met (reading note) | `tests/settings-rows.test.ts` — every field the document carries renders with value, unit, bounds, and **zero input controls**; the row count follows the document (13 today), per 005 v1.3.0 handing the count criterion to 006 AC-101 |
| AC-136 | Met | `tests/lifecycle-proof.test.ts` — one armed loop survives a mid-flight switch; one `host.startSession`, no second claim |
| AC-137 | Met | `tests/lifecycle-proof.test.ts` — after visiting every tab, teardown returns nodes, timers, and registries to their pre-mount values |
| AC-138 | Met | `tests/containment-proof.test.ts` and the whole suite — fake host, loopback service on temp dirs, fixture credentials; no live host, token, or network |
| AC-139 | Met | `tests/bundle.test.ts` + every wave commit of this feature — both bundles rebuilt and committed with their sources, verify green |
| AC-140 | Met | `tests/vocabulary.test.ts` (six tabs + README, mapping exempt) + `tests/docs-sync.test.ts` (both documents, mapping exempt) |
| AC-141 | Met | `tests/handoff-dom.test.ts` + `tests/manifest.test.ts` + `tests/service-verify.test.ts` — empty input ⇒ `expectedLogin: null`, mismatch refused fail-closed, manifest declares no setting |

**Summary**: 41 of 41 met, none deferred. Two rows (AC-133, AC-135) are met
under the reading their own amendments prescribe rather than under the
literal v1.0.0 wording; both notes name the amendment that superseded the
literal text.

## Notes

**The six retained *the run* sentences are correct (005 T-036(c)) — a
pre-PR review must not re-open them.** Two grounds, both normative:

1. **`run` is an L4 domain term.** FR-022 retains `run`, `run key`,
   `run ordinal`, and `attempt` verbatim, and FR-027 keeps the audit entity
   `run` and the fourteen lifecycle row names unchanged. Domain prose that
   says *the run* is the domain vocabulary FR-028's mapping rule protects,
   not a retired L1 noun.
2. **Service copy renders verbatim.** The panel renders the service's
   refusal verdict and its stored reason lines as the service wrote them
   (FR-046: *the panel renders the service's verdict; it does not predict
   it*), so a sentence the service produced may carry the domain word
   whatever the L1 rename did to the tab names.

Nothing about that reading loosens the vocabulary guard:
`tests/vocabulary.test.ts` still scans the six tabs' rendered output and
`README.md` outside the mapping table for the retired nouns — *Runs*,
*Repositories*, noun-shaped *Run*, and article + *run* — and still finds
none; the exemption list is exactly one string, About's short mapping form.

---
Generated-By: opencode (model: mimo-v2.6-flash)


## Amendment note — 2026-10-01 (acceptance evidence consolidated; spec v1.8.0)

The mappings above are the record of *what proved what* when this feature was
accepted. The suite behind them was consolidated on 2026-10-01 by product-owner
order for change efficiency: **1441 tests → 532**, across the same 101 files.

Nothing above stops being true — every criterion still has a proof — but a
criterion may now be discharged by a **representative or table-driven case**
rather than by a dedicated `it()`, and exact-wording pins were dropped where
the wording is not itself a requirement. Where a row cites a per-string
assertion, read it as citing the *behaviour* the string carried.

**Functional requirements, security rules, and AGENTS.md's invariants are
untouched.** The three security-floor proof files (`crash-permutations`,
`dispatch-end-to-end`, `redaction`) were excluded from the consolidation.

---

## Amendment note — 2026-10-03 (spec v1.11.0: the actor allow-list's rendering; **not yet met**)

The table above is the record of what proved what when this feature was
accepted. **v1.11.0 adds five criteria and none of them is implemented yet** —
they are listed here so this file stays the single place a reader checks, each
row pointing at the task that will discharge it rather than at evidence that does
not exist. Nothing above changes: v1.11.0 re-cuts no requirement, renames no
audit row, adds no wire operation, and touches no existing member's shape.

| Criterion | Status | Will be discharged by |
| --- | --- | --- |
| **005 AC-142** *(the field, and its three states)* | **not started** | `C-1` + `C-2` (`tests/bindings-actors.test.ts`): the field's presence and its guidance text; the `[]` refusal rendered with the service's own remediation, nothing else changed, and the submitted value not echoed; no second control and no identity picker. *The `[]` case is discharged against the **service** — see [plan.md §C.5](./plan.md) and the open confirmation in [research.md §Q3](./research.md)* |
| **005 AC-143** *(one rendering; count only)* | **not started** | `C-2` + `C-6`: with twelve permitted logins, the twelve strings appear **exactly once** panel-wide — in the editor field — the row reads *12 users*, and no login appears on Status, on a dispatch row, in Diagnostics, or anywhere else |
| **005 AC-144** *(the absent-policy warning)* | **not started** | `C-2` + `C-4` (`tests/bindings-actors.test.ts`, `tests/status-tab.test.ts`): the worded warning on the unrestricted row naming who can trigger and which field restricts it, not phrased as an error and carrying text not colour alone; Status's *1 of 3 bindings…*; the all-restricted zero case as a positive statement; the unreachable case as *not available* |
| **005 AC-145** *(the actor on the row, and the refused run — re-cut at v1.13.0)* | **re-cut** | `B-5` + `C-5` (`tests/dispatches.test.ts`): each reference names its actor; a **`direct`** reference renders **no basis clause at all**; a legacy **`subject-author`** reference renders a clause saying the attribution was made **under the rule in force when the row was written** and does **not** state that GitHub fails to record who assigned or requested the review — because it does record both, in `assigner` and `review_requester`; the legacy clause is reachable only by a fixture already carrying the basis; a coalesced run's reveal shows each reference's own actor and basis; a `blocked:actor-not-allowed` row names the denied login, carries 003's reason, and offers Retry only once the list includes that login; and a **copy scan** finds the withdrawn claim in no composed user-facing string, proved non-vacuous by the legacy-basis fixture |
| **005 AC-146** *(no implied policy anywhere)* | **not started** | `C-2` + `C-4` + `C-6` (the string scan): *protected*, *restricted*, and *secure* appear only about a binding the service reported `restricted`; a binding with no policy is never described with any of them; the zero case and the unreadable case render as a positive statement and as *not available* |

**Task ids refer to the consolidated list** at
[`002-agent-event-extension/tasks.md` §"Issue #9 block (2026-10-03)"](../002-agent-event-extension/tasks.md).

---

## Amendment note — 2026-10-23 (spec v1.23.0: no-change repaints move nothing; **met**; revised 2026-10-24)

The table above remains the record of what proved what when this feature was accepted. **v1.23.0 adds one criterion; it was implemented 2026-10-23** — listed here so this file stays the single place a reader checks. Nothing above changes: the amendment re-cuts FR-042 in place (position now covers the page viewport and the list's three paint inputs), adds no `FR-` number, and moves no wire, storage, capability, or audit surface. `SC-104`, `SC-108`, and `SC-114(c)` are untouched — **Dispatches still has activation and `Refresh dispatches` only, with no cadence and no timer** (Action C is not taken up).

**Revised 2026-10-24**: a first cut also bounded the dispatch list to keep the Selected block near the row, with a `005 AC-167` clause asserting the cap and the DOM order. The product owner **rejected that mechanism** — a cap does not make the controls' distance a property of the row — so the clause is removed with the mechanism, **FR-044 is unchanged by this amendment**, and the row-anchored design is deferred to **`011`**. This note therefore records AC-167 (1) – (3) only.

| Criterion | Status | Evidence |
| --- | --- | --- |
| **005 AC-167** *(no-change repaints do not touch the list)* | Met | `tests/dispatches-arming.test.ts` — one activation arms the control and renders its confirm copy with the list handle's `update` **uncalled**; a second activation posts **exactly one** request; `update` **is** called for each of the three paint inputs changed on its own (items, selection, empty text). `npm run shot` with the `selected-unconfirmed` scene at 720 px, 560 px, and `--width 320` produced `screenshots/panel-dispatches-selected-unconfirmed.png`, `-narrow.png`, and `screenshots/selected-unconfirmed-320/panel-dispatches-selected-unconfirmed.png`; each shows the armed confirm copy and nothing more — the frames are a visual record, and the criterion is the offline suite |

**Task ids refer to** [`tasks.md` §"Amendment tasks — v1.23.0 repaint guard"](./tasks.md).
