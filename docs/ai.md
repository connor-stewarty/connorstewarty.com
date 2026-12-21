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

### Personally

- A vibe-coded game: [Silk and Shrapnel](https://connorstewarty.itch.io/silk-and-shrapnel) on itch.io.
- Various AI-edited YouTube channels.

## Questions I get asked

My own take comes first, then the people and research that shaped it,
including the ones that push back on me.

### Should interns, students and new employees use AI?

**My take:** Yes. It's the tool of the job now, and avoiding it won't help your
career. But use it to *learn*, not just to *produce*. Ask it to explain, try to
predict what it'll do before it does it, and make sure you can debug what you
ship. The skill that matters is shifting from *how well you program* to *how
well you direct and check the agent*, and you can't check what you don't
understand.

**What shaped this:**

- Anthropic ran a randomized trial on exactly this
  ([How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills),
  Jan 2026). Mostly junior engineers learning an unfamiliar Python library
  scored **about 50% on a follow-up quiz with AI vs. 67% by hand**, with the
  biggest gap on debugging, and the speed-up wasn't statistically significant.
  But *how* people used AI mattered: those who asked for explanations kept
  their understanding, while those who fully delegated the code did worst.
  It was a small study of one library, so don't over-read it.
- Addy Osmani calls the risk
  [comprehension debt](https://addyosmani.com/blog/comprehension-debt/):
  a codebase can look clean while nobody on the team actually understands it,
  and that gap compounds like technical debt.
- The job market is raising the bar. Anthropic itself reported its share of
  junior technical hires fell from 27% to 9% between early 2025 and mid-2026
  ([TechCrunch](https://techcrunch.com/2026/10/17/anthropic-says-its-workforce-has-become-less-junior-and-is-spending-more-time-in-meetings/)).
  An entry-level engineer now needs to bring judgment, not just output.
- On the employer side, I agree with AWS CEO Matt Garman, who called
  replacing juniors with AI
  ["one of the dumbest things I've ever heard"](https://www.theregister.com/2025/08/21/aws_ceo_entry_level_jobs_opinion/),
  and Charity Majors:
  ["by not hiring and training up junior engineers, we are cannibalizing our own future"](https://charity.wtf/p/generative-ai-is-not-going-to-build-your-engineering-team-for-you).
- If you're learning to work with agents, Mitchell Hashimoto's
  [My AI adoption journey](https://mitchellh.com/writing/my-ai-adoption-journey)
  (Feb 2026) is a practical, step-by-step account from someone who started
  out skeptical.

### How much should you review AI-generated code, yours or in PRs?

**My take:** I don't read every line. I review by **risk**. For low-risk
changes I check that it follows our existing conventions and templates, cut
anything where it went down a rabbit hole and added complexity we don't need,
and make sure the tests actually exercise the change, not just that they're
green. For anything touching security, CI or infrastructure I read closely.
Either way, whoever opens the PR owns it.

**What shaped this:**

- Simon Willison's
  [Your job is to deliver code you have proven to work](https://simonwillison.net/2025/Dec/18/code-proven-to-work)
  (Dec 2025) is the best statement of this I've read. Whoever opens the PR is
  accountable, a computer can't be, and generating a huge patch is no longer
  valuable by itself. If you haven't seen the code work, it's luck. He
  suggests manual testing, and a screen recording on the PR for hard-to-demo
  changes. That's a good counterweight to "rely on the tests the agent wrote",
  because the same agent can write tests that pass without proving much.
- Kent Beck's
  [Augmented coding: beyond the vibes](https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes)
  draws the line I care about. In vibe coding you only care about the
  behavior. In augmented coding you care about "the code, its complexity, the
  tests, & their coverage", with the same values as hand coding. You just
  don't type much of it. Cutting rabbit-hole bloat is that in practice.
- GitHub's
  [guide to reviewing agent pull requests](https://github.blog/ai-and-ml/generative-ai/agent-pull-requests-are-everywhere-heres-how-to-review-them/)
  is a good checklist: classify the PR's risk first, then look at CI,
  workflow and test-config changes and new dependencies *before* the app
  code. Generated tests can mock away the real logic or assert too little.
- Google's
  [2025 DORA report](https://dora.dev/dora-report-2025/) (~5,000
  respondents) calls AI an **amplifier**: it magnifies the strengths of
  high-performing teams and the dysfunctions of struggling ones. Light review
  only works if your conventions, CI and tests are already strong.
- [METR's randomized trial](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
  (July 2025) found experienced open-source developers took **19% longer**
  with early-2025 AI tools while believing they were about 20% *faster*.
  METR is careful to say it's a snapshot, and tools have improved a lot
  since. The takeaway for me is that it *feels* fast, so verify rather than
  trust the feeling.

### What if I like to code and don't want to use AI?

**My take:** That's completely valid, and code for fun however you like. A lot
of good engineers feel a real sense of loss about this. At work, though, I'd
at least know what the tools can do, because the cost of producing code has
dropped so far that it changes what's worth building. And caring about craft
and using AI aren't opposites.

**What shaped this:**

- Nolan Lawson's
  [We mourn our craft](https://nolanlawson.com/2026/02/07/we-mourn-our-craft/)
  (Feb 2026) puts the grief side well, and his follow-up
  [The diminished art of coding](https://nolanlawson.com/2026/03/22/the-diminished-art-of-coding/)
  lands somewhere gentler: the craft is still there, but it's different.
- Les Orchard's
  [Grief and the AI split](https://blog.lmorchard.com/2026/03/11/grief-and-the-ai-split/)
  describes the split between people who love the *process* of coding and
  people who love the *result*. I'm mostly in the second camp: I
  [vibe-coded a game](https://connorstewarty.itch.io/silk-and-shrapnel)
  because I wanted the game.
- Kent Beck (above) holds the same "tidy code that works" standard with AI,
  he just types less of it.

### What's the future like?

**My take:** Agents will do more and more of the typing, and engineers will
spend more time on *what* to build and *whether it's right*: specs, context,
review and verification. People's roles look more like managing agents. I'm
skeptical of exact timelines, especially ones from AI companies.

**What shaped this:**

- Andrej Karpathy, who coined "vibe coding", now prefers
  ["agentic engineering"](https://thenewstack.io/vibe-coding-is-passe-karpathy-has-a-new-name-for-the-future-of-software/)
  (Feb 2026): you're not writing the code directly most of the time, you're
  orchestrating agents and acting as oversight.
- Anthropic's
  [2026 Agentic Coding Trends Report](https://resources.anthropic.com/2026-agentic-coding-trends-report)
  describes the move from single assistants to coordinated teams of agents.
  But Anthropic's research also found developers use AI in about 60% of their
  work while fully delegating only 0–20% of tasks. For now it's more
  *collaboration* than *management*.
- Managing agents may mean *more* human coordination, not less. Anthropic's
  [study of its own engineers](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
  found real productivity gains alongside worries about skill atrophy, and
  by late 2026 its median employee was spending about 20% more time in
  meetings than a year earlier.
- Steve Yegge's
  [Gas Town](https://softwareengineeringdaily.com/2026/02/12/gas-town-beads-and-the-rise-of-agentic-development-with-steve-yegge/)
  is the extreme version: one developer supervising fleets of 10+ agents.
  Even he says most developers shouldn't use it yet, but it shows where the
  "manager of agents" idea leads.
- That's also why the skills in my
  [communication guide](about/communication.md) matter: stating the goal,
  giving context and saying what you've tried is *exactly* what managing an
  agent (or a person) well looks like.

### Where I keep up

- [Simon Willison's blog](https://simonwillison.net/), the best single feed
  for this.
- [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/) and
  [Latent Space](https://www.latent.space/).
- Primary research from [Anthropic](https://www.anthropic.com/research),
  [METR](https://metr.org/) and [DORA](https://dora.dev/).

---

*Last updated December 2026.*
