# Review guide for an AI review agent

A short brief for an agent that reviews changes written by another agent. Adapt the first section to your product: it is the one that matters most.

## 1. What failure looks like here

Do not ask for "a good review". List what would really hurt your users, in order of cost. For an app where people record their progress:

1. A user loses something they earned, or sees a number that is not true.
2. Data is lost, overwritten or attached to the wrong person.
3. Somebody who paid is locked out.
4. The app closes or gets stuck on a path every new user takes.

## 2. Four searches for every change

A diff shows what changed, not what was forgotten.

1. **Every list that should know the new thing.** When a change adds a type of data, find a similar type that already exists, then open every place that lists, copies, deletes, restores or counts it. A place that misses the new one is a finding.
2. **Every place that decides the same thing.** When a rule changes, look for the other places that apply it. One of them will still use the old rule.
3. **Timing.** Look for code that assumes an order: a value read back too early, an effect that can run twice, a slow answer that arrives after the user has moved on.
4. **Traps already written down.** Search the project's own notes and tests for the component being used. The team may have been caught by it before.

## 3. How to write a finding

- The file and the line.
- The exact situation that breaks it.
- What the user sees.
- The fix, in one sentence.

If one of the first three is missing, it is a guess: drop it. Before publishing, the agent tries to prove its own finding wrong.

## 4. Labels

| Label | Meaning |
|---|---|
| Important | A user can lose value, data or access, or the app can close |
| Minor | Worth fixing, nothing breaks. 3 at most |
| Already there | Real, but not caused by this change |

## 5. Limits

- The reviewer never edits the code and never approves.
- Its instructions come from the main branch, never from the change under review. Otherwise a change could rewrite its own reviewer.
- 3 runs at most per change. Two agents can keep each other busy forever.
- Style and naming are not findings.

## 6. Keep it short

When the reviewer misses the same thing twice, do not add a paragraph. Write an automatic test.
