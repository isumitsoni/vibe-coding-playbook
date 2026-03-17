# Debugging to Root Cause

When Claude-generated code breaks, diagnose and fix it without spinning in circles or accepting patches you do not understand.

## When to use

- Claude-generated code throws an error in local development or production
- A feature worked and then stopped working after recent changes
- You have a vague "it's not working" report with no clear trace
- You accepted a Claude fix and it introduced a new bug
- You are stuck in a loop where each patch creates a new problem

## Tools needed

- Claude Code (primary)
- Browser devtools or terminal for error output
- Full error logs (not just the last line)
- `git diff` to scope recent changes
- The specific file or function where the failure occurs

## Step-by-step workflow

1. **Before asking Claude anything, reproduce the error yourself in isolation.**
   Confirm you can trigger it consistently. If it is intermittent, document the exact conditions: which input, which state, which environment. Debugging a ghost is slower than debugging a confirmed error.

2. **Capture the full error trace, not just the last line.**
   The last line of a stack trace is usually the symptom, not the cause. Copy the full trace including the originating call, any middleware layers, and the line numbers. If the error is in the browser, capture the full console output including network failures.

3. **Use `git diff` to scope what changed since it last worked.**
   Run `git diff` or `git log` to identify the files modified most recently. This gives you a candidate set of root causes before you involve Claude. If you cannot reproduce the error in isolation from the diff, that is useful signal too.

4. **Give Claude the minimum reproducible context: error trace + relevant file + what you expected versus what happened.**
   Do not paste the entire codebase. Give Claude: the error trace, the specific file or function implicated, the input that triggers the error, and what the correct behavior should be. More context creates noise that pulls Claude toward pattern-matching instead of diagnosis.

5. **Ask for diagnosis first, not a fix.**
   Prompt: "What are 3 possible causes of this error given the trace and code?" Ask Claude to reason through the causes before offering a solution. This prevents the reflex patch that looks right but addresses the symptom.

6. **Pick the most likely cause and ask Claude to explain how to verify it.**
   Prompt: "If the cause is [X], how would I verify that without modifying the code yet?" Claude should tell you what to log, what to inspect, or what to test in isolation. If it cannot tell you how to verify the cause, the diagnosis is incomplete.

7. **Verify the root cause yourself before asking for a fix.**
   Add the log statement, check the variable, or run the isolated test. Confirm that the cause is real. If the verification does not confirm it, go back to step 5 with the new data. Do not skip this step under time pressure.

8. **Review the proposed fix before applying it. Can you explain what it does?**
   Ask Claude to explain the fix in plain language before you apply it. If you cannot restate the explanation in your own words, the fix is going into code you do not own. That is how silent new bugs get introduced.

9. **Test the fix in isolation first, then in the full flow.**
   Apply the fix to the specific function or component. Confirm the original error is gone. Then run the full user flow to check that nothing adjacent broke. If you have tests, run them now.

10. **Write a one-line note on what caused the bug and how you fixed it.**
    This takes 30 seconds. It gives you a searchable record, helps you recognize the same pattern next time, and closes the diagnostic loop. Add it as a comment in the relevant file or in a debugging log.

## PM artifacts produced

- Documented root cause (what actually broke and why)
- Fix summary (what changed and the reasoning)
- One-line prevention note (what to watch for or enforce going forward)

## Common failure modes

- **Giving Claude too much context:** Claude pattern-matches to the most common version of the error instead of diagnosing your specific case. Give less, not more.
- **Accepting a patch without understanding it:** The patch clears the error. A new, quieter bug is introduced. You do not notice until later.
- **Skipping reproduction:** You are debugging a cached state or an intermittent condition. The fix works in one environment and not another.
- **Asking for a fix before confirming the root cause:** You patch the symptom. The cause resurfaces in a different place a week later.
- **Using the wrong error line:** The last line in the trace is where the code died, not where it went wrong. Reading the full trace is not optional.

## Time estimate

- **Simple bugs** (clear trace, known file, single function): 15 minutes
- **Production failures with unclear or multi-layer traces**: 45-90 minutes
- **Intermittent or environment-specific bugs**: variable — establish reproduction first before estimating
