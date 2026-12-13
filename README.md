# Case File

**Live prototype:** https://pratikdusane.github.io/Case-File-Teradata-/

A design prototype of an AI partner that helps a data scientist find out why a live fraud model got worse, and decide what to do about it.

Precision fell from 91% to 83% over a weekend. Apart from the facts in the challenge brief, every number, time and name here is made up. Nothing is connected to a real bank or model, and the agent's replies are scripted.

![Case File home screen](screens/01-overview.png)

## Try it

Download `index.html` and open it in a browser. There is nothing to install.

1. Review the plan and choose where to look first.
2. Accept the cause, or question it ("Was it fine on Friday?").
3. Pick a fix, change it, or reject it and say why. A live change needs a second person.
4. Send the update and close the case once the recovery is proven.

## The problem

Today the data scientist checks four tools and asks an engineer. It takes half a day, and she is never sure she found the real cause.

## Process

**1. Framing.** Three assumptions to check with real users:

- The slow part is joining clues across tools.
- The data scientist decides, and a live change needs a second person.
- She has to act before all fraud results are in.

**2. Research plan.** Three hypotheses, each with a qualitative method, a quantitative method and a result that would prove it wrong. No user research has been run yet.

| Hypothesis | So the design |
| --- | --- |
| Gathering evidence takes most of the time | Reads every source at once |
| People act only on what they can check | Gives reasons in words, not a score |
| Most drops start in data, not the model | Checks inputs and jobs first |

**3. References.** Three patterns borrowed from monitoring products: a metric with a time window (Arize AX), a branching investigation (Datadog Bits) and one combined explanation (Dynatrace).

**4. Decisions.**

| Tried | Kept | Why |
| --- | --- | --- |
| A chat panel over the dashboard | A case the agent runs | A chat only answers questions |
| Pick signals, then ask why | The chain appears by itself | Picking added a step before any answer |
| Call the cause Confirmed | Inferred until a test | A matching time is not proof |
| Automatic fix | Approval first | A person is accountable |
| A confidence percentage | Words and reasons | A number suggests precision that is not there |

**5. Limits of the agent.** On its own it reads, tests on a safe copy and drafts. It asks before any change, message or closing. It cannot see server logs. It never names a cause from timing alone.

**6. Build.** One self-contained HTML file.

**7. AI use.** ChatGPT for scenarios and possible causes, Claude for design, screens and code. One miss: the list of possible causes said to check a late data job first, while the timeline beside it showed only the location problem. Both now come from one list.

## Screens

| Choose where to look | Accept the cause |
| --- | --- |
| ![Where to look](screens/02-where-to-look.png) | ![Accept the cause](screens/06-accept-the-cause.png) |

| Push back | Approve a fix |
| --- | --- |
| ![Maya pushes back](screens/07-maya-pushes-back.png) | ![Approve a fix](screens/08-approve-a-fix.png) |

![Recovery checked](screens/09-fix-verified.png)

The slides are in [deck/Case-File-deck.pdf](deck/Case-File-deck.pdf).

## Not done yet

- Testing with real users
- Data masking (planned, not built)
- Screen reader testing
