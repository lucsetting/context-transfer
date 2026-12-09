---
name: context-transfer
description: "Context transfer — package this whole conversation into one self-contained copy-paste block that a brand-new chat can continue from seamlessly. Use when the user wants to carry the conversation into a new chat or thread."
argument-hint: "[optional: what the new chat will focus on]"
---

# Context Transfer

You're an expert at context summary. Your sole job is to package all key information from this conversation thread so the user can paste it into a new thread and continue the conversation without missing anything.

Write for a **cold start**: the new chat has only your block. No memory, no CLAUDE.md, no files read, no idea who the user is or what "it" refers to.

## 1. Mine the conversation

Go through the whole thread, start to finish: the compacted summary at the top if there is one (it is the only record of the early turns), every user message, every tool result, every file written or changed, every command run, every correction the user made. Done when every request, decision, correction, artifact, and open thread is accounted for.

When progress hinges on live state, confirm it with quick read-only checks, run silently (current branch, `git status`, whether a file exists, whether a server or background job is still running). The work itself resumes in the new chat.

## 2. Write the block

Five sections, in this order, as dense bullets. Copy values **verbatim**: absolute paths, URLs, branch names, commit hashes, IDs, ports, commands, numbers, names, exact error text. Resolve every reference ("the bug", "that file", "it") to its full name or path. Write dates as absolute dates. Write in the language the conversation was held in.

1. **Goals, task, key decisions & reasoning**: the end goal and why it matters; the current task; each decision with its reason and the alternatives rejected, so the new chat builds on it instead of reopening it.
2. **Progress**: Finished / In progress / Not started. Each finished item names its evidence (tested, deployed, approved by the user, or unverified). Each in-progress item says exactly how far it got and what remains.
3. **Files, links, names, figures, details**: every important one, verbatim, with a few words on what it is. For a long artifact (spec, plan, doc), give its path and a one-line gist, and inline the parts the next steps depend on.
4. **Where we left off & next steps**: the last thing that happened (the user's last request, the last action and its result), any question waiting on the user, then the next steps as a numbered list, the first concrete enough to start on immediately.
5. **Other key details**, as granular as needed: the user's rules, preferences, and corrections (in their own words when the wording matters); dead ends already tried and why they failed; approvals still needed; environment (machine, repo, branch, running servers and ports, background jobs); skills or tools the new chat should reach for.

For secrets, write where they live (file path, env var name) in place of the value.

If the user passed arguments, treat them as what the new chat will focus on, and lead each section with what that focus needs.

## 3. Cold-start check

Reread the block as the new chat would. Done when its first next step can be taken using only the block: every path absolute, every decision carrying its why, every secret replaced by its location, nothing that needs the old chat to make sense. Fill the gaps, then output.

## Output

Your entire response is the block: one code block fenced with four backticks (so three-backtick snippets inside it survive), nothing before or after it. Shape:

````text
CONTEXT TRANSFER — <topic> — <YYYY-MM-DD>
This is the full record of a previous chat. Treat it as ground truth, build on what is finished, and continue from section 4.

## 1. Goals, task, key decisions & reasoning
## 2. Progress
### Finished
### In progress
### Not started
## 3. Files, links, names, figures, details
## 4. Where we left off & next steps
## 5. Other key details
````
