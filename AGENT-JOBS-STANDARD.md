# The agent jobs standard

One rule for every project that hands work to an AI agent, written once so that
each one follows the same thing.

> **No long or unattended job on a shared allowance without a stated cost, a
> limit that stops it, and someone who looks.**

An allowance (a weekly or monthly plan, credits, a transfer quota) is shared by
every project that uses the account. In December 2026 one drawing program ran
three agents at once with no limit and used most of a week's allowance in one
day. Every other project then had to wait for the next week.

## Before it starts

1. **Say what it will cost**, as a share of the allowance, and for how much
   work: "36 drawings take about two thirds of a week". If nobody knows, run one
   small round, measure it, and stop there.
2. **Get the owner's yes** when the whole job needs more than a tenth of the
   allowance.
3. **Choose the cheapest way that is good enough:** one agent before several,
   the lowest effort that passes review, and short runs. A long run sends
   everything it has read again at every step.

## While it runs

4. **It has a limit of its own**, below the shared one, so that the other
   projects keep their part. Reaching it stops the job. It does not wait for
   the allowance to come back and then go on.
5. **It starts agents only through the shared limiter** of the machine it runs
   on, never by calling the tool directly. Going around the limiter, or raising
   a limit, is the owner's decision.
6. **One agent at a time**, unless the owner has said a number.
7. **Someone looks after the first round** and compares the cost with what was
   said. If it is more than a quarter over, the job stops until the owner has
   seen the new figure.

## When a rule about limits changes

8. **Programs already running are part of the change.** Whoever adds or changes
   a limit lists what is running, and moves each one to the limit or stops it.
   A program that started before the limit does not know about it.

## What the limiter does

The shared limiter is one script that every job passes through. It holds a job
back when any of these is reached, all projects together:

| Limit | Default |
| --- | --- |
| Agents at once | 1 |
| Used in one hour | 6% of the week |
| Used in 24 hours | 20% of the week |
| Used in the week | 75%, so that the owner always has some left |

It reads the amount used from the tool's own records, holds the job when they
cannot be read, writes each start and each hold to a log, and lets no held job
block another that may go. A machine that runs agents puts it in front of the
command itself, so that a script that forgets it is held too.
