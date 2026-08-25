# Event Sync Service

Reconciles meeting records from a CRM export and a calendar export into a single
provenance-preserving meeting list, served over a REST API and a small React
front end.

The interesting part of this assignment is not the plumbing. Both files describe
overlapping sets of the same real-world meetings, share no common identifier,
and disagree in ways that are individually small and collectively decisive. Most
of this README is about how those disagreements are handled and why.

---

## 1. Running it

**Setup** (once):

```bash
npm install
```

**Start** — this is the single command; it launches the API and the web client
together:

```bash
npm run dev
```

- Web client: <http://localhost:5173>
- API: <http://localhost:3000>

Other commands:

```bash
npm test                    # 36 tests, one per planted ambiguity
TZ=Asia/Kolkata npm test    # same results; proves timezone handling is declared, not inherited
npm run reconcile           # run the pipeline once and print a summary
npm run reconcile -- --json # ...and dump the full reconciled output
npm run typecheck
```

Requires Node 20+. No database, no external services, no environment variables.

---

## 2. The organising principle

One rule sits behind every decision in this codebase:

> **Never let normalization increase epistemic certainty.**
>
> Normalization makes values comparable. Repair makes malformed data usable.
> Scoring quantifies available evidence. None of them may silently turn weak
> evidence into strong evidence, or ambiguous source records into one "true"
> record.

With a corollary that turned out to matter more than expected:

> **Derived evidence may support comparison, but must never be represented as
> source-observed data.**

The practical consequence is that success is *not* "merged the most records". It
is "every merge and every non-merge is explainable". A reviewer should be able to
pick any meeting in the UI and answer: why were these two records matched, why
was this field chosen, what did the other source say, what was repaired, what was
deduplicated, and what did the engine refuse to decide.

Everything below is downstream of that rule.

---

## 3. Architecture

```
data/crm_events.json          data/calendar_events.json
        │                              │
        ▼                              ▼
┌─────────────────────────────────────────────┐
│ Source adapters (ingestion/)                │
│   lenient parse → repair → normalize        │
└──────────────────────┬──────────────────────┘
                       ▼
┌─────────────────────────────────────────────┐
│ Reconciliation engine (reconciliation/)     │
│   1. within-source dedupe (non-destructive) │
│   2. candidate blocking                     │
│   3. weighted scoring → confidence+coverage │
│   4. greedy 1:1 assignment                  │
│   5. match classification                   │
│   6. field resolution                       │
│   7. difference classification              │
│   8. conflict derivation                    │
└──────────────────────┬──────────────────────┘
                       ▼
          UnifiedMeeting[] + full decision trace
                       │
              ┌────────┴────────┐
              ▼                 ▼
         Fastify API      React client
```

The engine is a pure function:

```ts
reconcile(crmEvents, calendarEvents) → { meetings, summary }
```

No HTTP, no React, no filesystem. That boundary is why the test suite can assert
against every planted edge case directly, and why determinism is provable.

**Why no database.** The inputs are two static files. Reconciling at startup into
memory is sufficient, and adding Postgres, a queue and a worker would be
architecture for its own sake. §12 covers what changes when the inputs stop being
static.

**Why TypeScript on both sides.** The deliverable here *is* a data model. The
client imports `UnifiedMeeting` from `src/server/model/types.ts` directly, so the
API contract is compiler-enforced rather than described in prose, and the most
important artefact in the repo cannot drift between two copies of itself.

---

## 4. The data model

Records never collapse into flat objects. Every scalar field carries its own
resolution:

```ts
type FieldResolution<T> = {
  value: T                        // what the service decided
  resolution: Source | 'derived'  // who won, and why they were preferred
  observations: {                 // what EACH source actually said
    source: Source
    recordId: string              // which record -- provenance survives dedupe
    value: T | null
  }[]
  relationship: DifferenceKind    // equal | formatting | refinement | enrichment | contradiction
  conflict?: { severity: 'material' | 'critical' }
  detail: string                  // human-readable reasoning
}
```

Three deliberate decisions here are worth calling out, because each one is a
place where the obvious design is wrong.

**Not every field uses the same abstraction.** Scalars fit `FieldResolution`.
Attendees do not: a set-valued field has different reconciliation semantics,
because neither source is complete and "which source won" is simply the wrong
question. They get `UnifiedAttendee[]`, where each person carries per-source
lineage — the CRM knows a name and a firm, the calendar knows an address, and
both facts stay attached to the same person rather than one overwriting the
other. Source records belong in `lineage`, not in field provenance.

**Modality is reconciled, not merely derived.** Each source derives its own
modality — the CRM from `meeting_type`, the calendar from its location string —
and those two derivations can contradict each other. That contradiction is the
dataset's marquee conflict, so modality uses `DerivedFieldResolution<T>` with a
per-source `DerivedObservation<T>[]`. Collapsing it into a single global derived
value would have preserved the raw location disagreement while destroying the
semantic one.

**`crmNotes` and `calendarDescription` are never reconciled.** They look like the
same field and are not. A calendar description is what attendees see; CRM notes
are sales-private — *"Alan indicated potential $50M commitment"*, *"Budget
approved by finance"*. Running them through field resolution would produce a
contradiction on every matched pair and, worse, imply the two are
interchangeable. They live side by side under `sourceSpecific`, clearly labelled
by origin. Similar shape does not imply equivalent semantics.

`conflicts[]` is **derived** from the resolved fields, never hand-maintained, so
there is exactly one source of truth for what counts as a conflict.

---

## 5. Matching

No shared identifier, so identity has to be inferred. Five weighted signals:

| Signal | Weight | What it asks |
|---|---|---|
| `client` | 0.35 | Does the CRM's named counterparty appear among the calendar's attendees? |
| `time` | 0.30 | How far apart are the start times, after timezone normalization? |
| `participants` | 0.15 | Do the two rooms broadly agree? |
| `owner` | 0.10 | Is the relationship owner on this calendar entry, and how? |
| `title` | 0.10 | Do the subject lines describe the same thing? |

Every constant lives in [`src/server/reconciliation/config.ts`](src/server/reconciliation/config.ts).
What follows defends the reasoning, not the exact numbers.

### 5.1 Absent evidence is not contradicting evidence

```
confidence = Σ(weight × similarity) / Σ(weight)   over APPLICABLE signals only
coverage   = Σ(applicable weight) / Σ(total weight)
```

A signal whose similarity is `null` drops out of **both** the numerator and the
denominator. CRM-1007 has no `meeting_time` at all. Nothing disagrees — the data
simply is not there — but a flat sum would charge it 0.30 anyway and the pair
would fall below threshold. With a null-aware denominator it matches CAL-A8 at
0.89 confidence and **0.70 coverage**, which is the honest description: what is
known agrees well, and one signal in five never applied.

This is also why the four internal meetings (CRM-1006/1009/1013/1019) reconcile
at all. Their `client_name` is null on both sides, so the heaviest signal is
permanently unavailable and a flat-sum ceiling of 0.65 would sit below any
sensible threshold.

### 5.2 Coverage is the price of a null-aware denominator

Dividing by only the applicable weight has a failure mode, and the dataset
contains it. CAL-A11 has empty attendees, a null location, a null description and
a generic title. Its denominator collapses to about 0.40, so **any single
coincidental agreement scores near 1.00**. A weighted average over one surviving
signal is not a weighted average; it is that signal wearing a costume.

So confidence never travels alone:

- **confidence** — how well the available evidence agrees
- **coverage** — how much evidence existed at all

Both are published on the API. Reporting `confidence: 1.00` while suppressing
`coverage: 0.30` would overstate what the engine knows: *"all five signals agreed
perfectly"* and *"the only signal I had happened to agree"* are different claims,
and a reader cannot distinguish them from confidence alone.

### 5.3 Graded time decay, not a binary window

| Difference | Similarity |
|---|---|
| exact | 1.00 |
| ≤ 15 min | 0.90 |
| ≤ 2 h, same day | 0.40 |
| same day | 0.20 |
| otherwise | 0.00 |

A binary "within 15 minutes" gate scores a two-hour drift and a two-day drift
identically, discarding the most useful thing the timestamps have to say.

### 5.4 Two smaller signals that needed real work

**Title similarity expands initialisms.** Without it, `QBR` / `Quarterly Business
Review` and `LPAC Prep` / `LP Advisory Committee Prep` both score zero — on
exactly the internal meetings that have no client signal to fall back on.

**The owner signal is three-way, not a string comparison.** `relationship_owner`
and `organizer` describe different things: who owns the client relationship
versus who sent the invite. CAL-A14 is organized by Priya Sharma — its own
description says *"Priya coordinating logistics"* — while Sarah Chen, the
relationship owner, attends. Scoring that zero treats "someone else sent the
invite" as evidence *against* identity, which is weak reasoning dressed up as
strong. Organized-by-owner scores 1.0, attended-by-owner scores 0.7, and absent
entirely scores 0.

### 5.5 Participant identity is compared, never synthesized

This is where the corollary in §2 earns its place, and it is the single decision
in this codebase I would most want a reviewer to check.

The CRM has no attendee field. It observes `client_name`, `client_company` and
`relationship_owner`. The calendar observes email addresses. The tempting move is
to synthesize CRM emails — `Kevin O'Brien` at `Pinnacle Group` becomes
`kevin.obrien@pinnaclegp.com` — and then compare two clean sets of addresses.

That would be inference presented as observation, and it would break the
governing principle in the most direct possible way. It is also, on this data,
mechanically impossible: the domain abbreviations are arbitrary.

```
Pinnacle Group        → pinnaclegp.com          Atlas Ventures     → atlasvc.com
Crestview Holdings    → crestviewhold.com       Summit Advisors    → summitadv.com
Horizon Wealth Ptnrs  → horizonwp.com           Redwood Instl.     → redwoodinst.com
Granite Point Capital → granitepointcap.com     Evergreen Capital  → evergreencap.com
```

There is no rule that recovers `gp`, `vc`, `hold`, `wp` or `inst` from a company
name. Synthesis would have invented addresses *and* got them wrong.

So `ParticipantIdentity` is heterogeneous by design — each source contributes
only what it actually holds — and comparison runs in the safe direction only:

```
CRM-1015     { name: "Lisa Tran", organization: "Atlas Ventures" }
CAL-A16      { email: "lisa.tran@atlasvc.com" }
             → name tokens vs email local-part tokens      = 1.0
             → organization "Atlas Ventures" vs "atlasvc"  = 0.8
             → participant similarity                      ≈ 0.9
```

An email reduces to name tokens; a name never expands to an email. There is a
test — `never puts an email on a CRM participant` — that fails if anyone
reintroduces synthesis later.

`organizationSimilarity` is honestly a **dataset-scoped heuristic, not general
organization entity resolution**. It strips corporate suffixes and asks whether a
leading distinctive token prefixes the domain label. That covers all nine
company/domain pairs here; legal suffixes, abbreviations and multi-word names
break prefix matching in general. It returns its own reasoning
(`normalized organization token "atlas" matched domain token "atlas"`) so the
trace shows exactly what was compared rather than implying a solved problem.

### 5.6 Overlap coefficient, and why 1.00 is a weaker claim than it looks

Participant sets are compared with the overlap coefficient, `|A ∩ B| / min(|A|,|B|)`,
not Jaccard. On an internal meeting the CRM knows one person while the calendar
lists four; Jaccard scores that 0.25 and would slide every internal meeting into
review. Since the CRM has no attendee field, a person's absence from that side is
**not evidence of absence** — the same argument as the null-aware denominator,
applied to sets.

But `1/1 = 1.00` means *"everything the sparse source knew was consistent"*, not
*"the participant sets match"*. So the primitive returns asymmetric detail:

```
1 of 1 CRM-known participants appears among 4 calendar participants
```

No cap is applied to sparse evidence. The weight is only 0.15 and the asymmetry
is explicit in the trace, so capping would add a magic number without adding
information.

---

## 6. Deciding what to do with the evidence

**Confidence answers "how much evidence suggests these records correspond".
Status answers "what should the system do with that evidence".** They are not the
same question, and conflating them is how a sync service ends up silently merging
two meetings that are two hours apart.

`needs_review` is therefore a real engine state, not a UI threshold. If the
engine can distinguish "high-confidence same meeting" from "plausibly the same
meeting but materially ambiguous", that distinction belongs in the canonical
output — otherwise every client has to reinvent the threshold semantics.

```ts
const EVIDENCE_REQUIREMENTS = { minCoverage: 0.5 }              // do I know enough?
const HARD_AMBIGUITY_RULES  = { reviewAtOrAboveTimeDifferenceMinutes: 60 }
                                                                 // does something disagree?
const AUTO_MATCH_THRESHOLD  = 0.85
const REVIEW_THRESHOLD      = 0.65

function classifyMatch(evidence, deltaMinutes) {
  if (evidence.confidence < REVIEW_THRESHOLD)                  return 'unmatched'
  if (evidence.coverage < EVIDENCE_REQUIREMENTS.minCoverage)   return 'needs_review'
  if (hasHardAmbiguity(evidence, deltaMinutes))                return 'needs_review'
  if (evidence.confidence >= AUTO_MATCH_THRESHOLD)             return 'matched'
  return 'needs_review'
}
```

The two gate families are deliberately kept apart even though they can produce
the same outcome, because they describe different failure modes:

```
CAL-A11 pairing       confidence 1.00, coverage 0.30
                      → insufficient evidence → needs_review

CRM-1016 / CAL-A17    confidence 0.76, coverage 1.00
                      → ample evidence, material ambiguity → needs_review
```

A score alone is not sufficient. Some signals must be able to force review even
when the aggregate looks healthy — otherwise a weighted average can hide a
dangerous dimension.

The threshold constant is named `reviewAtOrAboveTimeDifferenceMinutes` rather
than `maxTimeDifferenceMinutes`, because the comparison is inclusive and the
latter reads as "60 is allowed, 61 is not" — precisely backwards, and one pair in
this dataset sits exactly on the boundary.

### The ESG pair, CRM-1016 / CAL-A17

Same topic, same date, same two participants; start times two hours apart. The
engine says:

> CRM-1016 and CAL-A17 share the same topic, date, and participants, producing a
> relatively strong similarity score. However, their start times differ by two
> hours. Rather than allowing strong identity signals to outweigh a materially
> different meeting time, the engine classifies the pair as `needs_review`. This
> preserves the probable relationship without silently asserting that the records
> represent the same canonical meeting.

Calling 0.76 a match would make the semantics strange: a reader seeing "76%
confident" would reasonably ask why the system merged two meetings two hours
apart anyway. A two-hour discrepancy is exactly the anomaly a sync service should
refuse to paper over.

---

## 7. Timezones — where the tempting implementation is the wrong one

Every naive timestamp is parsed explicitly:

```ts
parseNaiveTimestamp(raw, 'America/New_York')   // Luxon, never `new Date(string)`
```

Bare `new Date(string)` on a naive string is host-dependent, which would make the
timezone assumption an accident of the machine rather than a declared property of
the engine. `TZ=Asia/Kolkata npm test` exists to keep that honest, and it passes.

**CAL-A4 is the only `Z`-suffixed timestamp in either file.** US daylight saving
time began 2025-03-09, so 2025-03-13 is EDT (UTC−4) and `19:00Z` resolves to
**15:00 local**. CRM-1004 states `14:00`. They are **60 minutes apart**.

Assuming a fixed −05:00 offset would have made those records agree exactly. That
is why this implementation does not do it:

> The tempting implementation — naive timestamp → fixed UTC−5 — makes the records
> agree. The declared semantic assumption — naive timestamp → America/New_York —
> observes daylight saving time correctly and exposes an hour of disagreement.
> Normalization should expose what the data says, not normalize toward the answer
> you hoped to get.

So CRM-1004/CAL-A4 lands in `needs_review` with an explicit 60-minute
`large_time_discrepancy`. An earlier draft of this design predicted an exact
match here, having quietly assumed EST. Correct DST handling invalidated that
prediction, and the expected output was changed rather than the timezone logic.

The rule usefully doubles as a timezone-bug detector: un-normalized, CAL-A4 sits
300 minutes from CRM-1004 and trips the same rule far harder.

---

## 8. Conflicts — the two that matter, and the eleven that do not

The requirement is that a user can see where the sources disagree. Naive string
equality technically satisfies it while completely defeating it. On this dataset
it produces about thirteen conflicts, of which eleven look like this:

```
CRM "HQ - Conference Room B"  ↔  CAL "Conference Room B"
CRM "NYC Office"              ↔  CAL "NYC Office - 12th Floor"
CRM "Boston Office"           ↔  CAL "Boston Office - Room 301"
CRM "Zoom"                    ↔  CAL "Zoom - https://zoom.us/j/11223344"
CRM "The Palm - DC"           ↔  CAL "The Palm Restaurant"
```

None of those is a disagreement. Ship all thirteen and the UI throws thirteen
badges, eleven of them noise, and the reader's eye slides straight past the one
that says a meeting was cancelled.

So differences are classified before they are escalated:

| Kind | Meaning | Raises a conflict? |
|---|---|---|
| `equal` | identical values | no |
| `formatting` | same thing, worded differently | no |
| `refinement` | one source is more specific | no |
| `enrichment` | one source filled a gap in the other | **no — this is a win** |
| `contradiction` | genuinely incompatible | yes |

Three refinements make this work on the real data.

**Modality is classified before strings.** Asking location-string similarity to
solve a semantic classification problem fails in both directions:

```
CRM-1002  meeting_type "In-Person", location "NYC Office - 30th Floor"  → physical
CAL-A2    location "Zoom - https://zoom.us/j/98765432100"               → virtual
          → contradiction → CRITICAL

CRM-1017  "The Palm - DC"        → physical
CAL-A20   "The Palm Restaurant"  → physical
          → same modality → falls through to string comparison → formatting
```

A strict containment test would have called the second pair a contradiction —
neither string contains the other, and the tokens diverge at `dc` versus
`restaurant` — badging the Fund VII closing dinner as critical.

**`null` is enrichment, not conflict.** CRM-1003/1007/1014/1018 all have a null
location while the calendar has a value. That is precisely what a sync service is
*for*; it should read as a win, not a warning.

**The two sources speak different status vocabularies.** The CRM tracks lifecycle
(`Scheduled → Confirmed → Completed`); the calendar tracks invitation state
(`confirmed`/`tentative`). Flattening both into one enum and comparing them as a
single scale manufactures conflicts: CRM-1001 `completed` against CAL-A1
`confirmed` is not a disagreement, since a meeting that happened was obviously
confirmed. Only genuinely incompatible states contradict.

**Titles never raise a conflict.** A title is a human-authored label, not an
operational fact. `Quick Check-in` versus `Michael Reeves - Quick Sync` is two
systems naming the same meeting differently — expected behaviour, not
disagreement about the world. Both titles stay visible on the field's
observations; they just do not raise an alarm. Same reasoning as §4's treatment
of notes and descriptions.

**Result: exactly three conflicts, two of them critical.**

| Records | Field | Severity | Why it matters |
|---|---|---|---|
| CRM-1002 / CAL-A2 | `modality` | critical | You travel to an NYC office for a Zoom call |
| CRM-1002 / CAL-A2 | `location` | material | Same incident, complementary view |
| CRM-1009 / CAL-A10 | `status` | critical | CRM says cancelled, calendar still shows confirmed |

### Precedence never suppresses a cancellation

Source precedence is documented and applied per field:

| Field | Preferred | Reasoning |
|---|---|---|
| start / end / location | calendar | operationally authoritative for scheduling |
| attendees | union | neither source is complete |
| client, company, owner | CRM | authoritative for the relationship |
| status | CRM | reflects deal state |

But status precedence has a sharp edge. If the CRM said `confirmed` and the
calendar said `cancelled`, blind CRM precedence would yield a canonical
"confirmed" with the contradiction buried in a field detail. Resolved display
value and operational warning are separate concerns, so a cancellation in
*either* source raises a top-level `operationalWarning` regardless of which value
wins the field. This dataset only exercises the CRM-cancelled direction; the rule
is symmetric on purpose.

---

## 9. Duplicates — detection is not destruction

The brief says one source contains a record that looks like a duplicate of
another in the same source. It does: **CAL-A5** (Investor Update - Pinnacle,
11:00) and **CAL-A6** (Pinnacle Group - Q1 Update, 11:30).

The obvious reading is "find it and merge it". This implementation does not,
and the distinction is deliberate:

```ts
type DedupeDecision =
  | { status: 'distinct' }
  | { status: 'duplicate'; canonicalRecordId; mergedRecordIds; confidence }
  | { status: 'possible_duplicate'; relatedRecordIds; confidence }
```

CAL-A5/A6 score **0.61** — same organizer and day, but thirty minutes apart, with
different titles and different attendee sets. A6 adds
`sandra.mills@pinnaclegp.com`, whom the CRM note independently predicts:
*"Kevin may bring CIO."* That is genuinely ambiguous. Collapsing a record is
irreversible, so within-source dedupe demands **more** evidence than merely
asserting that two records from different systems describe the same meeting — its
collapse threshold (0.90) is higher than the cross-source auto-match threshold
(0.85).

So both records survive, the relationship is recorded in lineage, and the
ambiguity is resolved downstream by 1:1 assignment:

```
CRM-1005 → CAL-A5   0.95   ← assigned
CRM-1005 → CAL-A6   0.73   ← recorded as an alternative
```

I detected the likely duplicate, but intentionally separated detection from
destructive deduplication. Because the evidence was ambiguous, both source
records are preserved and the ambiguity is carried through reconciliation rather
than resolved by a threshold.

**The invariant that makes this safe:**

> Every source record is consumed by at most one canonical assignment.
> An alternative candidate is a **reference, not an assignment**. It therefore
> remains unconsumed and eligible to appear as its own source-only meeting.

CAL-A6 is cited as an alternative on the Pinnacle meeting **and** appears in the
list as its own `calendar_only` meeting. Implementing "shows up as an alternative
and disappears from the output" would be a silent destructive merge — exactly
what conservative dedupe was meant to avoid. There is a test named
`does not consume an alternative candidate` guarding it.

Recording a runner-up does not by itself force review; only a *close* one does. A
candidate 0.22 behind the winner is a clear decision that happens to have a
second-place finisher. A candidate within 0.10 means 1:1 assignment effectively
broke a tie, which a human should see.

### The duplicate that isn't

**CAL-A3 and CAL-A18** are byte-identical apart from the date: `Weekly Team Sync`,
the same four attendees, the same 09:00, `is_recurring: true`, one week apart.
Any dedupe keyed on title plus time-of-day destroys a legitimate recurring
occurrence. Keying on the **absolute instant** is what protects them.

Note that the two hardest duplicate cases point in opposite directions: the real
duplicate has *different* titles and times, and the non-duplicate has *identical*
ones.

---

## 10. Malformed data

Nothing in this dataset is unsalvageable, so a hard `valid | invalid` split would
quarantine records that reconcile perfectly well. Ingestion is three-way:

```ts
type IngestionResult<T> = {
  valid:    T[]
  repaired: { record: T; repairs: Repair[] }[]
  rejected: { source; rawRecord; errors }[]     // stays empty on this data
}
```

| Record | Field | Raw | Repair |
|---|---|---|---|
| CRM-1008 | `meeting_date` | `"03-15/2025"` | → `2025-03-15` |
| CAL-A11 | `end_time` | `"2025-03-14T20:00"` | seconds added |
| CAL-A16 | attendee | `raj.patel[at]atlasvc.com` | → `raj.patel@atlasvc.com` |
| CRM-1017 | `client_name` | `"Multiple"` | → `null` |

**Repairs are surfaced, not silent.** They travel on every meeting derived from a
repaired record and appear in the UI with raw value, repaired value and the rule
that fired. Catching malformed data is worth nothing if the catch is invisible.

Three notes on the repairs themselves:

- The date repair is not a special case for one literal. It pulls out the digit
  groups, reads the four-digit group as the year and the remainder as
  month-then-day. The result, 2025-03-15, is independently corroborated by CAL-A9
  — the Atlas Ventures lunch — which it then matches.
- `"Multiple"` is repaired at the boundary rather than handled downstream, so
  person-name matching never acquires a magic case.
- `external-guests` in CAL-A20 is not an address and cannot be repaired into one.
  It is retained as an opaque participant with a data-quality warning rather than
  dropped.

**Timezone interpretation is deliberately not a per-record repair.** It applies
uniformly to every naive timestamp in both files, so listing it forty-odd times
would bury the four repairs that fix actual malformation. The fact is preserved
where it belongs: `zoneAssumed` on each record, and `assumedTimeZone` once in the
ingestion summary. CAL-A4 is the only record where `zoneAssumed` is false — which
is exactly the asymmetry worth being able to see.

---

## 11. API and front end

```
GET /api/meetings              ?status=&conflicts=true&source=
GET /api/meetings/:id
GET /api/ingestion-summary     counts, repairs, warnings, dedupe relationships
GET /api/health
```

Responses carry the full `UnifiedMeeting`, including `signals`, `coverage`,
`reviewReasons`, `alternatives`, `lineage`, `dataQuality` and
`operationalWarnings`. The scoring weights are therefore visible *in the
response* rather than buried in a constant, and "why 0.76?" is answerable by
expanding a row.

**There is no `POST /api/sync`.** It would raise questions the design does not
otherwise have to answer — sync races, in-flight reads, atomic replacement,
failure semantics for the previous result — on a service whose inputs are two
static files, and none of that demonstrates anything about reconciliation.
Development re-runs go through `npm run reconcile`. Determinism is asserted by
test instead:

```ts
expect(reconcile(crm, calendar)).toEqual(reconcile(crm, calendar))
```

The front end is a list with an expandable detail panel, and it is deliberately
a visualization of the engine's decisions rather than a table that happens to sit
beside one. Each row shows status, conflict badges and the confidence/coverage
pair; expanding one shows the signal-by-signal breakdown with `n/a` for
non-applicable signals, per-field provenance, the attendee union with per-source
lineage, alternatives, repairs and dedupe relationships.

---

## 12. Assumptions

1. **Naive timestamps are `America/New_York`, with DST applied.** The one
   explicitly-zoned record then sits 60 minutes from its CRM counterpart (§7).
   The alternative reading — that the author intended a fixed −05:00 offset —
   would produce an exact match, but adopting it means choosing the assumption
   that manufactures agreement. Documented rather than silently resolved.
2. **The CRM is authoritative for relationship data, the calendar for
   scheduling.** Applied per field, never silently; all observations retained.
3. **A cancellation in either source is always surfaced**, regardless of
   precedence.
4. **CRM `meeting_type: "Internal"` implies a physical meeting** unless the
   location says otherwise.
5. **`"Multiple"` is a placeholder, not a person.** Other placeholder-looking
   values are listed in `CLIENT_NAME_SENTINELS`.
6. **Weights and thresholds are tunable.** They were chosen by checking that each
   planted ambiguity lands where a careful human would put it — not by tuning
   until a desired match count appeared.

---

## 13. Trade-offs, and what I would change for production

**Accepted here:**

- *Greedy 1:1 assignment, not optimal.* At 20×22 the Hungarian algorithm would
  complete instantly, but greedy plus explicitly recorded runners-up is the
  honest amount of machinery for 440 candidate pairs. The seam is clean if the
  input grows.
- *In-memory, recomputed at startup.* Correct for static files; wrong the moment
  they are not.
- *Blocking by date ±1 day.* A clarity measure at this size rather than a
  performance one, and the natural place to insert a real blocking index.
- *`organizationSimilarity` is dataset-scoped.* It works on these nine pairs and
  will break on legal suffixes and abbreviations in general.
- *No manual-review UI.* `needs_review` is a real engine state, but resolving one
  is out of scope; the brief describes a read path.

**For production:**

```
sources → immutable raw event store → normalization → matching/reconciliation
        → canonical meeting store → API

+ incremental reconciliation (diff against prior state, not full recompute)
+ idempotency keys on ingestion
+ versioned matching rules, so a threshold change is auditable and replayable
+ a real manual-review queue that persists human decisions and feeds them back
  as training signal
+ observability on the score distribution -- a drift in the needs_review rate is
  the earliest signal that an upstream system changed its format
+ optimal assignment once candidate sets stop being small
```

The most valuable of those is the review queue. `needs_review` is currently a
terminal state; in a real system a human resolves it, and that resolution is the
most useful data the whole pipeline produces.

---

## 14. Results

25 unified meetings from 42 source records:

| Status | Count | Records |
|---|---|---|
| `matched` | 15 | High confidence, adequate coverage, no material disagreement |
| `needs_review` | 2 | CRM-1004/CAL-A4 (60 min, DST), CRM-1016/CAL-A17 (120 min) |
| `crm_only` | 3 | CRM-1003, CRM-1010, CRM-1020 |
| `calendar_only` | 5 | CAL-A3, CAL-A6, CAL-A11, CAL-A18, CAL-A19 |

Accounting: 17 pairings consume 17 CRM + 17 calendar records; 20 − 17 = 3
CRM-only, 22 − 17 = 5 calendar-only. There is a test asserting this identity, and
another asserting no source record appears in more than one meeting.

Also: **3 conflicts** (2 critical), **4 repairs**, **0 rejected records**, **1**
within-source `possible_duplicate` relationship.

**36 tests**, one per planted ambiguity rather than one per line of code —
including the DST reading of CAL-A4, the coverage floor that gates CAL-A11, the
alternative that must not be consumed, the recurring series that must not
collapse, the venue that must not be flagged, and the guard that no CRM
participant ever carries a synthesized email.

---

## 15. AI collaboration

The design process is documented in [`docs/ai-collaboration.md`](docs/ai-collaboration.md),
including the two places where an initial design was wrong and had to be
corrected: participant-email synthesis, which contradicted the project's own
governing principle, and a fixed-offset timezone assumption that DST invalidated.

## 16. Time spent

Roughly **6 hours**: about 3 on design and reconciliation semantics, 1.5 on
implementation, 0.75 on tests, 0.5 on the front end, and the remainder on this
README. The ratio is deliberate — the front end is thin because it is a view onto
decisions the engine already made, and the design time is where the assignment
actually lives.
