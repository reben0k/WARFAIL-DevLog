# 04 — Keeping AI instructions small and organized

In an earlier note, I wrote about giving AI agents memory through documentation.

This week I ran into the opposite problem: too much documentation loaded all at once.

## The problem with a giant rule file

Over time, I kept adding rules, warnings and notes into my main instruction file. It eventually grew to around 30 KB, well past the practical sweet spot of under 12 KB.

Instead of following the rules better, the AI started losing focus, missing important details and spending too much of its context just reading rules that had nothing to do with the current task.

## What I changed

I split the instructions into two layers:

- A short core file (now around 11 KB) with only the non-negotiable rules and project boundaries.
- Separate topic files and a small index, so the AI checks the table of contents first and only opens the specific guide it needs for the task at hand.

## Coordinating multiple AI agents

I also spent time setting up a cleaner workflow for running multiple AI sub-agents in parallel.

When several helpers work at the same time without rules, they step on each other's toes — one edits a file while another makes a conflicting change somewhere else.

What finally made parallel work reliable was treating it like a small team:

- Giving each sub-agent one clear job and a clear goal.
- Keeping one owner responsible for shared files.
- Separating exploration and checks from actual edits.

## What I learned

Good AI setup is mostly about focus.

Loading less information at the start — and giving each agent a clear lane — produces much better results than dumping everything into one giant prompt.

[← Lessons](README.md) · [Back to the diary](../README.md)
