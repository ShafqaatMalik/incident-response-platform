# Incident Response Platform

## What this is

A production-oriented incident response system, live on Google Cloud Run
today. A FastAPI service takes in simulated incidents, and each one runs
through four Claude-driven agents — Triage, Investigation, Diagnosis,
Remediation — plus a non-AI Validator, ending at a mandatory human approval
gate. Three automated background jobs keep the system active — one of them
creating a simulated incident twice daily and running it through the full
pipeline — an 18-scenario evaluation harness grades the agents against
live models on demand, and a React dashboard, hosted on Netlify, lets a
reviewer inspect and act on every incident in real time.

## Why this exists

This project demonstrates how to put AI agents inside a controlled,
auditable system, rather than letting agents talk to each other for its own
sake. The service, database, model calls, budget limits and approval flow
are real. The incidents and the evidence the agents investigate are
simulated (see [What is simulated](#what-is-simulated)). Four things
matter most:

- **Safe, structured integration.** Every agent call returns a
  Pydantic-validated output, never a raw string consumed downstream. The
  incident lifecycle is a fixed state machine, not free-form agent chat —
  no transition happens without an explicit, logged step, and every
  proposed action waits for a human decision.
- **Cost-aware operation.** A budget circuit breaker halts new AI calls
  once daily spend hits $2.00. Per-incident cost is tracked to the
  fraction of a cent — $0.038 on average across the evaluation set, not
  estimated after the fact.
- **Evaluated, not just deployed.** An 18-scenario dataset runs against
  live models on demand, graded by both deterministic rule checks and an
  LLM judge, on a two-phase trust model where every judge verdict carries
  its own reasoning for review before it's trusted unattended.
- **Continuously exercised.** A background job creates a simulated
  incident twice a day and runs it through the same pipeline, model calls
  and safety checks as any other incident, giving an ongoing record of how
  the deployed system behaves.

The focus is the control layer: the validation, cost limits, evaluation and
human oversight that AI agents need before anyone could connect them to
production infrastructure.

## What is simulated

| Part | Status |
|---|---|
| FastAPI service, Postgres database, scheduled jobs, dashboard | Real and deployed |
| Claude calls, token costs, budget limits, state machine, approval flow | Real |
| Incidents | Simulated: failure injection creates an incident record describing a failure; it does not break a running service |
| Logs, metrics and deployment history | Simulated: chosen from a fixed set in [`app/tools/fake_data.py`](app/tools/fake_data.py) by matching keywords in the incident description |
| Carrying out an approved fix | Not built: the workflow ends when a person approves or rejects the proposal |

Real infrastructure telemetry was out of scope, so the evaluation shows how
well the agents reason over the evidence they are given, not whether they
can discover a hidden root cause on their own. Production use would need
real logging, metrics and deployment integrations in place of the three
evidence tools in `app/tools/`.

## Architecture

- **[Incident lifecycle](docs/architecture-pipeline.md)** — how an
  incident moves through the four agents, the Validator, and the human
  approval gate.
- **[Live infrastructure](docs/architecture-infra.md)** — the deployed
  Cloud Run/Supabase/Netlify topology, including the three background
  jobs and their schedules.

## What's actually live

- **Dashboard:** [irp-dashboard.netlify.app](https://irp-dashboard.netlify.app)
  — view incidents, inspect every stage's evidence, approve or reject.
- **Backend:** a real FastAPI service on Google Cloud Run, backed by a
  real Supabase Postgres database — not a local or in-memory stand-in.
- **Three automated background jobs**, each a Cloud Run Job on its own
  Cloud Scheduler trigger:
  - `irp-synthetic-traffic` — every 7 minutes, posts realistic traffic
    to keep the service genuinely active.
  - `irp-synthetic-cleanup` — daily at 03:17 UTC, deletes synthetic
    documents older than 3 days.
  - `irp-failure-injection-trigger` — twice daily (06:43 and 18:43 UTC),
    creates one simulated incident and runs it through the full pipeline
    automatically — the only one of the three jobs that touches the
    incident pipeline itself.
    
- **Evaluation, run on demand against live models:** 18 realistic
  incident scenarios with expected answers, 94.4% escalation correctness,
  100% on valid-action-type, evidence-present, and validator-not-bypassed rates,
  about $0.038 mean cost per incident.
- **Failure injection**, available on demand or via the automated
  trigger above: 5 categories — `dependency_timeout`,
  `elevated_error_rate`, `latency_spike`, `gradual_degradation`,
  `isolated_incident` — capped at 5 per day.
- **Two spending limits enforced automatically, not just documented:** a
  $2.00/day AI budget cap and a 5/day failure-injection cap, both backed
  by real database counters, both returning a `429` the moment they're
  hit.
- **Load-tested under real concurrency:** a one-time burst test fired 10
  failure-injected incidents simultaneously against the live service —
  all 10 completed successfully end to end, confirming rate limiting,
  the database, and the safety caps above hold under genuine concurrent
  load, not just sequential traffic.

## Tech stack

- **API:** FastAPI + Pydantic
- **Agents:** plain Anthropic Python SDK (`client.messages.parse()`) —
  one structured-output call per agent, no tool-use loop, no agent
  framework
- **Database:** Supabase (Postgres)
- **Deployment:** Docker + Google Cloud Run (one service, three
  background Jobs) + Cloud Scheduler
- **CI/CD:** GitHub Actions
- **Observability:** OpenTelemetry → Google Cloud Trace
- **Frontend:** React + TypeScript, hosted on Netlify

## How I found and fixed real bugs

The evaluation harness's job is to catch exactly this kind of failure —
and it did. Early runs showed nearly every Investigation stage telling
the same story, regardless of what actually triggered the incident: a
fabricated "v1.42.0 deployment reduced the connection pool" narrative,
whether or not a deployment was involved at all.

The root cause was in the tool layer, not the agent: `get_recent_logs`,
`get_deployment_history`, and `get_service_metrics` returned fixed,
hardcoded content no matter what evidence the incident actually
described. The fix replaced all three with one shared `select_scenario()`
function, so the simulated evidence agrees across tools and with the incident's
trigger text by construction, instead of drifting independently.

The result is measured, not assumed: hallucinations flagged by the LLM
judge dropped from 10 of 18 scenarios to 2 of 18, across two real
evaluation runs using the same judge model — a direct, before-and-after
result from the harness doing its job.

A later evaluation round showed three scenarios graded incorrect on
remediation. Reading the reports showed two were test-data problems, not
agent problems: the fake evidence for a harmless deadlock described a full
disk, and a deploy-related latency scenario was handed an unrelated stalled
rollout, so the agent correctly refused to roll back something it couldn't
see. The third was a real agent weakness: the prompt listed the six actions
by name only, so for a full-disk incident the agent stretched `scale_up` to
mean "expand the volume" and bundled data-moving steps into it. Fixing the
two fixtures and defining each action in the prompt brought incorrect
remediation verdicts from 3 of 18 to 1 of 18. Part of that gain comes from
correcting the test data, not from the agents improving.

Separately, the Triage prompt had no criteria for choosing a severity, so the
same trigger could land on different levels across runs. Adding a four-level
rubric made all five failure-injection categories return a consistent
severity across 25 repeated runs.

A separate, quieter gap surfaced later: the evaluation harness's GitHub
Actions workflow had a nightly cron schedule that ran unmonitored since
deployment, consuming a meaningful share of the monthly Anthropic budget
before being caught. The app's own $2/day budget circuit breaker only
tracks spend inside its own request path — it has no visibility into a
CI/CD job calling the same account directly. Fixed by disabling the
schedule and running evaluations on demand instead; the broader lesson
was that every independent source of spend against a shared account
needs its own deliberate attention, not an assumption that one guardrail
covers everything.

## Safety design

- **A fixed six-action list**, each with a risk level decided in code,
  never by the model: `restart_service` (medium), `rollback_deployment`
  (high), `scale_up` (low), `disable_traffic` (high), `no_action_needed`
  (low), `manual_investigation_required` (none).
- **A rule-based Validator** sits between the Remediation agent's
  proposal and human approval — a fixed set of code checks
  (evidence-supported, permitted, structurally valid), not another model
  call.
- **A mandatory human approval gate.** Every incident that reaches a
  proposed action stops at `AWAITING_APPROVAL` until a person explicitly
  approves or rejects it, with a required reason for rejection. Real
  execution of an approved action was never built — the system's
  terminal states are `APPROVED`, `REJECTED`, or `ESCALATED`, nothing
  further.
- **A budget circuit breaker.** Daily AI spend is tracked per call; once
  it crosses $2.00, new agent calls are blocked until the next day.
