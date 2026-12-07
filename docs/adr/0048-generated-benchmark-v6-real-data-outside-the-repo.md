# ADR-0048 — A Generated Benchmark over Real Data: 90 Questions in the v5 Shape, Computed Live, Kept Out of the Repository

## Status

**Accepted (December 2026).** The agent's second NetBox instance holds a real production
export — racks, devices and cables from an operator's NetBox, with its customers as tenants —
and none of the 90 hand-written v5 questions has ground truth there. `netbox-benchmark-v6` is
a 90-question set in v5's exact shape (three tiers by retrieval mechanism, v5's answer-type mix
per tier, every island in every tier, absence twins, contrast pairs) that is **generated** by
30 archetype functions against the live instance, with every answer computed through a
read-only token at build time and every scoped ground-truth call required to narrow the table.
The question set lives beside the data, outside the public repository; records list categories,
not questions. First full run: correctness **1.0** on all 90, which is read as a ceiling for
this model on this set, not as a result about the model.
**Repository**: [https://github.com/FinnMacCumail/ollamaDeepAgents](https://github.com/FinnMacCumail/ollamaDeepAgents)
(`22fe331`, merge `5250ffd`; decision note
`docs/development/2026-12-06_benchmark-v6-imported-instance.md`; builder `scripts/benchmark_v6/`;
schema, validator, loader `tests/eval/dataset_v6.py`; runner `tests/eval/run_matrix_v6.py`;
records `docs/traces/2026-12-07_netbox-benchmark-v6_baseline.md`,
`…_baseline-subset2.md`; LangSmith `…-v6-baseline-fee731d0`)
**Extends**: [ADR-0037](0037-stratified-benchmark-v5-difficulty-not-capability.md) (the v5
design and its authoring rules), [ADR-0030](0030-model-matrix-evaluation-harness.md) (the
harness), [ADR-0033](0033-reference-grounded-correctness-evaluator.md) (the judge)
**Bears on**: [ADR-0041](0041-in-lookup-silently-ignored-reject-in-validator.md) /
[ADR-0045](0045-schema-driven-filter-validation-null-wire-tool-results-twice.md) /
[ADR-0047](0047-result-envelope-silently-unfiltered-detector.md) (a filter that answers 200
and the whole table — now a guard on the benchmark's own ground truth),
[ADR-0046](0046-strata-inference-server-same-weights-faster-agent.md) (the server the run used)

## Context

Everything measured in Phase 5 so far was measured against NetBox's demo data plus a seeded
tenant (ADR-0037): 141 devices, 52 racks, 30 sites, 12 tenants, synthetic names, every domain
populated. On 2026-11-29 a parallel session imported a production export into a **second**
NetBox 4.3.3 instance on another port, leaving the demo instance and every v5 baseline
untouched. The export is three table views — racks, devices, cables — from a network operator's
own NetBox, so the tenants are its real customers, the sites are real facilities and the
hostnames are real.

| | demo + seeded tenant (v5) | imported export (v6) |
|---|---|---|
| objects | 141 devices, 52 racks, 30 sites, 12 tenants; prefixes, VLANs, VMs, circuits, power feeds | 1,450 devices, 160 racks, 22 sites, 94 tenants, 5,111 cables, 472 addresses; **no** prefixes, VLANs, VMs, circuits or feeds |
| tenancy | sites and devices carry tenants | devices carry tenants (one operator 961, one large customer 219, 55 smaller customers 247, 23 untenanted); **sites carry none** |
| change log | seeded history with deletions | one import user, one day, create and update only |
| serials, asset tags, primary IPs | on the seeded tenant | on the operator's devices only (896 / 563 / 468); the large customer's devices carry none |
| ports | full templates | only cabled ports exist, inferred by the importer from the cable rows; all device types 1U |
| sensitive fields | none | a rack lock-combination custom field on 150 racks; free-text comments |
| names | synthetic | real |

Three things follow. **v5 is useless here**: none of its 90 questions has an answer on this
data, and a third of its domains do not exist. **Hand-authoring a replacement is the wrong
tool**: v5 took an authoring plan, three reference-wording fixes after the fact and an audit
that found four of six entities in an earlier set were not substrings of their own answers;
with 94 real tenants and 1,450 real hostnames the surface for that class of error is an order
of magnitude larger, and a re-import (the exports are snapshots; the importer will run again)
would invalidate every hand-computed answer. **The repository is public**: a question like
"how many devices does tenant X have at site Y" names a real customer and a real facility, and
the rack custom field holds physical lock codes. Nothing of that may be committed, and the
per-question tables the runner writes under `docs/traces/` had, until now, always carried the
question text.

## Decision

1. **Generate, do not type.** Thirty archetype functions, each over the loaded tables: build a
   candidate pool, pick targets deterministically (seeded, spread across the islands asked for,
   preferring objects no earlier archetype anchored on), compute the answer with live REST calls
   through the read-only token, render the question, the three-block reference
   (`ANSWER / ACCEPTABLE VARIANTS / CONTRADICTIONS`, at most 50 words) and the entities from a
   template. The filter string of every call is stored as the item's `source_query`, so every
   answer is recomputable after a re-import by replaying the build.
2. **The benchmark's own ground truth is held to the ADR-0041/0047 standard.** The client
   refuses any scoped call whose `count` is not below the endpoint's unfiltered total. A
   question whose "answer" is the whole table because NetBox dropped the filter cannot be built.
   This is the same arithmetic the envelope applies at run time, moved to build time, and it is
   why the one wrong key the agent later sent (`device_role_id`, 23 times) could never have
   produced a reference answer.
3. **v5's shape, exactly.** Tier is retrieval mechanism (simple ≤ 3 calls, medium ≤ 7, advanced
   ≤ 12); per tier count 7 / list 7 / value 6 / boolean 4 / explanation 3 / absence 3, v5's
   mix; every island in every tier; absence items carry no entities and have a twin with the
   same phrasing over a non-empty target; scope ambiguities become contrast pairs; no relative
   time; every entity a substring of its own answer block. The islands are redefined for data
   whose sites have no tenants: `operator` (the network operator), `major` (the one large
   customer), `tail` (the 55 smaller customers) and `unscoped` (site- or instance-scoped).
   The four evaluators, the sync loader, the budgets and the record format are v5's unchanged.
4. **Entities are identifiers, mechanically.** Device, rack, site, tenant and role names,
   serials, addresses; at least five characters; never digit-only (rack labels of the form
   `nn.nn.nn`, numeric serials and asset tags are excluded, which is why 39 of 90 items carry no
   entity and `correctness` is the primary metric throughout); never anything that also appears
   in the question; lists bounded at two to five named objects. A superlative is asked only
   where the maximum is verified unique, and a top-three only where the third exceeds the
   fourth.
5. **The set lives outside the repository, and nothing under `docs/` names a question.** The
   builder writes to a JSON file beside the data (path overridable), strips the lock-combination
   field and replaces comment text with a boolean on every record it reads, and the validator
   rejects any question or reference containing "combination", "lock code", "key code",
   "password" or "passcode". The runner's per-question table lists the archetype category and
   tier only. The questions exist in LangSmith, where the import's own decision record had
   already accepted that traces carry the data. Before the commit, every file was scanned
   against the three export tables for any real value, whole or tokenised.
6. **Provenance travels with the set.** The file records the instance URL, NetBox version,
   snapshot digest, seed, object counts and the number of ground-truth calls; the runner refuses
   to score it against a different URL or version unless told to. A re-import means a rebuild,
   not a re-score.

## Evidence

**Build** (seed 6, 2026-12-06): 90 of 90 items, 465 ground-truth calls, 0 validation errors,
2 warnings (four-character rack entities). Composition: absence 9 · boolean 12 · count 21 ·
explanation 9 · list 21 · value 18, v5's mix exactly; domains dcim 49, tenancy 17, cabling 9,
assets 5, ipam 5, changelog 3, power 1, virt 1; islands unscoped 39, tail 22, operator 18,
major 11, every island in every tier. Two dry runs preceded it: the first produced nine
validation errors (digit-only rack labels and serials as entities, a rack label inside a
device name, a temporal word) and two archetype failures (no unique change-log leader; no
qualifying tenant on one island) — each fixed as a rule in the generator, not an edit to a
question; the second was 88 of 90 (two pools too small, widened).

**Independent cross-check.** 47 of the 90 answers — every device count, device and rack list,
serial lookup, rack maximum and cable count — were recomputed from a full table dump taken
before the builder existed: **0 mismatches**. The remaining 43 are join and trace items whose
`source_query` is the only practical recomputation path.

**Smoke, then full**, on Strata (ADR-0046), `gpt-oss:20b` as judge:

| run | n | correctness | completeness | tool calls (budget) | agent time |
|---|---|---|---|---|---|
| smoke, first two per tier (2026-12-06) | 6 | 1.0 | 1.0 | 2.0 / 3.5 / 5.0 (≤3 / ≤7 / ≤12) | 8 min 7 s wall |
| **full (2026-12-07)** | **90** | **1.0** | **0.983** | **2.0 / 5.5 / 5.3** | **2,832 s** |

| | v5, envelope run (ADR-0047, demo instance) | v6 baseline (imported instance) |
|---|---|---|
| correctness · completeness | 0.961 · 0.972 | 1.0 · 0.983 |
| agent time (sum of 90 root runs) | 8,060 s | 2,832 s (median 21 s, p90 63 s, max 220 s) |
| model calls · tool calls | 384 · 387 | 395 · 386 |
| prompt tokens · completion tokens | 5.10 M · 113 k | 4.12 M · 82 k |
| within tool budget | — | 84 of 90 |
| envelope `WARNING` / `NOTE` firings | 0 / 2 | 0 / 0 (46 `INCOMPLETE` pagination lines) |
| run errors | 0 | 0 |

**The judge was read, not trusted.** All 90 `correctness` comments cite the specific figure or
names that matched. Both `completeness` dissents are judge error: on the false-premise site
item it wanted racks listed for a site that does not exist (the agent said so; correctness
1.0); on a tenant-rack list the agent named all five racks exactly as the reference does, and
the judge mistook the three-name entity list — two labels too short to be entities — for the
full set.

**Where the cost went.** Six items exceeded budget: the two "what is this device cabled to
across every port kind" items (14 and 11 calls, both correct — the failure the 29 November
web-chat trace had recorded, now a scored medium item), the cabled-yes boolean (12), site ×
manufacturer (11), the PDU with most power cables (29) and the operator's commonest role (46).
The 46-call trace is the composite-read case of the 27 October review in miniature: the agent
enumerated 21 roles with `device_role_id` in one parallel batch, received 21 identical
validator rejections (ADR-0045), re-enumerated all 21 with `role_id` and `limit=1` reading
`matched_count` off the envelope header (ADR-0047), and answered correctly. Two things are
visible there: the resolve → enumerate → aggregate pattern a composite tool would do in one
call, and that a parallel tool batch repeats one wrong key N times before the model reads the
first rejection. Peak single-question context was 404 k prompt tokens.

**The schema validator did its job 27 times** (`device_role_id` 23, `cable_id` 2, `device_id`
2) and the envelope's probe never fired, which on this data means the agent sent no valid key
with a dropped value in 386 calls.

## Consequences

### Positive
- **The agent is now measured on real data, not a demo.** 1,450 devices, 94 tenants, 5,111
  cables and real naming — the shape the Platform-MCP plan's composite reads are meant for —
  with answers that are computed, cross-checked and recomputable, not typed.
- **Privacy by construction, in a public repository.** No name, reference, entity or lock code
  can reach the repository: the set is written outside it, the records list categories, the
  sensitive fields are stripped on read, and the pre-commit scan is against the source tables
  themselves.
- **The benchmark cannot be fooled by its own ground truth.** The narrowing guard means an
  ignored filter is a build failure, not a reference answer. v5 had no such guard; the ADR-0045
  null bug reached two full runs partly because the reference and the agent could agree on an
  unfiltered table.
- **A cost signal, immediately.** Six over-budget items and one 46-call trace are the gate for
  levers 2 and 3 of the platform plan (composite reads, upstream reconciliation): a change that
  brings those under budget at unchanged correctness is measurable on day one.
- **Rebuild is cheap.** 465 calls, under two minutes, deterministic by seed; a re-import or a
  NetBox upgrade means a new file with new provenance, not a day of authoring.

### Negative / limitations
- **A ceiling on first contact.** v6 as built does not discriminate at the top for this model;
  its signal on this model is cost (tool calls, overruns, tokens, agent time), not correctness.
  To regain headroom the advanced tier needs archetypes the data supports but the set does not
  yet ask: multi-hop cable traces through patch panels to the far-end device's tenant,
  cross-site tenant aggregates with a tie to break, change-log joins, absence items whose twin
  sits in another island. That is a wider plan and a new seed, not a redesign.
- **One model tested.** ADR-0037's correction applies in reverse: nothing is known about the
  set's power to separate *models* until a distant family has run it. The 1.0 says the set is
  easy for this model; it says nothing about whether it is easy.
- **Templated phrasing.** Thirty templates generate ninety questions, so the linguistic variety
  of v5's hand-written set is gone and three items of one archetype share a sentence shape. A
  model that has seen the shapes may do better than one that has not; the shapes are not in
  the repository, which limits but does not remove the concern.
- **39 items carry no entity**, so `entity_coverage` is defined on 51; twelve warnings name item
  pairs whose entities coincide (the same status label on two items; a tenant's sites named by
  both its site-list and footprint items), which the judge separates and coverage does not.
- **Thin domains.** Change log 3 items (one actor, one day), power 1, virtualisation 1 (ten
  clusters, no VMs). Nothing asks about free rack units or port utilisation because every
  device type is 1U and only cabled ports exist.
- **The cable answers are consistent with the import, not necessarily with the network.** The
  importer inferred port kinds from the cable rows and NetBox accepted every planned cable, so
  far-end and patch-panel items agree with the instance by construction.
- **The judge dissents are small but present** (two of 180 scores), and `correctness` 1.0 on 90
  items is at the top of the judge's range where its noise is one-sided.
- **The questions are in LangSmith.** The trade accepted by the import's decision record stands:
  traces and the dataset carry real names in a private workspace; the repository does not.

## Relationship to ADR-0037

ADR-0037 built the stratified shape — tier by mechanism, four axes, absence twins, contrast
pairs, entity self-match — by hand over synthetic data, and then learned that the set's
discriminating power was a property of the models tested, not the questions. This ADR keeps
every one of those rules and changes how a question comes to exist: a function over the live
tables, with the answer computed and guarded at build time, because the data is real, large,
renamable and unpublishable. The two sets now serve two instances — v5 stays the benchmark for
the demo and for the envelope and server comparisons already recorded; v6 is the benchmark for
the imported data and the gate for the composite-read work. ADR-0037's lesson about ceilings
is carried forward unchanged: a 1.0 on first contact is a statement about the set.

## References

- [Methods → Model-Matrix Benchmarking](../methods/benchmarking.md) (*Generating a set over data you cannot publish*)
- [Phase 5 → Overview](../phases/phase-5-production-deepagents/overview.md) ·
  [Phase 5 → Stratified Benchmark v5](../phases/phase-5-production-deepagents/stratified-benchmark-v5.md)
- [ADR-0037](0037-stratified-benchmark-v5-difficulty-not-capability.md) ·
  [ADR-0030](0030-model-matrix-evaluation-harness.md) ·
  [ADR-0033](0033-reference-grounded-correctness-evaluator.md) ·
  [ADR-0041](0041-in-lookup-silently-ignored-reject-in-validator.md) ·
  [ADR-0045](0045-schema-driven-filter-validation-null-wire-tool-results-twice.md) ·
  [ADR-0046](0046-strata-inference-server-same-weights-faster-agent.md) ·
  [ADR-0047](0047-result-envelope-silently-unfiltered-detector.md)
- Repository: `scripts/benchmark_v6/client.py` (`ReadOnlyNetBox`, the narrowing guard, sensitive
  stripping), `scripts/benchmark_v6/archetypes.py` (`Ctx`, `pick`, `ents`, the 30 archetypes,
  `PLAN`), `scripts/benchmark_v6/build.py`; `tests/eval/dataset_v6.py` (`BenchmarkExampleV6`,
  `validate_examples`, `check_provenance`, `ensure_dataset_v6`); `tests/eval/run_matrix_v6.py`;
  `tests/test_benchmark_v6.py`; decision note `docs/development/2026-12-06_benchmark-v6-imported-instance.md`;
  the import's own decision note of 29 November 2026 in the same directory
