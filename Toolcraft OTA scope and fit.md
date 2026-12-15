# Toolcraft OTA: scope and fit

Dec 15, 2026 @Adam

## Purpose and short answer

Toolcraft is a strong OTA candidate because it is a new way of building software that has to be tried with real users before it can be standardised. That is what prototype authority is for.

The portfolio meets about 80% of needs with SuperApps, 15% with small purpose-built tools, and leaves 5% for edge innovation. Today the 15% is met ad hoc: one-off tools with their own data access, no shared parts, no audit, and no path to retire or promote them.

The OTA should build **the factory for tools, not the tools**: a tool kit, a tool registry with an automated life cycle, and a harvest pipeline. Together they make the 15% fast to build, safe by default, and a source of parts and ideas for the SuperApps.

## How toolcraft works

Every tool starts from the kit, earns its way to wider use, and either proves itself or retires. The kit improves as parts that many tools repeat are harvested back into it.

*Diagram: Tools are checked before they spread and expire unless renewed (toolcraft life cycle · 4 stages, harvest and expiry)*

Promotion follows four steps, Adopt, Harden, Integrate and Ship, and ends with the tool or its best parts inside a SuperApp.

## Prototype scope

The OTA builds the factory and proves it with a handful of seed tools. It does not become the organisation's tool shop.

**In scope**

- **Tool kit:**
  - A starter template for the tool shell, built from the enterprise design system.
  - Tradecraft components: entity cards, timelines, maps, tables and evidence panels that analysts already know.
  - The plumbing contracts packaged as an SDK: data only through the MCP gateway, authorization through the enterprise policy service, SI only through the enterprise agent runtime under SI assurance, and audit on by default.
  - Embedded skills, so an SI agent can scaffold a working tool from a plain description. The skills always produce code, never configuration for a low-code runtime.
- **Tool registry and life cycle:** each tool moves through Scratch, Shared, Registered and Promoted, with automatic contract checks at each step, expiry by default unless renewed, and usage data that informs promotion.
- **Harvest pipeline:** finds components and patterns that several tools repeat, and proposes them back into the kit or into a SuperApp.
- **Promotion path:** the Adopt, Harden, Integrate, Ship handoff of a proven tool into a SuperApp, with the receiving team named before work starts.
- **Seed tools:** three to five small tools built with real analysts, chosen to exercise the kit, not to clear the backlog.

**Out of scope**

- Building the mission tool backlog beyond the seed tools.
- Anything that competes with or replaces a SuperApp.
- A separate runtime, identity service, data store or low-code platform.
- Direct database or source-system access from tools; all data goes through the gateway.

## Conditions for every deliverable

These conditions keep the factory reusable and stop it from becoming a parallel stack. The lead has freedom on how; these fix where the result lands.

- **Deep modules where appropriate.** The registry, life cycle and harvest services hide their complexity behind small, stable interfaces, such as "register this tool" or "is this tool still compliant".
- **Every platform exposes both an API and MCP.** The registry and life cycle are offered as a versioned API and as MCP tools with the same contract, so the developer portal, applications and SI agents all use them the same way.
- **Tools are code.** Every tool lives in a repository the organisation owns and builds through the standard pipeline. Drag-and-drop or SI-assisted building is fine if it generates that code.
- **Contracts before registration.** No tool reaches Registered without passing the plumbing contracts automatically.
- **Expiry by default.** Every tool carries an expiry date; renewal is a deliberate act backed by usage.
- **Standard plumbing.** Runs on the enterprise application platform; SI work runs on the enterprise agent runtime under SI assurance; markings are inherited, never widened.
- **Self-hosted and open source.** No commercial SaaS, consistent with the environment.
- **Government data rights** to the kit, registry, SDK, skills and seed tools.
- **Evidence gates.** No phase starts until the previous one shows its measures with real users.
- **Phase 0 approval** by the technical director before any build spend.

## The interface question

Toolcraft is the one place where the portfolio's "no new user interface" rule needs a deliberate answer, because tools have screens. There are two workable options, and the choice shapes the kit.

| Option | How it works | Strength | Risk |
| --- | --- | --- | --- |
| Sanctioned tool shell | One shell, built entirely from the design system, is the only host for toolcraft tools | Fast to build; consistent look; easy to audit | Can drift into a second SuperApp if promotion and expiry are weak |
| Hosted in SuperApps | Tools open as panels or views inside an existing SuperApp's frame | Rule holds with no exception; promotion is a smaller step | Depends on every SuperApp offering a stable extension point |

The recommendation is to start with the sanctioned shell for speed, require every tool to run inside a SuperApp frame by Phase 4, and decide in Phase 0 which SuperApps offer the extension point.

## Phases, deliverables and measures

Five phases, each closed by a gate. Durations are set in Phase 0 with the contracting officer, and Phases 3 and 4 can be options rather than base work.

| Phase | Deliverables | Gate to pass |
| --- | --- | --- |
| 0. Frame | Seed tools chosen with analysts; receiving SuperApp teams named; interface option decided; contracts for the registry drafted | Technical director approves scope, seed tools and owners |
| 1. Kit | Shell template, tradecraft components, plumbing SDK, two seed tools | A seed tool goes from idea to running in days and passes the contracts |
| 2. Registry and life cycle | Registry, automated contract checks, expiry and renewal, usage data | Every seed tool is registered and is renewed or retired without manual chasing |
| 3. SI-assisted building | Skills that scaffold tools from a description, under SI assurance | A non-developer builds a compliant tool with SI help |
| 4. Harvest and hand over | Harvest pipeline; one tool promoted into a SuperApp; handover to the owning teams | A harvested component ships in a SuperApp, and the factory runs without OTA staff |

**Success measures**

- Time from idea to a working tool.
- Share of tools that pass the plumbing contracts on the first check.
- Tools retired on schedule rather than abandoned.
- Duplicate tools prevented at registration.
- Components harvested into the kit or a SuperApp.
- Tools promoted into SuperApps.

## Fit with the portfolio

Toolcraft complements the living knowledge OTA rather than overlapping it. The living knowledge work builds back-end services; toolcraft gives analysts a fast, safe way to put those services in front of a specific problem.

- **Living knowledge services** are among the first things seed tools should call: entity timelines, change alerts and collection gaps are natural small-tool material.
- **SuperApps** gain a steady supply of proven ideas and harvested components, and lose the pressure to absorb every niche request.
- **The developer portal** lists registered tools beside services, so engineers find what exists before building again.
- **SI assurance** sees every SI call a tool makes, because the SDK only allows SI through the enterprise agent runtime.

The two efforts should stay separate, each with its own gates, so each remains bounded and either can stop without stranding the other.

## Open questions

- [ ] Does the work qualify as a prototype under the OTA authority, and through which consortium or vehicle?
- [ ] Who is the contracting officer and the government sponsor?
- [ ] What data rights language secures the kit, SDK, skills and seed tools?
- [ ] At what classification can vendor staff work, and on which enclave?
- [ ] Sanctioned tool shell or hosted in SuperApps, and which SuperApps offer an extension point?
- [ ] Which analyst teams supply the seed tools?
- [ ] Who owns the kit and the registry after handover?
- [ ] Which phases are base work and which are options?
