# Testing a review agent

An agent that says "nothing to report" is reassuring, and proves nothing. So I tested mine on bugs I already knew.

## The method

1. **Collect known bugs.** Find past changes that introduced a bug, fixed later by another change.
2. **Go back in time.** Give the agent the code exactly as it was that day, with nothing that came after.
3. **Say nothing.** The agent does not know that there is a bug.
4. **Compare.** Did it find the real bug, with the right cause?
5. **Improve the instructions, then test again** on the same cases, on **new ones**, and on a few changes with no known bug.

Step 5 is where it is easy to fool yourself. New cases tell you whether the agent got better, or whether you only taught it the answers.

## My results, 30 December 2026

| Cases | First instructions | Improved instructions |
|---|---|---|
| 11 known bugs, used to improve the instructions | 4 found, 1 partly | **7 found** |
| 5 new bugs, never used before | 2 found | **2 found** |
| 3 changes with no known bug | not tested | 2 with no important alert, 1 with an alert not settled yet |

**How I read it.** The improvement shows on the cases that inspired the new instructions, not on the new ones. So I cannot claim that the agent is better in general. It is one more filter, not a guarantee.

**Limits.** Small samples, one run per case, and cases chosen because the bug was proven. In 2 of the 7 cases found, the description of the change already hinted at the problem. An agent can answer differently on a second run.

## What it missed

- Things forgotten elsewhere in the code, far from the change.
- Timing problems specific to a framework.
- Problems you only see on a real screen.

That is why the review agent comes with blocking automatic tests and a person with a phone. They do not catch the same things.

## Do it yourself

Start with 5 bugs. Write down the score you expect before you start, then compare.
