# Who decides what

An agent can prepare almost anything. The question to settle first is who approves, and on what evidence.

## The grid

| Level | Typical changes | Evidence required | Who approves |
|---|---|---|---|
| **Low** | Text, display, documentation | Automatic checks pass | The product owner |
| **Medium** | Data, calculation rules, anything a user has earned | Dedicated tests, a security review, a real trial on a device | The product owner, after the trial |
| **High** | Payment, sign-in, sensitive data | All of the above | A senior expert |
| **Never delegated** | Priorities, release to users, access rights, deleting production data | - | A person, always |

When in doubt between two levels, take the higher one.

## Four rules that make the grid work

1. **The author never approves its own work.** This applies to agents as well as people. The review agent is a separate one, with its own instructions.
2. **Every change states its level and the reason.** The person who approves should know why it came to them.
3. **An agent can raise the level, never lower it.** It declares what it touched, and automatic rules check the declaration.
4. **The queue has a limit.** When too many changes are waiting for approval, no new work starts automatically. Otherwise agents only move the bottleneck to the person who approves.

## Run it with your team, in 45 minutes

1. List 10 recent changes on cards (10 min).
2. In pairs, place each card on a level, without talking to the other pairs (10 min).
3. Compare. Discuss only the cards placed on different levels (15 min).
4. Write one sentence per disagreement: that is your first set of rules (10 min).

The cards you disagree on show which rules were never written down.

## Three questions before you delegate anything

- If the agent is wrong, who notices, and how fast?
- Can the change be undone in a few minutes?
- Which access rights does it really need? Start with read only.
