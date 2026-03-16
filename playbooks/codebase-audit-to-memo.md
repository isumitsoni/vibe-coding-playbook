# Codebase Audit to PM Decision Memo (Gemini CLI)

Turn a large codebase scan into a decision-quality memo for roadmap and risk calls.

## When to use
When inheriting a product, planning a major AI feature, or deciding between refactor vs new build.

## Tools needed
- Gemini CLI (large-context code scanning)
- Repo read access
- Architecture notes (if available)
- PM memo template

## Step-by-step workflow

1. **Define the audit question before scanning.**
   - Example: "Can we add AI summarization in 4 weeks without destabilizing existing search?"

2. **Scope directories to scan.**
   - Include: app entry points, API layer, data models, auth, logging, tests.

3. **Run Gemini CLI context pass.**
   - Ask for: dependency map, hotspots, coupling risks, missing tests, extension points.

4. **Validate critical findings manually.**
   - Spot-check the 5 highest-risk claims directly in code.

5. **Convert technical findings to product risks.**
   - Translate into: timeline risk, user-impact risk, and maintenance risk.

6. **Draft options.**
   - Option A: ship within current architecture.
   - Option B: isolate feature behind new service/module.
   - Option C: delay and harden prerequisites.

7. **Write PM decision memo.**
   - Include recommendation, tradeoffs, and a clear decision request.

8. **Review with engineering lead.**
   - Confirm feasibility and adjust risk confidence ratings.

## PM artifacts produced
- Audit summary (system map + risk list)
- Decision memo (options + recommendation)
- Pre-requisite backlog for chosen option

## Common failure modes + how to catch them
- **Treating AI scan output as final truth** — catch with mandatory spot-checks on high-risk findings.
- **Technical detail not connected to product decision** — catch by writing all impact in PM terms.
- **No explicit decision ask** — catch by ending memo with one concrete choice request and a deadline.

## Time estimate
- 30 min: question + scope definition
- 60 min: scan + spot-check
- 45 min: memo drafting
- 30 min: alignment review

**Total: ~2.5–3 hours**
