# Cost Spike to Model Routing Redesign

Diagnose sudden AI cost increases and redesign routing to recover margin without degrading quality.

## When to use
Model/API cost per task rises quickly, budget forecasts break, or margins degrade after adoption growth.

## Tools needed
- Usage telemetry (tokens, requests, feature path)
- Billing exports (provider-level)
- Claude Code or Codex (routing refactor)
- Eval suite (quality regression checks)

## Step-by-step workflow

1. **Isolate spike window.**
   - Compare baseline vs spike period by endpoint, segment, and model.

2. **Find cost drivers.**
   - Split by: input tokens, output tokens, retries, fallback frequency, long-tail prompts.

3. **Map quality-critical vs low-criticality paths.**
   - Identify where premium models are truly needed vs where cheaper models are sufficient.

4. **Design tiered routing policy.**
   - Example: simple tasks → cheaper model, complex/high-risk tasks → premium model.

5. **Add dynamic escalation rules.**
   - Escalate only on low confidence, failure signals, or high-value user segments.

6. **Simulate expected savings.**
   - Estimate new blended cost per successful task.

7. **Validate quality with eval suite.**
   - No rollout unless pass rates stay above defined threshold.

8. **Roll out gradually with kill switch.**
   - Start with 10% traffic. Monitor quality + cost deltas. Then ramp.

## PM artifacts produced
- Cost spike root-cause brief
- Routing policy spec
- Savings forecast + risk log
- Post-rollout dashboard definition

## Common failure modes + how to catch them
- **Over-optimization harms quality** — catch with mandatory pre/post eval comparison before and after rollout.
- **Routing logic too complex to maintain** — catch by limiting to 2–3 tiers initially.
- **Savings claims not realized** — catch with daily blended cost + success-rate tracking.

## Time estimate
- 2–3 hours: diagnosis
- 3–5 hours: routing design + implementation
- 2–4 hours: eval + staged rollout

**Total: ~1–2 days**
