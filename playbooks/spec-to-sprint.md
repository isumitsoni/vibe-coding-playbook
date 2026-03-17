# Spec to Sprint

Turn a feature spec into sprint-ready tasks with acceptance criteria that an engineer or AI coding tool can act on without a follow-up meeting.

## When to use

- You have a feature spec (rough draft is fine) and need to break it into engineering tasks
- Sprint planning is in 24-48 hours and the backlog is not broken down to task level
- You need acceptance criteria that can be handed directly to an engineer or used as Claude Code prompts
- Tasks from a previous spec were too vague and engineers had to make product decisions they should not have had to make
- You are using an AI coding tool and need task-level precision for it to act reliably

## Tools needed

- Claude Code (primary)
- The feature spec document (rough is fine — user story level is enough to start)
- Any existing system architecture context or API documentation relevant to the feature
- The sprint planning template or backlog tool you use

## Step-by-step workflow

1. **Start with a single user story: "As a [user], I want [action] so that [outcome]."**
   Do not try to decompose the entire spec in one pass. Pick the core user story — the one that, if delivered, makes the feature usable. Everything else is scope around it. Write the story in this format before involving Claude.

2. **Ask Claude to decompose the story into engineering tasks.**
   Prompt: "Break this user story into engineering tasks. Each task should be completable in under half a day by one engineer. List them as action verbs." The half-day constraint forces the granularity you need. Tasks that take more than half a day are either multi-tasks or need a design decision you have not made yet.

3. **Review the task list. Flag anything too large or too small.**
   Too large: a task that requires multiple decisions or crosses multiple layers of the system. Decompose it further.
   Too small: a task that is really a sub-step of another task with no independent test. Merge it.
   This review is your job, not Claude's. Claude will produce a plausible list, but only you know the team's actual context.

4. **For each task, ask Claude to write acceptance criteria in Given/When/Then format.**
   Prompt: "Write acceptance criteria for this task: Given [context], When [action], Then [expected outcome]." Behavior-based criteria are more durable than implementation-based criteria. "The API returns a 200 status with the correct user object" will survive a refactor. "The function uses a fetch call" will not.

5. **Add a "what this is NOT" constraint for any task that risks scope creep.**
   If the task description could be read to include something you are explicitly not building in this sprint, say so. Example: "This task covers read-only display of the data. It does not include edit functionality." This prevents an engineer from building the next feature under the assumption you wanted it.

6. **Map dependencies: which tasks must be completed before others can start?**
   Prompt: "Given this task list, which tasks block other tasks? List them as: [Task A] must be done before [Task B]." Review the dependency map and reorder the task list so the sprint starts on unblocked work. If a dependency is on another team, flag it now.

7. **Add one check per task: how will you know when the task is done?**
   The acceptance criteria should answer this. If you cannot derive a "done" check from the AC, the AC is under-specified. Add a specific, observable check for each task. "The component renders without errors" is not a done check. "The component renders the correct user name when the API returns a valid user object" is.

8. **Review for missing edge cases. Ask Claude: "What could break in this flow?"**
   Prompt: "Given this task and its acceptance criteria, what are 3 edge cases or failure scenarios that are not covered?" Review each one. Some are worth adding to the AC. Some are explicit non-goals. Some reveal a task you forgot entirely.

9. **Add edge cases as explicit acceptance criteria, not new tasks.**
   Unless an edge case is large enough to require its own design work, it belongs as an additional AC on the existing task. Adding tasks late fragments the sprint and creates a misleading velocity picture. An AC is the right place for "and what happens when the user input is empty."

10. **Final check: can an engineer pick up any of these tasks without asking you a question?**
    Read each task as if you are the engineer seeing it for the first time. If you would need to ask a clarifying question, the task is not ready. Common gaps: unclear input format, undefined error behavior, missing state description, no specified API contract. Fix these before handing off.

## PM artifacts produced

- Task list with acceptance criteria (ready for sprint backlog or Claude Code prompts)
- Dependency map (ordered start sequence for the sprint)
- Edge case log (what was considered and where each edge case landed)

## Common failure modes

- **Tasks too coarse:** engineers make scope decisions that belong to product. The spec loses fidelity in implementation.
- **ACs describe implementation, not behavior:** the criteria break when the code is refactored, even if the behavior is correct. This makes every refactor feel riskier than it is.
- **No "not in scope" constraints:** scope creep starts at task 1 when the boundaries are not explicit. Engineers optimize for completeness, not for sprint scope.
- **Missing dependencies:** the sprint starts in the wrong order. Task 3 is blocked by Task 6. The team hits the wall on day 2.
- **Edge cases as new tasks:** edge cases added as tasks late in the sprint inflate scope and create unclear priority. Add them as ACs on the existing task unless they are genuinely large.

## Time estimate

- **3-5 task feature:** 30 minutes
- **Full sprint scope (8-12 tasks across multiple stories):** 60-90 minutes
- **Complex features with cross-team dependencies:** 90-120 minutes including dependency review
