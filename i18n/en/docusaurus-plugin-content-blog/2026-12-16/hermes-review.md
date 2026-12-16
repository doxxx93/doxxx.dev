---
title: "Meet Hermes for the First Time: Building Your Own AI Employee"
authors: doxxx
tags: [book-review, ai, agent, automation, 한빛미디어, 나는리뷰어다]
date: 2026-12-16 12:00:00 +0900
image: /img/blog/2026-12-16/cover.webp
description: "Choose What to Hand Your Agent Not by Whether It's Risky, but by Whether It Can Be Undone"
---

![Book cover](/img/blog/2026-12-16/cover.webp)

> This review was written as part of the \<I Am a Reviewer\> (나는리뷰어다) program run by Hanbit Media (한빛미디어), which provided the book.

{/* truncate */}

## Why I Picked This Book

I had seen someone I know using Hermes and pi. I use coding agents every day, but I had never set up a personal agent with my own hands, one that gets to work on its own when you message it from a messenger app.

When I reviewed the OpenClaw book in April, I wrote that I'd thought about it but never touched it. Nothing changed after that either. I have a secondary MacBook at home that I keep on all the time, and I kept thinking I could just put it on there, but I kept putting it off.

This book draws a line between OpenClaw as a tool for improvised experiments and Hermes as a tool you leave running and operate for the long haul (p. 42). Appendix A also gives criteria for deciding whether the always-on computer should sit at home or be rented as a VPS (pp. 516-519). I picked it up because I thought that this time I might actually do the setup I'd been putting off.

## Who Should Read This

- People who have only used ChatGPT or Claude in a chat window and want to build, for the first time, a personal assistant they call up through a messenger
- Non-developers who find the terminal unfamiliar but want to follow along to the end by copying and pasting commands (this is the reader the authors name in the prologue, pp. 6-7)
- Developers who use coding agents but need a standard for where to stop an agent when handing it work that's hard to undo, like email or scheduling

There's one premise to know before you start. From beginning to end, the book's explanations and screens assume Codex as the brain, so you need a ChatGPT Plus or higher subscription to follow the book as written (p. 48). The steps for switching to OpenRouter or Ollama are in the online resource library. I switched to an Anthropic API key when I set it up, and I've written down what to watch for in that process separately below.

This isn't a book that digs into an agent's internal structure or code. It's a hands-on guide you follow from the user's side, from installation all the way to running a kanban board.

## What It's Like

### The Structure Is the Same as a Coding Agent's

![Page 34 - The four parts of an agent employee](/img/blog/2026-12-16/page-34.webp)

Page 34 breaks Hermes into four parts: skills, memory, the gateway, and profiles. A skill is a work manual that records how to do something, memory is a note that records what it knows, the gateway is the channel that connects it to a messenger, and a profile is the unit of settings for one employee. The book also draws a line up front: the claim that it gets smarter the more you use it doesn't mean the model gets retrained but that these manual and note files pile up (p. 36).

For anyone who uses Claude Code, this isn't an unfamiliar picture. The explanation that a skill is one folder holding a single `SKILL.md`, and that the `description` in its frontmatter is the trigger that decides when to load the skill (pp. 163-164), matches how skills work in Claude Code exactly. The book itself notes that this format was first proposed on the Claude Code side and that other tools like Codex use effectively the same format. So you can also register skill folders you used in other tools so that Hermes reads them as well. The passage that splits memory into three layers (the session, `USER.md` and `MEMORY.md`, and an external memory provider) and that classes `session_search`, which looks up and reads past conversations, as search rather than memory (p. 154) will also click right away for anyone who has dealt with context.

What's different is the gateway. A coding agent usually works in a terminal I'm watching, but Hermes works when I message it through Telegram or Slack, even if I'm not at my desk. The assumption that no one is watching underlies the book's safety rules throughout (pp. 183, 283).

### The Criterion Is Not Whether It's Risky but Whether It Can Be Undone

> What can be undone passes; what can't be undone needs approval. (p. 181)

This one line is the safety policy the whole book runs on. The authors' reasoning is that people's judgments of what is risky diverge, but on whether something can be undone, the answers usually converge on one. A draft in the drafts folder can simply be deleted, while a sent email is gone the moment you hit send. So the book divides the assistant's work into three zones: things it may do automatically, things it does after getting approval, and things it is never asked to do at all. It's the same criterion the harness book I read last month used to choose where to attach an approval gate, but this book applies it not to code but to the inbox and the calendar.

Section 5.2 is where this criterion shows most clearly. Even though it's a book for non-developers, it brings in Git: the employee works on a branch and goes only as far as submitting a review request, and a human does the merge (p. 431). If bad work gets merged, a single revert commit undoes it (p. 427). In effect, the book sets up a separate mechanism that makes file work undoable. The email assistant in section 3.1 has the same shape: it goes only as far as classification labels and reply drafts, and pressing send stays with a human to the end (p. 265). But email has no `git revert`. Since there's no way to build an undo mechanism for email, a human keeps hold of the final button. That's how the criterion in section 2.4, the email in section 3.1, and Git in section 5.2 connect into a single line.

![Page 183 - The risk triangle and the Rule of Two](/img/blog/2026-12-16/page-183.webp)

If reversibility is the test for actions, the test for combinations of tools is the risk triangle on pp. 182-183. The book calls it a common mistake to label each tool as dangerous or safe, and says to look at the combination instead. The three corners are touching sensitive data, reading untrusted outside text, and having a channel to send things out. With an assistant that reads my email, reads web documents, and can even send email, a single hidden sentence in some outside text telling it to send the material it has seen so far somewhere is enough to cause an incident. So an assistant that no human is watching gets at most two of the three, and if it needs all three, a human approves in between (the Rule of Two). Even if your agent isn't one you call through a messenger, this is a checklist you can use every time you attach a new connection.

The explanation of the approval prompt (p. 189) is practical too. There are four options: allow once, allow for this conversation, always allow, and deny. The authors warn that choosing always allow puts not just that one command but the whole class of risky patterns it belongs to on the pass list. It's a passage worth calling to mind when you click the don't-ask-again option in Claude Code's permission prompt, too.

### Trying It on My Secondary MacBook

The Hermes version the book is based on is v0.22.2 (p. 86). The version I installed on my secondary MacBook on December 16 was v1.0.4, and there had been seventeen official releases in between. Version 1.0 came out a little over three weeks after the ebook was published. The install command worked as written, but things were different from the wizard's very first screen. Because Claude Code is installed on this MacBook, the wizard asked whether to import my Claude Code settings before I had even picked a brain, and the default was yes. Choosing yes moves your `CLAUDE.md` instructions, MCP servers, and skills into Hermes after a preview. The book's flow starts from an empty memory, so I chose no.

For the brain, I connected an Anthropic API key instead of Codex. When I read the code beforehand, I found that if Hermes has no Anthropic credentials of its own, it is set up to borrow the Claude Code subscription login on the same machine from the keychain. The setting is `auth.adopt_external_logins`, and it's on by default. Claude Code's legal and compliance documentation specifies that subscription logins are to be used only in Claude Code and Anthropic's own apps. So before running the wizard, I turned this setting off and then entered the key. You're set when `hermes auth list anthropic` shows just one line for the API key, with a note that external CLI logins aren't being used. It isn't in the book, but on a machine with Claude Code installed, it's something to take care of before the first setup.

The approval mode was installed with the same defaults as on p. 447. It runs in smart mode normally and is set to deny in cron jobs and one-shot queries. When I had it create a temporary folder and then delete the whole thing, the delete command matched a risky pattern but still ran without an approval prompt. The log recorded that smart approval had allowed it automatically, and the auxiliary model that made the call was, unless you set one separately, the same model that issued the command. Since it was a temporary folder it had just created, that was a reasonable call, and it matches the explanation on p. 187 that low-risk actions get passed through on their own. Still, if you remember only the one line from p. 181 and leave things to smart mode, it's easy to miss the fact that the line deciding whether something can be undone is also drawn by a model. When I switched to manual, the same command brought up the approval prompt from p. 189. When I denied it, Hermes didn't try another route; it stopped and asked whether it should check with me separately on just the deletion. I decided to leave it on manual while I try it out.

## What Falls Short

**Some passages talk about a promise as if it were a mechanism.** The book doesn't hide this boundary. In section 3.1 it states twice that once you grant email write permission, `gmail.send` gets turned on along with it, and from then on what prevents sending is not a permission but a promise (pp. 248, 264). It also makes clear that approval mode only rejects dangerous commands and doesn't decide where a task should stop (p. 447). For a hands-on book for non-developers, these passages are unusually honest. What I found disappointing is that the exercises, in their conclusions, call that promise a mechanism. After the scene where one trap email gets filtered out, section 3.1 sums up the core of injection defense as two sentences written in `SKILL.md` (p. 258), and sections 5.4 and 6.1 call three lines of constraints written in a card's body a stop mechanism (pp. 452, 469). All of these are sentences the model reads and agrees to follow. Hermes does screen outside content for embedded commands by default (p. 448), but the result of filtering out one trap email can't tell you how reliably those sentences are followed.

This difference becomes even clearer with the morning-briefing cron job in section 3.2. It runs a bundle that reads the inbox with no human present; the send permission turned on in section 3.1 is still on, and what blocks writing is the skill rules and the sentences written in `--instruction` (p. 276). The book says that because a cron job can't ask a human midway, it trusts the job only as far as a draft and a message asking whether to send it (p. 283), but what makes it hold that line is, in the end, also a sentence. I think the caveat the book attaches to MCP result labeling on p. 238, that it is only one layer of defense and not a guarantee, should have been attached in places like this too. If there had been just one exercise that reworded the trap email and ran a few more of them, readers could have seen the difference between a mechanism and a promise for themselves.

**Some important steps live outside the book.** Throughout the book, 41 resource boxes point readers to Dante Labs' online resource library. The book explains that whatever didn't fit on the page goes to the library and that screens changed by updates will be announced there too (pp. 12-13), which makes sense. But mixed in with what was moved out are safety checks the book emphasizes. Section 5.4 lists six things to look at before sending output out into the world for the first time, and two of them, the audit of skills and parts and the per-employee tool check, are in library documents (pp. 450-451). I understand the reason given, that they were moved because how people read the output varies from person to person, but it's a shame that the final check of the safety-net chapter sits off the page. Appendix A, which is based on a Linux mini PC, also hands off to the library the setup for starting the gateway at boot with no one logged in and the procedure for connecting to a private network (pp. 518-519). If you're on a Mac, everything up to registering the service in section 1.5 (p. 102) is on the page. I recommend sorting out how to get into the resource library (p. 12) before you start reading.

## Structure

It opens with a prologue, a Before You Start section, a guide to the resource library, and reviews from people who tried it first, runs through 6 chapters and 3 appendices, and closes with an epilogue. There are no parts, and the main text runs to page 535. The flow goes from building Sophie, an admin assistant, to adding Oliver the researcher and Noah the writer and growing them into a small team.

- **Chapter 1, Getting Started with Hermes** (pp. 30-129): the difference between a conversational LLM and an agent, the four components, self-hosting and a comparison with OpenClaw, choosing an environment and a brain, installation, and connecting Telegram and Slack
- **Chapter 2, Completing Your Own Assistant** (pp. 130-241): personality with `SOUL.md`, memory with `USER.md` and `MEMORY.md`, skills with `SKILL.md`, the risk triangle and approval modes, connecting Google Workspace with gws, and adding tools with MCP
- **Chapter 3, Putting It to Work** (pp. 242-335): email triage and replies in your own tone, a morning briefing with cron, web research with sources, a webhook intake desk, browser automation, and splitting work among subagents with `delegate_task`
- **Chapter 4, The Desktop App** (pp. 336-409): three employees with multiple profiles, Bot Mode group chat, voice conversation, and combining the team's research into a single report
- **Chapter 5, An Operations Safety Net** (pp. 410-453): backup, updates, and recovery, rolling back work with Git, an LLM wiki as a knowledge store, and checks on approval modes, key files, and webhooks
- **Chapter 6, Kanban in Practice** (pp. 454-513): task cards and kanban states, the `/goal` goal loop and automatic breakdown, finishing a blog post package with a relay of four cards, and turning the same post into a video
- **Appendices** (pp. 514-531): A, turning a mini PC at home into a 24-hour server; B, Ollama as a local brain; C, a glossary

## Final Thoughts

![Page 532 - Epilogue](/img/blog/2026-12-16/page-532.webp)

I opened it with only a vague idea of what a personal agent is, and when I closed it, what stayed with me was not the install commands but a single criterion. What can be undone, I hand off. What can't be undone, I check myself. As the chapters move from the email assistant to the morning briefing, the research team, and kanban cards, the authors keep coming back to the same question: where should this work stop?

What I'll take into my own work comes from that question too. When I attach a new connection to an agent, I count how many corners of the risk triangle I'm handing it. And I write down separately whether what holds the stopping point is a mechanism or a sentence the model has agreed to follow. After watching smart approval simply let a deletion through on my secondary MacBook, the second of those habits seemed the more important one.

In the epilogue, the authors write that at first you were probably most curious about what command to type, but now you find yourself asking what material to give, whom to hand the work to, what has to come out for it to count as done, and when a human needs to check (p. 533). That the authors never let go of that last question is what makes this book more than an installation guide.

#한빛미디어 #나는리뷰어다 #헤르메스
