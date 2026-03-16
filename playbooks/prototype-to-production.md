# Prototype to Production Hardening (Claude Code + promptfoo)

Move a working prototype into a controlled, release-ready product increment.

## When to use
Prototype value is validated and the team is preparing alpha/beta release with real users.

## Tools needed
- Claude Code (implementation hardening)
- promptfoo (eval gates + regression checks)
- CI pipeline
- Logging/monitoring stack
- Rollout control (feature flags)

## Step-by-step workflow

1. **Freeze prototype scope.**
   - Lock MVP behavior. Postpone non-critical UX polish.

2. **Define production requirements.**
   - Reliability target, latency budget, cost budget, security boundaries.

3. **Add observability baseline.**
   - Structured logs, request IDs, error categorization, usage counters.

4. **Build eval suite with promptfoo.**
   - Golden set, edge set, adversarial set. Define pass thresholds.

5. **Add guardrails and fallbacks.**
   - Input validation, low-confidence behavior, safe error responses.

6. **Strengthen test coverage.**
   - Critical path unit tests + integration tests + contract checks.

7. **Implement staged rollout.**
   - Alpha (internal), beta (limited users), GA (broader cohort) with explicit gates.

8. **Add rollback protocol.**
   - Trigger conditions, owner on-call, one-command rollback path.

9. **Run go/no-go review.**
   - Ship only if eval, reliability, and support readiness all pass.

## PM artifacts produced
- Production readiness checklist
- Eval report with pass/fail by stage
- Rollout + rollback plan
- Launch decision log

## Common failure modes + how to catch them
- **Prototype assumptions leaking into production** — catch with formal scope freeze + acceptance tests.
- **No release gate discipline** — catch with explicit alpha/beta/GA thresholds defined before build starts.
- **Cost blowup after rollout** — catch with per-request cost telemetry before beta expansion.

## Time estimate
- 1–2 days: requirements + instrumentation
- 1–2 days: eval + test build
- 1 day: rollout/rollback setup
- Ongoing: staged release monitoring

**Total: typically 3–5 working days for first hardening pass**
