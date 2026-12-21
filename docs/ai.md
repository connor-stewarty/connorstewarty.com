---
description: What AI tools I use, what I'm building with them, and my (evolving) opinions.
---

# My thoughts on AI

This is a snapshot of how I use AI today, what I'm working on, and where I
stand on some of the big questions. Things move fast, so expect this page to
change. Opinions here are mine, not my employer's.

## What tools I use

### Professionally

- **[OpenCode](https://opencode.ai/) Desktop** connecting over SSH to servers
  and other systems, so the agent works where the code and tooling actually are.
- **CLI tools set up for the agent to use**: `glab`, `jf` (JFrog CLI) and
  `kubectl`. If a human can do something with a CLI, an agent usually can too,
  and CLIs are easy to scope and audit.
- **Expensive models briefly for planning, cheaper models for the work.**
  A top-tier model (GPT: Terra, Claude: Opus) in planning mode to figure out
  the approach, then a cheaper, faster one (GPT: Luna, Claude: Sonnet) to
  carry it out.

### Personally

- **Claude Desktop / Duet.**
- **Connections** set up for GitHub, finance, Google and passwords, so the
  assistant can work with my real data instead of me copy-pasting.
- **Sonnet for simple tasks, Opus for most agent work.**

## What I'm working on

### Professionally

**Agent coworkers.** A bot user in Slack and GitLab that people can ask
questions (answered from a knowledge base) and assign issues to, which it then
works on and sends back for review.

Is there a name for this? There isn't one settled term yet. You'll see
**"AI teammates"**, **"digital coworkers"**, **"digital workers"**, and
**"agentic teammates"**, and products like GitLab's Duo Agent Platform and
Cognition's Devin ("AI software engineer") are in this space. The underlying
pattern is usually called an **issue-to-merge-request** (or issue-to-PR)
agent. I'll probably just say "agent coworker".

### Personally

- A vibe-coded game: [Silk and Shrapnel](https://connorstewarty.itch.io/silk-and-shrapnel) on itch.io.
- Various AI-edited YouTube channels.

## Questions I get asked

My own take comes first, then what other people and companies have said.

### Should interns, students and new employees use AI?

**My take:** Yes, probably. If this is the latest tool, you should learn to use
it well, or you risk getting left behind. The main skill is shifting from
*how well you program* to *how well you use the agent*.

**What others say:**

- Anthropic ran a randomized trial on exactly this
  ([How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills),
  Jan 2026). Mostly junior engineers learning an unfamiliar Python library
  scored **about 50% on a follow-up quiz with AI vs. 67% by hand**, with the
  biggest gap on debugging, and the speed-up wasn't statistically significant.
  But *how* people used AI mattered: those who asked for explanations and
  built understanding kept their skills, while those who fully delegated the
  code did worst. It was a small study of one library, so don't over-read it.
- That fits my view: use it, but use it to *learn*, not only to *produce*.
  Ask "why", have it explain, and try to predict what it will do before it does.
- Andrej Karpathy's ["Software Is Changing (Again)"](https://www.latent.space/p/s3)
  talk (YC AI Startup School, June 2025) describes prompting in English as
  "Software 3.0", and stresses an "autonomy slider": you choose how much to
  hand over, and the human stays in the loop verifying.

### How much should you review AI-generated code, yours or in PRs?

**My take:** Not a huge amount of line-by-line reading. I mostly check:

- Does it follow our existing conventions and templates?
- Did it go down a rabbit hole and add big, unnecessary things I'd want to
  simplify?
- Do the tests it wrote actually pass and cover the behavior?

**What others say:**

- Simon Willison's
  [Your job is to deliver code you have proven to work](https://simonwillison.net/2025/Dec/18/code-proven-to-work)
  (Dec 2025) is the best statement of this I've read. Whoever opens the PR is
  accountable, a computer can't be, and generating a huge patch is no longer
  valuable by itself. If you haven't seen the code work, it's luck. He
  suggests manual testing, and a screen recording on the PR for hard-to-demo
  changes. That's a good counterweight to "rely on the tests the agent wrote",
  because the same agent can write tests that pass without proving much.
- [METR's randomized trial](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
  (July 2025) found experienced open-source developers took **19% longer**
  with early-2025 AI tools while believing they were about 20% *faster*.
  METR is careful to say it's a snapshot of one setting, not proof AI doesn't
  help. The takeaway for me is that it feels fast, so measure it.
- My practical rule: the less I read the code, the more I should lean on
  verification: tests I trust, running it myself, and small PRs.

### What if I like to code and don't want to use AI?

**My take:** That's fine. Do what's fun, and you can still code by hand. But I
think it's still important to see what AI can do and how low the absolute
cost of writing code has become, even if you choose not to use it for your
own work.

**What others say:** Willison and others make the distinction between
"vibe coding" (accepting whatever comes out without looking) and careful,
experienced engineering with AI as an amplifier. Plenty of people enjoy
writing code the way others enjoy woodworking. The tradeoff is knowing what
the machine can do so you can decide on purpose.

### What's the future like?

**My take:** AI will do more and more of the coding work, and people's roles
shift toward managing agents: deciding what to build, giving good context,
and checking the results.

**What others say:**

- Karpathy's Software 3.0 framing and the autonomy slider point the same
  way: the human moves up the stack, from typing code to directing and
  verifying.
- That's also why the skills in my
  [communication guide](about/communication.md) matter: stating the goal,
  giving context and saying what you've tried is *exactly* what managing an
  agent (or a person) well looks like.
- Nobody knows the timeline, and predictions from AI companies in particular
  should be read as predictions. I'll revisit this section as things develop.

---

*Last updated December 2026.*
