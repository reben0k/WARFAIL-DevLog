# 02 — Building memory for AI agents

While working on WARFAIL, I got tired of explaining
the same things to AI agents every time I started
a new conversation.

Sometimes an agent would suggest a solution we had
already tried and rejected. Sometimes it would undo
a previous decision simply because it didn't know
why we made it.

## What I changed

I started creating separate knowledge files for
different areas of development.

Before starting a task, agents have to read the
relevant information and check previous decisions.

After finishing, they have to document:

- What was changed and why.
- What worked and what didn't.
- What problems remain unresolved.
- What still needs to be tested.

I also started documenting failed attempts in more
detail. Knowing why something didn't work can save
quite a bit of time, especially when working with
paid generation tools.

## What I learned

Documentation needs to be maintained.
Outdated instructions can cause new problems,
and loading too much unrelated information
can confuse the agent.

I still have to check whether agents actually
read and follow the instructions.

It's an ongoing process, and I'm still improving it.
