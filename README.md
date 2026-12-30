# How I build software with coding agents

I am Artem Miherea, a backend engineer. For my own B2B platform, Claude Code and Codex write most of the first drafts, and I decide what gets built and what gets merged. This page describes the setup I use every day, what went wrong on the way, and the rules that came out of it.

Numbers as of 29 December 2026:

- 366 merged pull requests in two repositories since 1 November
- about 2,700 automated tests in the largest service
- 31 written specs and 25 plans in that service's repository
- about 230 short notes that the agents read and keep up to date

## The setup

**One task, one worktree.** Every task gets its own git worktree and branch, so several agents can work at once without touching each other's files.

**A plan before code.** Anything bigger than a small fix starts with a short written spec and a plan with checkable steps. I read the plan, because a wrong plan is cheaper to fix than a wrong diff.

**Project instructions.** The main repository has a file that tells an agent what the code does not show: which branch is live, how to run the tests, which parts are shared, what must never be done.

**Notes, one fact each.** When something costs us time, it becomes a note with three parts: the fact, why it matters, and how to apply it. A short index is loaded into every session, and the full note is opened only when it is needed.

**Skills for repeated work.** If I explain the same thing twice, it becomes a skill. One example is in this repository: [measure before you estimate](skills/measure-before-you-estimate/SKILL.md).

**Checks that do not trust the author.** Tests run in a separate environment, a second agent reviews the diff without seeing the first one's reasoning, and I read the change before the merge.

**Limits.** Agents ask before they deploy, send a message or delete data they did not create.

## Four mistakes and what changed

**1. Green tests that proved nothing.** An agent fixed a security problem in outbound requests and wrote tests for it. The tests replaced the network with mocks, so they could not show that the hole was really closed. I asked for a live test that shows the leak on the old build and no leak on the new one. That test also exposed an older parser bug that nobody had noticed.
*Rule: a fix needs a test that fails without it.*

**2. A confident cost estimate.** I asked what a running system costs. The agent multiplied a price it had looked up by traffic it had imagined, and got between 1,140 and 2,280 dollars a month. The real total was in a database table: 0.22 dollars.
*Rule: if the system runs, read the counter first.*

**3. Two agents in one test environment.** Two sessions used the same test container. One of them cleaned the working folder while the other was running its tests, and the result looked like a broken build.
*Rule: every session gets its own test environment and its own database.*

**4. A deploy that undid a deploy.** One agent deployed the head of its own branch, seconds after another had deployed the main branch. The second deploy rolled back a change that was already live.
*Rule: deploy only merge commits of the main branch, and look at what is running first.*

## What I read in a review

1. Does the change solve the problem that was asked, or a nearby one?
2. What happens on the second run, on a retry, and on a half-finished write?
3. Would the test fail without the change?
4. What did the agent leave out or assume? I ask for this as a list.
5. Is there code here that nobody needs?

## What is still hard

- Many agents running tests at once overload one machine. The slowest part of my process is now the test run, not the coding.
- Notes get old. A note that names a file or a flag has to be checked before anyone relies on it.
- Agents write more text than people can read. I ask for the decision and the evidence, and leave the rest in the plan.
