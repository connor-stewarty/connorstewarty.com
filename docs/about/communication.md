---
description: How to reach me and get the most out of talking to me.
---

# How to communicate with me

A short guide to working with me, so we both waste less time. None of this is
about being formal. It's about getting to the useful part of the conversation
faster.

## Don't just say hello

If you want to ask me something, **send the question in your first message**.
A lone "hi" or "got a minute?" means I have to wait for you, you have to wait
for me, and neither of us makes progress. Put the whole thing in one message
and I can answer whenever I get to it.

:material-arrow-right: [nohello.net](https://nohello.net/en/)

## Just ask your question

Don't ask to ask. "Can I ask a question about Kubernetes?" or "Is anyone an
expert on X?" only adds a round trip. Ask the question directly, with the
details someone would need to answer it.

:material-arrow-right: [dontasktoask.com](https://dontasktoask.com/)

## Tell me the real goal (the XY problem)

If you ask me how to do Y, but what you actually need is X, I may spend a lot of
time helping you with the wrong thing. So please include:

1. **What you're ultimately trying to achieve** (X).
2. **What you've tried** and where it got stuck (Y).
3. **What you expected** vs. what actually happened.

I'll often ask "what are you trying to do?" back. That's not me being difficult,
it's me checking for an XY problem.

:material-arrow-right: [xyproblem.info](https://xyproblem.info/)

## A good message looks like this

> I'm trying to get the nightly backup job to push to the new bucket (goal).
> I changed the endpoint in `backup.yaml` and it now fails with
> `AccessDenied` (what I tried / what happened). I expected it to use the same
> service account as before. Any ideas, or is there a better way to do this?

Goal, attempt, result, ask. That's all it takes.

## Sending the same to an AI

All of this applies to prompting AI agents too. A clear goal, context, and what
you've already tried gets better results from a model for the same reason it
does from a person. See [my thoughts on AI](../ai.md).
