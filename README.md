# onefold

**Marketing doesn't move at the speed of writing. It moves at the speed of handoffs.**

onefold is an agentic marketing org: 16 AI specialists across brand, product marketing, growth and operations,
one coordinator that routes work between them, and people who approve every step that matters. Work moves left to
right, AI specialist to AI specialist, and stops where a human review and approval is needed.

![Work moving between AI specialists, stopping where a person reviews and approves](docs/media/handoffs.gif)

I'm a marketer, not an engineer. I built this with [Claude Code](https://claude.com/claude-code) to understand what
agentic marketing looks like beyond the demos. The screenshots show a fictional company, Orbitrace.

> **The code is private.** This page is a showcase. I'm happy to walk through it or share access on request.

## What's in it

| | |
|---|---|
| ![The team: people and AI specialists by department](docs/media/team.png) | **A team, not a writing tool.** Every specialist owns one area of marketing and has a person accountable for it. People sit above the specialists they own. |
| ![A plan drafted from a goal](docs/media/plan.png) | **Start with the goal.** Say what you want to achieve; the coordinator drafts initiatives, owners and targets, and a manager approves before anything starts. |
| ![An approval with asset, audience, channel and budget](docs/media/approval.png) | **Approval is the product.** Every decision names the exact asset, audience, channel, budget and approver. Nothing goes out without one. |
| ![Quarterly OKRs as a slide](docs/media/okr-slide.png) | **OKRs people can own.** An OKR planning agent drafts one slide per objective, sized to the person's role and level. |
| ![Impact: brief to launch-ready, review rounds, approval wait](docs/media/impact.png) | **Measure the flow, not the output.** Days from brief to launch-ready, review rounds and approval wait, against the team's own starting point. |

## How it works

- **16 AI specialists in four departments** (Corporate, Product, Growth, Operations), each with one area of
  ownership, a person accountable for it, and a written definition of done.
- **One coordinator** routes every handoff. Specialists never call each other directly, so every step is visible.
- **Five playbooks:** product launch, integrated campaign, event, competitive response and customer story.
- **Approved knowledge:** product claims, personas, competitors and voice, each with an owner, a version and
  sources. Agents can only propose changes; people approve them.
- **Delivery gates:** independent quality review, then a recorded human approval, then execution of exactly what
  was approved. Paid spend is never pre-authorized.
- **A console for the people in the loop:** plan, inbox, initiatives, outcomes, impact, team, knowledge and an
  audit log, with role-based access for admins, managers and team members.

## What I learned building it

1. **Writing is the easy part; coordination is the hard part.** The value is in the handoffs, not the drafts.
2. **Approval is the product.** That's what lets a marketing leader trust AI with real work.
3. **Agents are only as good as the facts they're allowed to use.** Approved knowledge with an owner and a version
   beats a clever prompt.
4. **Measure how the work flows, not how much you produce.**

Built with Claude Code. Next.js, React and Tailwind for the console.
