# Agentic product development lifecycle: playbook

Every product or feature runs through one traceable lifecycle, from idea to closeout. Humans own the decisions and gates. AI agents do more of the analysis, drafting, building and monitoring at each stage. This playbook is the reference for that lifecycle; [standing-instructions.md](standing-instructions.md) holds the condensed rules that make Claude work this way in any project.

## The lifecycle at a glance

![Lifecycle diagram: idea, scope and prioritize lead into a repeating build loop (discover and design, milestones, work breakdown, initiation, execution), then go-live, maintain and closeout, with five human gates G0 to G4](docs/portfolio-deck/assets/lifecycle.svg)

Stages 1 to 3 decide whether to build. Stages 4 to 8 are the build loop, which repeats for each new use case. Stages 10 to 12 release, sustain and close, and closeout feeds the next idea back in at stage 1.

## Operating principles

Ten rules hold at every stage, whoever or whatever does the work.

1. **One traceability spine.** Every objective, key result, requirement, work package, test and gate has an ID and a link to the item above it. Nothing is built that no requirement asks for. No requirement exists that no objective needs.
2. **Outcomes before output.** Start from the objective and its measure, then the requirement, then the work. A milestone counts only when an objective moves.
3. **Label every assumption.** Dates, estimates, targets and team sizes are marked as assumptions until someone with authority accepts them. Each one shows its basis and confidence (for example ±30%).
4. **Evidence over assertion.** "Done" means verified against a stated test or acceptance criterion, with the evidence linked. Say what was not verified.
5. **Gates are decisions, not meetings.** Each gate has written entry and exit criteria, a named decider and three outcomes: go, go with conditions, or stop.
6. **Humans own decisions; agents own drafts and checks.** AI proposes, analyses, builds and monitors. People decide scope, priority, risk acceptance, release and spend.
7. **Small batches, fast loops.** Work in increments a team can finish and show in one to two weeks. Each new use case re-enters the build loop on the same platform.
8. **Risks are managed weekly.** The RAID log is live. Every risk has an owner, a trigger and a response, and the top risks reach the steering group.
9. **Change is controlled, not avoided.** Any change to scope, date or cost goes through one change log, with its impact traced through the spine.
10. **Close the loop.** Every release ends with key results scored against targets and lessons fed into the next idea.

## Stage-by-stage playbook

Twelve stages, five gates. Each stage has a fixed set of outputs with IDs, and each gate has one named decider.

| # | Stage | Purpose | Outputs (IDs) | Exit or gate | Human decides |
| --- | --- | --- | --- | --- | --- |
| 1 | Idea or feature request | Capture the problem, who has it and why now | Intake brief (IDEA-n): problem, user, evidence, rough value | Brief complete | Product lead: worth scoping? |
| 2 | Scope definition, refinement and clarification | Turn the idea into a bounded problem | Problem statement, in and out of scope, open questions, first objectives (OBJ-n) | **G0 Intake**: scope clear, no blocking questions | Sponsor: accept into the backlog |
| 3 | Prioritization | Rank against everything else competing for the team | Scored backlog (RICE or WSJF), value case, rough size (t-shirt) | **G1 Commit**: funded for discovery | Portfolio or product council |
| 4 | Discover and design | Learn what users need and how to build it | User research, requirements (REQ-n), architecture and platform design, acceptance criteria (VER-n), evals for AI parts | Design review passed | Engineering and design leads |
| 5 | Milestones focused on objectives | Set the checkpoints that prove each objective | Milestones (MS-n) and gates, each tied to an OBJ; phase plan | Milestones agreed | Sponsor and product lead |
| 6 | Work breakdown mapped to requirements | Split the work so every piece serves a requirement | WBS (WBS-n.n) with effort and owners, schedule, critical path, traceability matrix | **G2 Plan baseline**: every REQ traced to WBS, VER and a gate | Steering group: baseline scope, date, cost |
| 7 | Project initiation | Stand up the team and the ways of working | Charter, RACI, RAID log, comms plan, governance cadence, KPI baselines | Kickoff held | Sponsor signs the charter |
| 8 | Execution | Build in short increments and prove it works | Increments, prototypes, test and eval results, production environment, shadow-mode results | Acceptance criteria met | Team leads per increment |
| 9 | Monitoring and control | Keep the plan true and act early | Weekly status, burn-up, RAID updates, change log (CR-n), KPI tracking | Runs every week until closeout | Program lead escalates; steering decides changes |
| 10 | Go-live and rollout | Release safely and widen in steps | Go-live sign-off, staged rollout plan, rollback plan, support runbook | **G3 Launch readiness**: VER passed, risks accepted | Release owner and sponsor |
| 11 | Maintenance | Keep it healthy and learn from use | SLOs, incident log, eval drift checks, backlog of fixes | Ongoing | Operations owner |
| 12 | Project closeout | Prove the outcome and hand over | Key results scored against targets, lessons learned, handover, archive | **G4 Closeout**: every KR scored with evidence, owner accepts | Sponsor closes; next idea enters at stage 1 |

Stages 4 to 10 are the build loop. Each new use case goes round it again on the same platform, so a large program is a series of loops, not one long waterfall. In SAFe terms, stages 1 to 3 sit in the portfolio Kanban, stages 4 to 6 in PI planning, and stages 8 to 10 in the iterations and release.

## Traceability spine

Every item carries an ID and points up to its parent, so any piece of work can be traced to the objective it serves and the evidence that it is done.

| ID | Item | Points up to | Created at stage | Example |
| --- | --- | --- | --- | --- |
| IDEA-n | Intake brief | None | 1 | IDEA-7: voice journaling that reads mood |
| OBJ-n | Objective: qualitative, ambitious, time-bound | IDEA | 2 | OBJ-2: users notice a low-mood trend early |
| KR-n | Key result: measurable outcome with baseline, target and date | OBJ | Drafted at 2, specified at 4, scored at 12 | KR-4: 60% of new users finish the learning phase within 14 days |
| LI-n | Leading indicator: weekly signal that predicts a KR | KR | 4 | LI-7: share of users who record a second entry within 48 hours |
| GR-n | Guardrail: metric that must not get worse | OBJ | 4 | GR-2: no missed crisis-language cases on the clinician test set |
| KPI-n | Health metric that persists beyond the cycle | Product | 7, monitored at 11 | KPI-1: crash-free sessions |
| REQ-n | Requirement (functional or not) | OBJ, and the KR it is expected to move | 4 | REQ-11: personal baseline after 10 entries, moves KR-4 |
| VER-n | Test, eval or acceptance criterion | REQ | 4 | VER-11: baseline converges in a 200-person study |
| MS-n / Gn | Milestone or gate | OBJ, and the VERs it accepts | 5 | G1 accepts VER-09 to VER-14 |
| WBS-n.n | Work package with owner and effort | REQ | 6 | WBS-2.3: baseline engine, 6 person-weeks |
| R-n, A-n, I-n, D-n | Risk, assumption, issue, dependency | The REQ, WBS or gate it threatens | 6 onwards | R-3: study recruiting slips, threatens G1 |
| CR-n | Change request | Every ID it changes | 9 | CR-2: add Android, moves G3 by 4 weeks |

The examples are illustrative.

**Matrix rules**, checked at every gate and whenever the plan changes:

- Every OBJ has at least one KPI and one REQ.
- Every REQ has at least one WBS package, one VER and one accepting gate.
- Every WBS package traces to a REQ. Orphan work is cut or justified with a new REQ.
- Every gate lists the VERs it accepts and the evidence for each.
- A change request lists every ID it touches and its effect on date, cost and KPIs.

The matrix itself is one table: a row per REQ, with columns OBJ, WBS, VER, gate, status and evidence link. An agent can check the rules above automatically and flag gaps before each gate.

## Metrics and OKRs

Each objective is measured by two to four key results. Every key result gets a written metric spec and a measured baseline before the plan is baselined at G2. It is checked weekly and scored at closeout. The objective says where we want to go; the key results say how we will know we got there.

### Four kinds of metric

| Kind | ID | Question it answers | Lifetime |
| --- | --- | --- | --- |
| Key result | KR-n | Did the objective move? An outcome, from a baseline to a target by a date | One cycle (a quarter or a release) |
| Leading indicator | LI-n | Is the key result likely to move? A weekly signal the team can influence | Same as its key result |
| Guardrail | GR-n | What must not get worse while we chase the key result? | Permanent |
| Health KPI | KPI-n | Is the product healthy overall? | Permanent |

Key results are lagging: they move slowly and prove the outcome. Leading indicators move weekly and give early warning. Guardrails stop a team hitting a key result by damaging something else.

![Metric tree: objective OBJ-2 is measured by key results KR-4 and KR-5, predicted by leading indicators LI-7 and LI-8, which are moved by requirements REQ-11, REQ-14 and REQ-16; guardrail GR-2 is watched alongside](docs/metric-tree.svg)

Read it right to left: requirements move leading indicators, leading indicators predict key results, and key results prove the objective. The guardrail is watched the whole time. The example is illustrative.

### Writing a good key result

A key result passes six tests:

1. **Outcome, not output.** "60% of new users finish the learning phase" is a key result. "Ship the onboarding flow" is output and belongs in the WBS.
2. **From, to, by.** A baseline, a target, a unit and a date: from X to Y by date.
3. **Measurable.** A data source exists today, or an instrumentation requirement is in the plan.
4. **Within reach.** The team can influence it within the cycle.
5. **Paired with a guardrail,** so it cannot be gamed.
6. **Typed.** Committed (expected to hit 1.0) or aspirational (0.7 is a good result).

### Establishing a key result: the metric spec

Each key result gets a one-page spec, drafted at stage 4 and approved at G2.

| Field | What to write |
| --- | --- |
| ID and name | KR-n, a short name |
| Objective | The OBJ it measures |
| Definition | Formula, numerator and denominator, unit, who counts (all users, new users, a segment) |
| Data source | The event, table or survey it comes from, and who owns that data |
| Baseline | Value, date range, method and sample size; or a dated plan to measure it |
| Target and rationale | The number and why: history, benchmark, pilot result or stretch |
| Deadline and cadence | Scoring date; weekly check-in day |
| Type | Committed or aspirational |
| Leading indicators | LI-n that should move first |
| Guardrails | GR-n watched alongside |
| Instrumentation | The REQ that captures the data and the VER that proves it is accurate |
| Owner | One person accountable for the number |

**No baseline, no target.** If the metric is not measured yet, the first work is instrumentation: a requirement to capture the data and a test that proves it is accurate. Measure for two to four weeks (a starting assumption, adjust per metric), then set the target at the next gate. Until then the target is labelled an assumption. A pilot, a benchmark or shadow-mode data can give a provisional baseline, marked as such.

### Metrics through the lifecycle

| # | Stage | Metric work | Gate check |
| --- | --- | --- | --- |
| 1 | Idea | Quantify the problem as it is today | |
| 2 | Scope | Draft the objective and candidate key results | G0: every OBJ has candidate KRs |
| 3 | Prioritization | State the value case as expected key-result movement | G1: the expected movement justifies the cost |
| 4 | Discover and design | Write metric specs, guardrails and leading indicators; add instrumentation requirements | |
| 5 | Milestones | Name the signal each milestone should show | |
| 6 | Work breakdown | Plan instrumentation and dashboard work packages | G2: every KR has an approved spec, owner, data source and baseline or baseline plan |
| 7 | Initiation | Capture baselines; dashboard live; KR owners named in the RACI | |
| 8 | Execution | Measure leading indicators in experiments and shadow mode before full release | |
| 9 | Monitoring and control | Weekly key-result check-in; change requests for any target or definition change | |
| 10 | Go-live and rollout | Guardrails act as rollback triggers; widen the rollout as key results move | G3: guardrails green, KR signal in the expected direction |
| 11 | Maintenance | Health KPIs and guardrails monitored; drift alerts | |
| 12 | Closeout | Score each key result from 0.0 to 1.0, explain the gap, record lessons | G4: every KR scored with evidence |

### Weekly key-result check-in

One row per key result, the same day each week. It replaces the KPI line of the weekly status.

| KR | Baseline | Current | Target | Trend | Confidence (0 to 10) | Next action |
| --- | --- | --- | --- | --- | --- | --- |
| KR-4 | to be measured | 41% | 60% | rising | 6 | Test a day-2 reminder |

Confidence below 5 for two weeks in a row is escalated to the steering group. A target is changed only through a change request, never quietly.

### Traceability rules for metrics

These join the matrix rules above and are checked at every gate:

- Every OBJ has two to four KRs and at least one guardrail.
- Every KR has an approved spec, one owner, a data source, and a baseline or a dated baseline plan.
- Every KR is moved by at least one REQ. Each REQ names the KR it is expected to move, or is marked as enabling.
- Every KR's instrumentation is a REQ with its own WBS package and VER.
- Any change to a KR's target or definition is a CR.

### What agents do with metrics

- Draft key results from an objective and flag output dressed as outcome.
- Find existing data for baselines and run the queries.
- Build dashboards from the specs and run the weekly check-in automatically.
- Detect anomalies and guardrail breaches, and alert the KR owner.
- Suggest leading indicators from past cycles. These are correlations to test, not proof of cause.

People set the targets, accept the baselines, and decide what a missed key result means.

### Measuring the lifecycle itself

The framework has key results of its own, reviewed each quarter:

| Metric | What it shows |
| --- | --- |
| Cycle time per build loop | How fast an idea becomes a measured outcome |
| Gate first-pass rate | Whether gate criteria are understood and met up front |
| Share of REQs fully traced | Health of the traceability spine |
| Forecast accuracy | Planned versus actual gate dates |
| Key-result hit rate | Whether targets are realistic and work moves outcomes |
| Agent override rate, eval pass rate, cost per task | Whether each agent has earned its autonomy level |

## Artifact templates

Six artifacts carry a project from G0 to closeout. Each has a fixed shape so any reader, or agent, knows where to look.

### 1. Implementation roadmap (doc)

The master plan, written at stages 4 to 7 and re-baselined at each gate. Sections in this order:

1. **Executive summary.** Outcome, key dates, total effort, top risk and the decision needed, in five lines.
2. **Objectives and KPIs.** OBJ-n with measure, baseline and target.
3. **Requirements and scope.** REQ-n, each tied to an OBJ; in scope, out of scope.
4. **Work breakdown.** WBS by area, effort in person-weeks with a ± range, owner.
5. **Phases and gates.** A drawn roadmap: phases as bands, gates as diamonds with their criteria.
6. **Schedule and critical path.** A drawn timeline; the chain that sets the end date called out.
7. **Traceability matrix.** A row per REQ: OBJ, WBS, VER, gate, status.
8. **RACI.** Roles across the work areas and gates.
9. **RAID log.** Risks, assumptions, issues, dependencies, with owner, trigger, response.
10. **Quality plan.** Test and eval strategy, acceptance criteria, definition of done.
11. **Governance.** Cadence, decision rights, change control, escalation path.
12. **Current baseline.** What already exists, verified or not.

### 2. Stakeholder deck (slides)

About 14 slides in five sections. Every slide title is a full-sentence claim, every number comes from the roadmap, and every slide has speaker notes.

| Section | Slides |
| --- | --- |
| The plan in brief | Cover; summary with key dates, effort and outcome; where we are today |
| What we're building | Objectives with KPIs; scope in and out |
| How we deliver | Phases and gates; effort by work area; critical path |
| How we stay in control | Traceability from objectives to gates; gate criteria; top risks; governance |
| Success and decisions | KPI targets; the decisions needed, with dates and owners |

### 3. Gate review

One page per gate, filled before the meeting:

- [ ] Exit criteria listed, each with evidence linked or a gap stated
- [ ] Traceability check passed for the scope this gate accepts
- [ ] Top risks reviewed, with any risk acceptance named
- [ ] Plan for the next phase re-estimated, with assumptions labelled
- [ ] Decision recorded: go, go with conditions, or stop, with the decider's name

### 4. Weekly status

Five lines, same order every week: overall status (on track, at risk, off track) with one reason; progress against milestones; KPIs or burn-up versus plan; top three risks or issues with owner and next step; decisions needed and by when.

### 5. RAID log

One table: ID, type (risk, assumption, issue, dependency), description, linked IDs, owner, likelihood and impact, trigger, response, status, review date.

### 6. RACI

One table: a row per work area or gate, a column per role (sponsor, product, engineering, design, QA, data and AI, legal and compliance, operations, program lead). Exactly one A per row.

## How AI changes program management

AI moves the program lead's job from coordinating and reporting to designing the system: which agents do what, with what autonomy, checked by which evals, and where humans decide. The stages and gates stay. What changes is who does the work inside them and how fast the loop turns.

### Three horizons

These are directions of travel, not dates. Teams will sit at different horizons for different stages.

| Horizon | AI's role | Program lead's role |
| --- | --- | --- |
| **1. Assistant** (most teams today) | Drafts documents, summarises meetings and threads, writes status reports, suggests risks | Writes prompts, edits drafts, still runs every process by hand |
| **2. Agents per stage** | Agents with tool access run defined tasks: triage intake, score the backlog, keep the traceability matrix, generate tests and evals, watch delivery signals, draft gate packs | Defines each agent's scope and checks, reviews outputs, runs the gates |
| **3. Agentic lifecycle** | Agents run whole build loops inside guardrails, from prototype to shadow mode, and hand over at each gate with evidence | Sets objectives and guardrails, owns decision rights, handles exceptions, steers the portfolio |

### Autonomy levels

Give every agent an explicit level, written in its charter. Raise a level only after its evals hold up over time.

| Level | Name | What the agent does | Human role |
| --- | --- | --- | --- |
| L0 | Manual | Nothing | Does the work |
| L1 | Assist | Drafts and suggests | Does the work, using the drafts |
| L2 | Delegate with review | Does the task end to end | Approves each output before it is used |
| L3 | Supervised autonomy | Acts within a written policy and logs every action | Samples outputs, reviews exceptions, approves gates |
| L4 | Exceptions only | Runs the loop, escalates only when a rule fires | Sets the rules, audits periodically |

Gate decisions, risk acceptance, spend and anything touching people's jobs, safety or legal exposure stay at L2 or below.

### Each stage, today and agentic

| # | Stage | AI today (horizon 1) | Agentic (horizons 2 and 3) | Stays human |
| --- | --- | --- | --- | --- |
| 1 | Idea | Writes the intake brief from a chat or ticket | Mines support tickets, reviews, sales calls and usage data to raise ideas with evidence | Which problems matter |
| 2 | Scope | Drafts problem statement and open questions | Interviews stakeholders asynchronously, finds conflicts and duplicates across the portfolio | Accepting the scope |
| 3 | Prioritization | Scores items against a rubric | Keeps scores live as data changes; simulates trade-offs across teams and capacity | The ranking and the funding |
| 4 | Discover and design | Summarises research; drafts requirements and architecture options | Builds clickable prototypes and test users; writes acceptance criteria and evals with the requirements | Design taste and the architecture call |
| 5 | Milestones | Proposes milestones from objectives | Ties every milestone to a measurable signal it can watch | Commitments to stakeholders |
| 6 | Work breakdown | Drafts WBS, estimates and the matrix | Estimates from the team's own history; keeps the matrix complete and flags orphans | Accepting the baseline |
| 7 | Initiation | Drafts charter, RACI and RAID | Sets up boards, repos, dashboards and agent charters from the plan | Team, roles and sign-off |
| 8 | Execution | Writes code, tests and docs with engineers | Coding agents build increments; eval agents hill-climb quality; shadow mode in production | Code review, merge and quality bar |
| 9 | Monitoring and control | Writes status from updates | Reads repos, tickets, CI and calendars directly; predicts slips weeks ahead; drafts change requests | Escalations and trade-offs |
| 10 | Go-live and rollout | Drafts runbooks and release notes | Runs staged rollout, watches metrics, rolls back on rule | Go or no-go |
| 11 | Maintenance | Summarises incidents | Triages and fixes routine incidents; watches model and eval drift | Priorities and anything customer-facing |
| 12 | Closeout | Drafts the retro and KPI report | Measures KPIs automatically; feeds lessons into the next intake | What the organisation learns |

### The program lead's new job

| From | To |
| --- | --- |
| Chasing updates and writing status | Designing signals that report themselves, and acting on them |
| Keeping the plan in spreadsheets | Owning the traceability spine that agents keep current |
| Running every meeting | Running gates and decisions; cutting meetings agents make unnecessary |
| Managing people's tasks | Managing a mixed team of people and agents: scope, autonomy, evals, cost |
| Reporting risk | Engineering risk out: guardrails, kill switches, shadow mode, staged rollout |
| Measuring output (tickets closed) | Measuring outcomes (KPIs moved) and cycle time per loop |

### Across the organisation

| Function | What changes |
| --- | --- |
| Product | Specs become living requirements with evals attached; discovery runs on prototypes in days |
| Engineering | Engineers direct coding agents and review their work; evals become part of the definition of done |
| Design | Generates and tests many options fast; owns the taste and the system |
| QA | Moves from writing tests to designing eval suites and red-teaming |
| Data and AI | Owns models, evals, drift monitoring and agent cost |
| Legal, privacy, compliance | Reviews agent charters and data access up front; audits agent logs |
| Finance | Tracks AI compute as a cost line next to people; funds outcomes per loop |
| Support and operations | Agents handle routine cases; humans handle exceptions and feed ideas back to stage 1 |

### New artifacts and risks to add

- **Agent charter**, one per agent: purpose, tools and data it can touch, autonomy level, owner, evals it must pass, cost budget and kill switch.
- **Eval suite as acceptance criteria**: VER items for AI parts are evals with thresholds, run on every change.
- **New RAID categories**: wrong but confident output, data leakage, model or eval drift, runaway cost, unclear accountability.
- **Audit trail**: every agent action is logged and traceable to an ID in the spine.

## Worked example: Undertone

Undertone, an on-device voice, video and text journaling app, went from idea to a working prototype, a traceable roadmap and a stakeholder deck in one Claude session. It shows the lifecycle at small scale.

| Stage | What happened | Output |
| --- | --- | --- |
| 1 to 2 Idea and scope | A one-paragraph idea refined into six objectives | OBJ-1 to OBJ-6 |
| 4 Discover and design | Prototype built first, then compared with Apple Journal to sharpen the value case | 25 requirements, 13 already prototyped |
| 8 Execution (early loops) | Four build loops: core app, Health and Journaling Suggestions, Life balance, Siri | 44 automated tests passing; simulator checks for each loop |
| 5 to 7 Plan | Roadmap with WBS, gates, critical path, RACI, RAID | 28 work packages, 283 person-weeks, gates G0 to G4 |
| Communication | Deck generated from the roadmap, numbers taken straight from it | 14 slides in five sections, with speaker notes |

**Lessons built into this playbook**

- **Assumptions must be visible in the artifact itself.** A reviewer asked who decided the roadmap dates and on what basis. They were planning assumptions, but the doc did not say so plainly. This became principle 3.
- **Run the traceability check, don't trust it.** A cross-check of the matrix found a work package that served a requirement but did not list it. This became the matrix rules.
- **Leave a placeholder rather than invent a number.** The roadmap had effort but no cost, so the deck shows "[budget $__]" for the sponsor to fill.
- **Look at the output before calling it done.** A visual pass on the deck found half-empty slides and labels that wrapped. Each was fixed before handover.
- **Say what was not verified.** Voice, camera and on-device AI could not be tested in the simulator; every report said so. This became principle 4.
