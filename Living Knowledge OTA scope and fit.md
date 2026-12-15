# Living Knowledge OTA: scope and fit

Dec 14, 2026 · @Adam

## Purpose and short answer

An OTA is worth pursuing only if what it builds becomes shared back-end capability that the rest of the portfolio calls.

Four planned capabilities meet that test, and none exists yet: collaboration and annotation services, an entity and assertion store, context delivery and curation for SI, and the shared knowledge and time foundation that the Operational Research and Indications and Warning (I&W) platforms both sit on. Built together, they turn human enrichment into **living knowledge**: judgment captured as sourced assertions, kept current, tracked over time, and fed to I&W and Operational Research.

The OTA can build the services for all four. The mission judgment on top of them, such as warning synthesis, forecasting and tasking, stays with the mission platform owners. Its one fixed boundary is that it builds **no user interface**: every deliverable is a service that the existing data, people, chat, metrics and mission applications call from screens they already have. Within that boundary its lead has real latitude, and the work can double as the first pilot of context delivery and curation.

## What the architecture already has

The parts exist on paper across six areas; most are designed or planned rather than running. The prototype should build on them, not beside them.

| Area | Capability | What it does | Status |
| --- | --- | --- | --- |
| Collaboration | Annotation and collaboration services | Comments, annotations, collections, tags and follows anchored to any content (W3C Web Annotation); access inherited from the source; declared into records management when it becomes evidence | Designed, not built |
| Human enrichment | Knowledge flags and curation | People flag stale or wrong context; an SI curator proposes fixes; a custody service approves them | Planned |
| Knowledge management | Context delivery for SI | Supplies, scopes, assembles, checks and records the context SI receives, and improves it through a gated loop | Designed, not built |
| Knowledge management | Content warehouses, reference data and reusable procedures | Curated collected and created content, reference data, and procedures SI can reuse | Warehouses and reference data running; procedures planned |
| Knowledge over time | Entity and assertion store; similarity search | People, places, things and their relationships; time-aware memory; "find me more like this" | Planned |
| Knowledge over time | Time windows and supersession | Event timing, analytic records, catching superseded sources at ingest | Designed |
| Indications and Warning | Indicator monitoring | Indicators, temporal patterns, trajectories, competing hypotheses, watch, collection-gap detection, alerting | Designed |
| Operational Research | Analytic workflow services | Analytic workspace, red-teaming, argument structure, memory, forecasting and assessment | Designed |
| Assurance | Provenance, custody and approval | Who asserted what from which source; approval of anything SI remembers | Partly designed |

The one pattern that ties these together is the three interaction modes: I know nothing, Tell me more, Find me more like this.

## The gap: living knowledge over time

Each capability above holds something, but none turns a person's judgment into a tracked fact that changes over time. An annotation today is a comment on a page. It is not yet something I&W can watch or Operational Research can test.

The missing piece has four parts:

1. **Structured assertions.** An analyst's annotation becomes a claim about an entity ("X is assessed to be Y"), with source, author, confidence in ICD 203 terms, and the marking it inherits.
2. **Two clocks.** Each assertion records when it was true in the world and when we came to know it. That answers "what did we know, and when", which audits, retrospectives and forecasting all need.
3. **Change signals.** When an assertion on a followed entity is added, contradicted or superseded, the people and agents who follow it are told. Those signals feed indicator monitoring.
4. **A correction loop.** Stale or wrong assertions are flagged, the curator proposes a fix, and a custody service approves it, so SI never learns from knowledge nobody checked.

Together these make human enrichment a durable asset instead of a comment thread.

## Prototype scope

The OTA builds the back-end services for the four capabilities and proves them on one real workflow. It builds no user interface, runtime or identity of its own, and no service that makes a mission judgment.

**In scope**

- **Collaboration services:** create, read and follow annotations, collections and tags anchored to any content, on the W3C Web Annotation model, with access inherited from the source and declaration into records management.
- **Entity and assertion store:** people, places, things and their relationships, with a bitemporal assertion model (valid time and knowledge time), provenance in PROV-O, similarity search, and a partition for SI memory.
- **Context delivery and curation:** supply, scope, assemble, check and record the context SI receives; a knowledge-flags service; an SI curator that proposes fixes to a custody service; a library of reusable procedures.
- **Living knowledge services:** turning annotations into sourced assertions; change events on followed entities, delivered to the enterprise work inbox and published to indicator monitoring; a timeline query that returns an entity's assertions over time.
- **Knowledge and time foundation for the mission platforms:**
  - Knowledge currency: tracks whether each assertion and source is still current.
  - Temporal validity: records when information stops being actionable.
  - Institutional knowledge graph: the organisation's long-term memory, built on the entity and assertion store rather than beside it.
  - Semantic change detection: what changed between versions of a document or assessment, and what the change means.
  - Temporal reasoning: orders events and projects their sequence for analysts to judge.
  - Weak signal fusion: combines small change events into candidate patterns for I&W review.
  - Collection gap mapping: shows what is not known about an entity or question.
  - Similarity to past work: finds earlier requirements and products like the current one.

**Stretch:** anomaly detection on change events, if the signal phase finishes early.

**Out of scope**

- **Any user interface:** no new app, screen or standalone viewer. Existing applications render everything the services return.
- **Mission judgment services:** strategic warning synthesis, forecasting and anticipatory surfacing, outcome assessment, research orchestration, cross-requirement fusion, tasking, and policymaker communication. These stay with the mission platform owners and call the foundation the OTA builds.
- A separate agent runtime; the enterprise agent runtime stays the only one.
- Its own identity or authorization; the enterprise identity and authorization services apply.
- A store chosen outside the enterprise data decisions, or its own search cluster.
- Anything that duplicates records retention or declaration.

**Testbed:** one recurring Operational Research workflow plus one I&W indicator set, chosen with the platform owners in Phase 0. Analysts see results in the applications they already use.

## Conditions for every deliverable

These conditions are what make the work reusable. They give the lead freedom on how, while fixing where the result lands.

- **Back end only.** The OTA builds services, never screens. The team that owns each application adds any view, using the enterprise design system.
- **Deep modules where appropriate.** Each service hides real complexity behind a small, stable interface, such as "record this assertion" or "what changed on this entity since this date". Callers never see tables, queues or internal steps, so the implementation can change without breaking them.
- **Every platform exposes both an API and MCP.** Each capability is offered as a versioned API (OpenAPI for requests, AsyncAPI for events) and as MCP tools with the same contract, so applications and SI agents call the same thing in the way that suits them.
- **Standard plumbing.** Runs on the enterprise application platform; data comes through the MCP gateway; SI work runs on the enterprise agent runtime under SI assurance; markings are inherited, never widened.
- **Open standards.** W3C Web Annotation for anchors, PROV-O for provenance, ICD 203 for confidence language.
- **Self-hosted and open source.** No commercial SaaS, consistent with the environment.
- **Government data rights** to all APIs, schemas and code.
- **A named destination.** Each component names the platform that will own it after the OTA, and that owner signs off at each gate.
- **Evidence gates.** No phase starts until the previous one shows its measures on real data.
- **No self-checking.** The SI curator never approves its own proposals; the custody service and a person do.
- **Phase 0 approval** by the technical director before any build spend.

## Phases, deliverables and measures

Five phases, each closed by a gate. The foundation roughly doubles the scope, so durations are set in Phase 0 with the contracting officer, and later phases can be options rather than base work.

| Phase | Deliverables | Gate to pass |
| --- | --- | --- |
| 0. Frame | Testbed chosen; owners named for each capability with the Operational Research and I&W platform owners; API and MCP contracts and the assertion schema drafted with the teams whose applications will call them; data rights and classification agreed | Technical director approves scope, owners and contracts |
| 1. Capture | Annotation and follow services; entity and assertion store with both clocks and provenance; annotation-to-assertion service; institutional knowledge graph on the store | Testbed assertions, created from an existing application, carry source, author, confidence and both clocks |
| 2. Keep current | Knowledge currency; temporal validity; semantic change detection; change events to the work inbox and indicator monitoring; timeline query | Stale or superseded knowledge is flagged before analysts or SI use it, and analysts see changes faster than today |
| 3. Signal | Temporal reasoning; weak signal fusion; collection gap mapping; similarity to past work; consumed by one I&W indicator set and one Operational Research workflow | Mission platform owners accept the services into their platforms |
| 4. Correct and hand over | Context delivery services; knowledge flags; SI curator proposing to the custody service; handover packages to each owner | A second application calls the services without OTA staff |

**Success measures**

- Time from a change in an assertion to the right analyst knowing about it.
- Share of annotations reused as assertions by someone other than their author.
- Superseded or contradicted sources caught before SI uses them.
- Time from a flag to an approved fix.
- Number of platforms consuming the capability at handover (target: two or more).
- Mission platform services that call the foundation instead of keeping their own copy of knowledge.

## Transition map

Nothing the OTA builds is left without an owner. The assertion model is the core; every other service lands on a platform already in the architecture, and every screen stays in an application that already exists.

*Diagram: Every OTA component lands on a platform the portfolio already owns (transition map · 5 components, 5 destinations)*

Operational Research is the first consumer through the testbed: its forecasting and assessment services read assertions and their history through the same API and MCP tools any application would use.

## Open questions

- [ ] Does the work qualify as a prototype under the OTA authority, and through which consortium or vehicle?
- [ ] Who is the contracting officer and the government sponsor?
- [ ] What data rights language secures the APIs, schemas and code?
- [ ] At what classification can vendor staff work, and on which enclave?
- [ ] Who owns the entity and assertion store, so the assertion model has a permanent home?
- [ ] Which Operational Research workflow and I&W indicator set form the testbed?
- [ ] Is this the first context delivery and curation pilot, or does it run alongside one?
- [ ] Do the Operational Research and I&W platform owners agree to build their judgment services on this foundation, and to own the handover?
- [ ] Which phases are base work and which are options?
