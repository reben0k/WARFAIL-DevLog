# 01 — AI agents don't know what you mean

One of the first things I learned while building WARFAIL
was how much information I was leaving inside my own head.

I thought I was giving clear instructions.
Most of the time, I wasn't.

## The problem

While working on combat units, I asked an AI agent to
improve their weapons.

The result was technically functional, but visually wrong.

Some weapons looked like exhaust pipes.
Others were too large for the vehicle.
A few had rotation mechanisms that made no sense
for their intended combat role.

In some cases, the original models looked better.

The agent completed the task.
I rejected the result.

## What I was doing wrong

I was describing the result using words like:

- More realistic
- More detailed
- Better looking
- More powerful

These words made sense to me because I already had
an image in my head.

The AI didn't.

I was expecting it to understand decisions
I had never actually explained.

## What I changed

I started defining requirements before execution.

For example, instead of asking an agent to improve
a weapon, I would specify:

- Where it should be mounted.
- How it should move.
- What ammunition it uses.
- Which parts must remain unchanged.
- How many triangles it can use.
- How it should look from the gameplay camera.
- What would make the result unacceptable.

I also started asking agents to identify unclear
requirements before making changes.

## Working with multiple agents

As the project grew, I started using different AI agents
for implementation, analysis and review.

This introduced another problem.

Two agents could make individually reasonable decisions
that conflicted with each other.

I started separating responsibilities, defining which
files each agent could modify and documenting decisions
that needed to survive between sessions.

I also learned to separate three things:

- What an agent claims it completed.
- What the code actually does.
- What happens when I test it on a real device.

These are not always the same.

## What I learned

A longer prompt doesn't automatically make a better prompt.

What helped me most was removing ambiguity,
defining constraints and making results verifiable.

I still make mistakes with this.

Sometimes I spend more time explaining a task
than I expected to spend doing it.

But I would rather discover a misunderstanding
before generating twenty models than after paying
for all twenty.

---

*Part of the WARFAIL development journal.*
