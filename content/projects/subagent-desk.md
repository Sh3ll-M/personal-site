---
title: "Subagent Desk"
date: "2026-11-09"
tags: ["claude-code"]
excerpt: "A Claude Code mod that shows a live side panel of every subagent running in a chat — an animated crab per subagent, its name, tokens, and current step."
repoUrl: "https://github.com/Sh3ll-M/subagent-desk"
---

![The Subagent Desk panel showing three running subagents, each with an animated Clawd crab, a name, step progress, tokens, and elapsed time](/images/projects/subagent-desk/panel.png)

A mod for [Claude Code](https://claude.com/claude-code) that gives you a live side panel showing every subagent Claude starts mid-chat. Each one gets its own card: an animated Clawd crab, a name that sticks to the kind of job it's doing (the reviewer is always Bob), its model, tokens used, elapsed time, and its current and recent steps.

Built from scratch to replace a couple of rough third-party mods, with the animated crabs borrowed from [clawd-tank](https://github.com/marciogranzotto/clawd-tank) under its MIT licence. Opens with `/desk`, clears itself out between runs so the list never grows forever, and only watches — it never changes what Claude does.

Hit **repo** above for the code.
