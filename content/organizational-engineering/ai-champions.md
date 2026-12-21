---
title: "AI Champions"
tags:
  - ai-engineering
  - organizational-adoption
  - ai-champions
last_verified: "2026-12-10"
---

# AI Champions

[Learning roadmap](../../ROADMAP.md)

An **AI champion** is a person inside a team or organization who helps colleagues turn individual experience with AI into shared engineering practices they can use, verify, and improve. This matters when an engineer learns how to get a good change out of Codex or Claude Code, but the workflow lives in a personal prompt, a local skill, or habits that nobody else can reproduce.

Imagine eight engineers working across a Symfony API, a Nuxt application, an SDK, and a shared component library. Everyone has access to a coding agent. One engineer uses specifications and independent review, another uses the agent for tests, and a third stopped after repeated bad diffs. Someone has figured out how to steer the agent toward existing components, but reviewers still keep finding duplicated components in teammates' PRs. The team has adopted the tools in the sense that people have access to them. It has yet to adopt a shared practice for this kind of change.

A champion can take that recurring review problem, try a small change to the workflow with colleagues, and help maintain the result if others can use it successfully. If the experiment adds more friction than it removes, the champion can report that too.

## How the role works

The champion connects two feedback loops. Within the team, they notice recurring friction, pair with colleagues on real work, and turn useful findings into examples, repo guidance, or checks. Across the organization, they surface barriers that the team cannot fix locally, such as unclear tool policy or a missing platform capability. The people who own those decisions can respond, and the champion brings the answer back into the team's day-to-day workflow.

The underlying idea predates generative AI. Howell and Higgins studied people who championed technological innovations in 1990. Their interview research describes how champions influence others inside organizations. Microsoft’s guidance for a different product domain, Power Platform, gives a practical example of a formal program with peer mentoring, sponsorship, dedicated time, and two-way feedback. Titles and responsibilities vary across organizations. [Howell and Higgins, 1990](https://www.sciencedirect.com/science/article/abs/pii/1048984390900042) · [Microsoft Learn, Power Platform champion guidance](https://learn.microsoft.com/en-us/power-platform/guidance/adoption/champions)

| Role | Main responsibility |
| --- | --- |
| AI power user | Builds skill in their own work and may discover techniques worth sharing. |
| AI evangelist | Raises awareness and shows what tools can do. |
| AI champion | Helps peers test, adopt, and improve practices. Brings friction and evidence back to decision-makers. |
| AI platform engineer | Builds and maintains shared integrations, environments, and tooling. |
| Tech lead or code owner | Owns technical standards and decides what changes the team can accept. |
| Sponsor | Provides time, resources, and a path to decisions that span teams. |

One person can fill several of these roles. Make the authority explicit when that happens. A champion can propose a pilot and an update to repo guidance. The appropriate policy owner approves tools and data access, code owners approve changes to technical standards, and the PR author and reviewers apply the team's acceptance rules. Give the champion enough time and access to those decision-makers to make progress. When the role depends on after-hours work or every PR needs the champion's personal attention, the arrangement is hard to sustain.

## Example: Reusing shared Nuxt components

*Illustrative scenario. No experiment was run in this session.*

**Before.** A developer asks an agent to add an empty state to a Nuxt page. The agent creates a local component that duplicates one in the shared UI library and introduces a TypeScript type that the SDK already exports. The developer gets a working screen quickly. The reviewer has to explain the component and package boundaries again.

**With a champion.** The champion takes this pattern from review into a small pilot for feature-level UI changes. They pair with a teammate to see how the agent discovers shared code. If the export conventions are hard to find, they try a short repo instruction pointing to the exports, representative Storybook stories, and existing tests. The same guidance should be usable by the next developer without the champion in the room.

Here is an example of a task instruction to give Codex or Claude Code directly. It assumes the agent has approved access to the relevant project files.

> Before editing, look for a shared component and an SDK type that already cover this change. Check the public exports and the closest Storybook story or existing consumer. Tell me what you would reuse. If you think we need a new shared component or a change to the SDK contract, explain why and pause for a decision. For the agreed change, run the relevant existing checks and report what ran, what passed, and what you could not verify.

The agent can locate candidates, draft the diff, and run checks. The developer decides whether an existing component actually fits and whether to broaden the task. Reviewers verify the result using ordinary code review and CI. If the agent says a component is missing, verify the exports and nearby usages before treating that claim as a reason to create one.

Put durable rules in versioned repo guidance, for example in an `AGENTS.md` where the team's setup uses it. Keep an example PR or Storybook story as a reference. A skill can help once a multi-step procedure has stabilized. An automated check is a better home for a package boundary that can be enforced reliably. Start with the smallest change that addresses the observed failure. Adding a skill, a repo map, and multiple checks at once makes it harder to determine which change helped. It also creates more maintenance work.

## Run a bounded experiment

A **bounded experiment** has a defined product area, a class of comparable tasks, and an agreed point for deciding what to do next. For the Nuxt example, choose small UI changes that should consume existing shared components. Use the team's current workflow on similar tasks as the **baseline**, the reference against which you compare the new workflow. Keep changes to shared public APIs and cross-package architectural refactors outside this particular experiment.

Agree up front on what would justify extending the practice. Look at time to a PR the team accepts, active reviewer effort, manual rework, and repeated boundary or reuse mistakes. Track elapsed time separately from active effort if PRs often sit in a review queue. Include the time spent maintaining instructions and checking generated changes when judging the net benefit. Collect failures and abandoned attempts as well as examples that worked. With a handful of tasks, use the results to guide the next local decision and be cautious about attributing a speed difference to the workflow when task size or reviewer availability varies.

Suppose first drafts arrive faster, but reviewers spend more time checking duplicated code. The team might revise the discovery step and try again. If teammates independently produce accepted changes with less rework and comparable quality, extend the practice to another group of similar tasks. A useful outcome on Nuxt feature work gives you a reason to test elsewhere. A Symfony API contract change still deserves its own criteria for compatibility and verification.

The role split and worked example in this note are engineering recommendations.

## Scale peer support without creating a queue

For one small team, peer pairing, a maintained example, and a place to raise problems may cover the need. Someone can take responsibility for an experiment as part of normal engineering work. A network of champions becomes useful when several teams face related problems but need different local practices. For example, a frontend champion can gather evidence about component reuse while an API team investigates whether agent-written changes respect error and compatibility contracts. They can share evaluation methods and raise common issues with platform or governance owners.

Choose people colleagues already approach for practical help and who can make time to follow through. Invite feedback from people who had poor results with agents. Their experience may expose missing context or costly review work that experienced users handle without noticing. Reward reusable improvements and candid reporting, including decisions to stop. If active seats or volume of generated code become the target, the organization gets a reason to increase usage even when delivery gets harder.

| Failure mode | Better response |
| --- | --- |
| The champion becomes the mandatory reviewer or answers the same questions in private chats. | Move recurring answers into team-owned guidance and keep the usual review owners. |
| A workflow works only with the champion's local setup. | Have a colleague run it independently and capture the actual prerequisites. |
| The team tries to standardize an approach that worked on one demo. | Try it on comparable real tasks and retain examples of where it fails. |
| The main constraint is flaky CI, missing tests, or unclear ownership. | Improve that engineering capability directly. A champion can raise the issue with its owner. |
| A simple practice becomes a program with meetings and artifacts nobody uses. | Return ownership to the normal team workflow and keep the pieces people rely on. |

## What the evidence can tell us

- **An engineering rollout case.** In an August 2026 GitHub interview, Docusign's CTO described a rollout with 85 champions and roughly 95% Copilot adoption after six months. GitHub reported that nearly 60% of new code was AI-assisted or generated. This is a vendor-published first-hand account. The figures describe reach and reported code attribution. They leave the productivity effect and the champions' independent contribution uncertain. [GitHub, Docusign interview](https://github.com/resources/insights/how-docusign-scaled-ai-adoption-with-champions)
- **Evidence from implementation research.** A 2018 review of 36 healthcare implementation studies reported that champions were important in 11 of those studies. Relevant traits included expertise, availability for practical help, and credibility with colleagues. That supports the plausibility of peer support as a mechanism. Transfer to software engineering and the size of any effect remain uncertain. [Li et al., 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC5936626/)
- **Engineering conditions matter.** DORA's 2025 research describes AI as amplifying existing strengths and weaknesses. Its capabilities model includes clear AI policy, small batches, good internal platforms, and strong version control practices. This helps identify what a champion might improve or escalate. The report studies organizational capabilities and does not isolate a causal effect of assigning a champion. [DORA 2025 report](https://dora.dev/research/2025/dora-report/) · [DORA AI Capabilities Model](https://dora.dev/ai/capabilities-model/report/)
- **Perceived speed can diverge from observed speed.** METR's July 2025 randomized study included 16 experienced developers completing 246 tasks in familiar open-source projects. With AI tools from early 2025 allowed, completion time rose by an estimated 19%, even though participants perceived a speedup. The study is a snapshot of specific tools and work. Its practical implication here is to measure accepted work locally and treat confidence in a workflow as something to verify. [Becker et al., METR, 10 July 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)

A practical sign that the role is working is a teammate taking a similar task from request to accepted PR using the shared practice, then contributing an improvement when they find a gap. That provides evidence of knowledge transfer. Delivery and quality measures tell you whether the transferred practice is worth maintaining.

## Sources and further reading

- [Howell and Higgins, Leadership Behaviors, Influence Tactics, and Career Experiences of Champions of Technological Innovation](https://www.sciencedirect.com/science/article/abs/pii/1048984390900042), Winter 1990.
- [Microsoft Learn, Support Microsoft Power Platform Champions in Your Organization](https://learn.microsoft.com/en-us/power-platform/guidance/adoption/champions), checked 10 December 2026.
- [Li et al., Organizational Contextual Features That Influence the Implementation of Evidence-Based Practices Across Healthcare Settings](https://pmc.ncbi.nlm.nih.gov/articles/PMC5936626/), 2018.
- [GitHub, How Docusign Scaled AI Adoption with Champions](https://github.com/resources/insights/how-docusign-scaled-ai-adoption-with-champions), 18 August 2026.
- [DORA, State of AI-Assisted Software Development](https://dora.dev/research/2025/dora-report/), 2025, and [DORA AI Capabilities Model report](https://dora.dev/ai/capabilities-model/report/), updated 25 November 2025.
- [Becker et al., Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), 10 July 2025. [Original paper](https://metr.org/Early_2025_AI_Experienced_OS_Devs_Study-paper.pdf).
