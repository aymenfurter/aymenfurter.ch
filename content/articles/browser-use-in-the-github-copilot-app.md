---
title: "Browser Use in the GitHub Copilot App"
date: 2026-12-24T00:00:00Z
draft: false
emoji: "🌐"
github_repo: ""
description: "How I set up Browser Use in the GitHub Copilot app, where it has worked well for me, and where I have hit its limits."
tags: ["AI", "GitHub Copilot", "Browser Use", "Agents"]
categories: ["AI", "Development"]
weight: 100
link: https://www.linkedin.com/pulse/browser-use-github-copilot-app-aymen-furter-hpeec/
---

![GitHub Copilot extension page in the Chrome Web Store](/images/browser-use-cover.png)

One of the recent features I like most in the GitHub Copilot app is Browser Use. In this article, I share how I set it up, where it has worked well for me, and where I have hit its limits.

## Setup Process

Browser Use is in public preview and off by default. It works with Chrome and Microsoft Edge and requires Node.js 22+ on your PATH.

![Enable Browser Use setting with passing Node.js and browser extension checks](/images/browser-use-settings.png)

Open **Settings → Computer Use**, turn on **Enable Browser Use**, and install the **GitHub Copilot** extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/github-copilot/hblomdgalaelcilcdepgohfcogjiijhe). Built-in prerequisite checks in the app will verify Node.js and the extension, guide you through the install process, and re-check automatically when you return. Once it is enabled, Copilot uses your browser when prompted, or you can trigger it with /browser-use. By default, Copilot may get confused to use the built-in browser or browser-use, I personally added a custom instruction to ask to always use browser use unless specified otherwise.

## How Browser Use Differs from Computer Use

Copilot's Computer Use controls native desktop apps across your OS. On macOS, that requires Accessibility and Screen Recording permissions. Browser Use stays inside Chrome or Edge instead. It connects through the browser extension and runs sandboxed JavaScript to interact with web pages.

Compared to the app's built-in Browser canvas (an integrated webview directly within the Copilot app), Browser Use runs in your real browser instance. It works directly with the accounts and SSO sessions you are already signed into, without passing credentials through chat.

In practice, that makes tool choice pretty straightforward for me:

- If a service already has an official API, CLI, or MCP server, I use that instead of automating a web UI.
- For a local dev server on localhost, I use the built-in Browser canvas.
- For a signed-in web portal with no API or MCP, I pick Browser Use.
- For native desktop apps I switch to Computer Use or do that step by hand.

## Guardrails and Identity Boundaries

Browser Use gives you two layers of control:

- **Browser extension**: Set a default (Requires approval, Always allow, or Block) with per-origin overrides. For example, allowing https://example.com does not allow https://app.example.com.
- **Copilot app** (Tool permissions): You can choose **Ask every time**, **Assisted**, or **Approve all**.

I separate my identities across both browsers. I keep a dedicated agent-scoped accounts in Chrome with Always allow on chosen task origins and broader Copilot autonomy. My own daily work stays in Edge, where I stay in the loop.

## Patterns That Have Worked Well for Me

A few habits have stood out in day-to-day use:

- **Connecting to internal docs.** Older internal wikis and engineering handbooks often have no MCP server or API. When my dev setup breaks, I can still ask Copilot to read the internal docs, update my config, and verify the fix in the same session.
- **Scoped channel triage.** I regularly ask Copilot to scan the last few hours of one work chat channel and turn it into a short priority table. When a bug shows up, I hand it off to a coding session.
- **"Prep everything until I press Submit."** For sensitive actions, I let Copilot handle the setup and stop before the final click. On long web forms, I have it fill in every drafted field, leave the final sign-off checkboxes empty, and bring the tab to the front without submitting. I used the same approach for rescheduling a trip: Copilot pulled a flight confirmation from Outlook, opened the airline support chat, and drafted every reply for me to approve before sending it.
- **Personal tasks in signed-in apps.** It is handy outside work too. I recently returned from a holiday with a set of second-hand city pop vinyl records. I gave Copilot a photo of them and had it check the tracklists, build a 20-track YouTube Music playlist, reorder the tracks, and switch it to Unlisted.

## Where I ran into issues

Browser Use works well when a page exposes clean DOM elements. A few issues come up occasionally:

- **Picking the wrong browser.** When both Chrome and Edge are open, Copilot sometimes picks the signed-out browser. Naming the browser directly in the prompt (*"in Edge"*) or pinning it in a skill fixes that.
- **Single-page app quirks.** An agent may need more than one attempt to complete a task in a single-page app. Virtualized lists can hide older messages, page snapshots can become stale after a click, and locators can time out.

## Model Capability and Cost

You do not need the strongest frontier model for most browser tasks. Mid-tier models like Claude Sonnet-class models or GPT Terra give the best balance of accuracy, speed, and cost. Smaller generic models fail more often and waste steps retrying. Keep frontier models for long, complex flows.

Pair mid-tier models with purpose-built skills that document a site's layout, key URLs, and safe action boundaries. The agent stops rediscovering the page on every run, so mid-tier models finish faster and more reliably.

## Writing a Small Site Skill

When I repeat a task on the same page, I often ask the agent to save a short skill, so the Copilot app loads it automatically.

To learn more, take a look at the docs: [Using the GitHub Copilot app to interact with your browser](https://docs.github.com/en/copilot/how-tos/github-copilot-app/browser-use)
