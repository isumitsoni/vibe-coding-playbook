# Discovery to Prototype (v0 + Claude Code)

Turn a PM-ready problem statement into a clickable prototype in under 2 hours.

## When to use
Discovery is complete enough to define a first user flow, and you need a testable prototype before committing engineering capacity.

## Tools needed
- v0.dev (UI generation)
- Claude Code (repo setup, wiring, cleanup)
- GitHub repo (new or existing sandbox repo)
- Product context doc (problem statement + target user + core flow)

## Step-by-step workflow

1. **Create a 1-page input brief.**
   - Include: user, top pain, one primary workflow, one success metric, out-of-scope.

2. **Generate first UI in v0.**
   - Prompt format: "Build a [web/mobile] UI for [user] to complete [workflow] in under [time]. Include states: empty/loading/success/error."

3. **Export code from v0 into a sandbox branch.**

4. **Open repo with Claude Code and run a cleanup pass.**
   - Ask Claude Code to: normalize file structure, remove dead code, and add stub data models.

5. **Add minimal interaction wiring.**
   - Connect primary CTA path end-to-end using mock data.
   - Add visible validation and failure states.

6. **Run rapid UX pass.**
   - Check: readable copy, form defaults, error clarity, mobile responsiveness.

7. **Create founder/PM review package.**
   - 5 screenshots + 90-second loom + one-page assumptions list.

8. **Log prototype decisions.**
   - Record what is validated, what is still assumption, and what must be tested next.

## PM artifacts produced
- Prototype URL or local demo build
- Prototype assumptions log
- UX state checklist (empty/loading/success/error)
- Next-test plan (3 user test questions)

## Common failure modes + how to catch them
- **Flow looks good but can't be tested** — catch by requiring one fully clickable primary path before calling it done.
- **UI overbuild in first pass** — catch with a hard 90-minute build timer and explicit out-of-scope list.
- **Stakeholders treat prototype as production-ready** — catch by watermarking "prototype" and attaching assumptions doc.

## Time estimate
- 20 min: brief + constraints
- 45 min: v0 generation and iteration
- 35 min: Claude Code cleanup + wiring
- 20 min: review package

**Total: ~2 hours**
