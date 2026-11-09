---
title: "Subagent Desk: watching Claude's subagents work"
date: "2026-11-09"
tags: ["claude"]
excerpt: "A Claude Code mod that puts every subagent on a little desk — an animated crab each, with its name, tokens and current step, so you can actually see what's going on."
---

When you give Claude Code a big job, it often spins up **subagents** — helpers it
sends off to search the codebase, review some code, or check the docs while it
gets on with something else. The trouble is they work out of sight. You know
Claude is busy, but you can't see who's doing what, how long it's taking, or how
much it's all costing you against your usage limit.

Subagent Desk fixes that. It's a mod for [Claude Code](https://claude.com/claude-code)
that opens a side panel with one live card per subagent.

![The Subagent Desk panel showing three running subagents, each with an animated Clawd crab, a name, step progress, tokens, and elapsed time](/images/posts/subagent-desk/panel.png)

Each card has:

- an animated **Clawd crab** in its own colour, playing an animation that matches
  what the subagent is doing right now (reading, typing, building, and so on)
- a **name** that sticks to the kind of job — the reviewer is always Bob, so you
  learn to recognise your regulars
- its type and model, the **tokens** it's used and the **time** it's taken
- the step it's on now, plus its last couple of steps in plain English

The header shows the batch's total time and tokens, and — because I'm on a flat
Claude Pro plan — your 5-hour and weekly usage as percentages, with no money
figures anywhere. It cleans up after itself too: when a new batch of subagents
starts, the finished cards from the last batch clear out, so the list never grows
into an endless wall.

A couple of things I was careful about. The mod **only watches** — it never
blocks, delays or rewrites anything Claude does, and never adds anything to
Claude's prompt. And it's built and tested for **Windows**, since that's what I'm
on, with no Mac-only shell commands or file paths.

The animated crabs come from the lovely
[clawd-tank](https://github.com/marciogranzotto/clawd-tank) project (MIT licence);
the rest is built from scratch. If you want to poke at the code or try it
yourself, it's all up on GitHub:

**[github.com/Sh3ll-M/subagent-desk](https://github.com/Sh3ll-M/subagent-desk)**
