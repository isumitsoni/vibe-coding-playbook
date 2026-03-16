# Feedback to Fixes in 1 Day (Codex + Triage Template)

Convert raw user feedback into a ranked, shippable one-day fix batch.

## When to use
After early user testing, beta usage, or launch week when feedback volume is high and prioritization is unclear.

## Tools needed
- OpenAI Codex (issue clustering + fix-plan drafting)
- GitHub Issues/Projects
- Product analytics snapshot
- Support/feedback exports (tickets, calls, comments)

## Step-by-step workflow

1. **Collect all feedback into one CSV/markdown dump.**
   - Fields: source, user segment, issue text, severity hint, date.

2. **Normalize language.**
   - Use Codex to deduplicate repeated complaints and map to canonical issue labels.

3. **Run PM triage scoring.**
   - Score each cluster on: user pain, frequency, revenue risk, implementation effort.

4. **Separate 1-day fix candidates from deeper work.**
   - Bucket: `Ship Today`, `Scope for Sprint`, `Not Now`.

5. **Generate implementation-ready issue packets.**
   - For each `Ship Today` item, produce: expected behavior, acceptance criteria, test notes.

6. **Assign owners and sequence.**
   - Put risky/high-visibility fixes first.

7. **Ship and verify.**
   - Re-test original user paths and confirm closure with real examples.

8. **Publish a feedback-closure update.**
   - Share what was fixed, what is next, and what was intentionally deferred.

## PM artifacts produced
- Ranked feedback board
- One-day fix batch spec
- Acceptance criteria per fix
- Stakeholder update note

## Common failure modes + how to catch them
- **Loudest user bias** — catch with frequency + segment-weighted scoring, not just recency.
- **Too many partial fixes** — catch by enforcing acceptance criteria before coding starts.
- **Fixes shipped without communication** — catch with mandatory closure update template.

## Time estimate
- 45 min: aggregation + clustering
- 45 min: scoring + packaging
- 3–5 hours: build + QA (depends on scope)
- 15 min: closure comms

**Total: one working day**
