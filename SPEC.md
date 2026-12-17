# Agentic Software Factory

## What are we building?

We want a team of AI agents to turn approved GitHub issues into tested pull requests. A maintainer should be able to see what changed, why it changed, and what evidence supports it before deciding whether to merge.

This repository is our first user. We'll build just enough by hand to let the Factory propose its own next improvement. Every improvement goes through the same review process.

## How will we get there?

- Run one small, reproducible experiment at a time. Record what worked, what failed, and what we learned in the issue or PR.
- Start with GitHub Actions, GitHub Agentic Workflows (`gh-aw`), and Copilot CLI. Add another agent or tool only when we can explain the problem it solves.
- Prefer generally available features. Keep upstream packages unchanged and put our customizations in versioned configuration or separate extensions.
- Give agents only the permissions they need. Enforce critical rules through automated checks. Humans approve scope and merge decisions. Agents cannot weaken their own safeguards.

We'll use the [GH-600 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600) to check our progress. As the Factory grows, we'll test how agents share work, preserve context, recover from failures, and improve based on evidence.

## First experiment — Can the Factory explain itself?

A maintainer approves one issue asking Copilot to add a short “How it works” section to this repository's README. The section should explain who starts the workflow, what the agent produces, and who decides whether to merge.

We can call this experiment successful when:

- [ ] An unapproved issue cannot start the agent.
- [ ] One approved issue produces one draft PR linked to that issue. Only `README.md` changes.
- [ ] The PR links to the Actions run. An automated check verifies the changed file and the new heading.
- [ ] A human can verify the explanation against the actual workflow and decide whether to merge. The agent stops at the PR.

If the run fails, we keep the evidence and investigate before adding more automation.
