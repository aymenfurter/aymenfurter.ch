---
title: "Hill Climbing With AI Judges in Practice"
date: 2026-11-30T00:00:00Z
draft: false
emoji: "⚖️"
github_repo: ""
description: "Using Gemini 4 Neon, Claude, and GPT as three independent judges to hill-climb UI layouts and README text with GitHub Copilot skills."
tags: ["AI", "GitHub Copilot", "Agents", "Hill Climbing"]
categories: ["AI", "Development"]
weight: 100
link: https://www.linkedin.com/pulse/hill-climbing-ai-judges-practice-aymen-furter-gmhwe/
---

![AI judge hill-climbing loop: a generator agent, a blind pool, a three-lab judge panel with Gemini 4 Neon, Claude, and GPT, and a selection gate](/images/hill-climbing-ai-judges-cover.png)

I have been using Google's Gemini 4 Neon for the past week. Alongside Anthropic's Claude and OpenAI's GPT models, we now have three strong frontier model families from three different labs. Because these foundation models are built on different underlying training data, they can complement each other. When you use models to judge work, three trustworthy opinions are much more useful than two: ties break cleanly, and one outlier score carries less weight.

## The AI judge hill-climbing workflow

The loop works the same way for anything you can score on a rubric:

1. One agent generates different candidates.
2. Three separate judge agents (Gemini 4 Neon, Claude, and GPT) inspect each candidate and score it on fixed criteria, with written feedback.
3. The agent revises the strongest candidates using that feedback. In each round, the judges score each revision blind against the current best version.

Three GitHub Copilot features make this practical from one prompt: access to models from Google, Anthropic, and OpenAI in one place; subagents that you can pin to a specific model with an isolated context window so the three judges score in parallel without seeing each other's output; and reusable skills (SKILL.md files) that package the loop for quick reuse.

## Example 1: UI hill climbing on the AI Engineer Coach Dashboard

To test this approach on UX work, I wrote a Copilot skill called **ui-hill-climb**. Claude Opus 5.5 builds 10 layouts, and the three judges score the rendered screens on clarity, usability, and consistency. I ran it on the Dashboard of [AI Engineer Coach](https://github.com/microsoft/ai-engineering-coach), an open-source VS Code extension and GitHub Copilot app canvas I work on for local AI coding logs.

![Original AI Engineer Coach dashboard before hill climbing](/images/ai-engineer-coach-dashboard-before.png)

The original Dashboard scored 5.88 / 10, with all three judges flagging the same issues: no page title, a large Skill Finder box and warning banner pushing charts down, mismatched chart colors, and truncated labels. After six iterations, this is the version we ended up with:

![AI Engineer Coach dashboard after six hill-climbing iterations](/images/ai-engineer-coach-dashboard-after.png)

## Example 2: Running the loop on a README

The same hill-climbing loop works for writing too, packaged as the **text-hill-climb** Copilot skill. Because we know how people scan a GitHub README.md (compatibility, setup, and privacy), a fresh reader agent tests each draft on setup questions while Gemini 4 Neon, Claude, and GPT score it against repo facts.

I ran it on AI Engineer Coach's README.md, where the original scored 5.81 / 10. After two rounds, this is the diff we ended up with:

![README.md diff produced by two rounds of text hill climbing](/images/ai-engineer-coach-readme-diff.png)

## What it costs

Across all runs, all three judges together were about 15% of the cost, while generating candidates and revisions took the other 85%. Even so, running multiple rounds adds up. I run this rarely, only once the content and data are settled, and I still review the final output myself.

Both skills (ui-hill-climb and text-hill-climb) are at [github.com/aymenfurter/skills](https://github.com/aymenfurter/skills).
