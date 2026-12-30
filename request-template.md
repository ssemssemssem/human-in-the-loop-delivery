# Request template

A vague request costs more with an agent than with a colleague. A colleague comes and asks. An agent often fills the gaps on its own, and does it well enough to be believed.

## The template

```markdown
Title: [Priority] - [BUG if relevant] - [short action]

Problem:
What the user sees, on which screen, on which system.
Why it matters. Facts only: no guess about the cause.

Solution:
What the user should see instead.
Exact wording if a text changes, in every language.
What must not change.

Out of scope:
What the agent may notice but must not touch.
```

## A fictional example

```markdown
P2 - BUG - The weekly goal shows 4 out of 3

Problem:
On the home screen, on iOS and Android, a user who does one session more than
planned sees "4 out of 3 sessions". It looks like a mistake and makes the
progress ring overflow.

Solution:
Show "3 out of 3 sessions" and a second line: "1 extra session".
The extra session stays in the history.
The way sessions are counted does not change.

Out of scope:
The design of the ring. The statistics page.
```

## Before writing any code, the agent answers 4 questions

1. Does the problem still exist? Give the file and the line.
2. Is what the request says true? If the code says otherwise, say so.
3. Is somebody else already changing the same files?
4. What will not be done, and why?

If the problem is already fixed, or if the request is wrong, the agent stops and explains. **I count that as a success.** It costs a few minutes, instead of a change nobody needed.

## When the change is ready, the description says

- what was broken, in words a non-developer understands
- the cause
- a "before / now" table, one line per visible change
- the real test results, before and after
- what was seen but not fixed
- if a person must check on a device: 6 steps at most, saying what to do and what to see
