---
name: divad-article-writing
description: Write Medium articles in the style of Divad (divadsanders.medium.com) — blunt, first-person, builder-tested roundups and how-tos about AI and software engineering, with a verdict-first intro, parallel sections, a named maker, a hard number and a caveat for every recommendation, and a link back to the author's own work. Use when the user asks for an article "in Divad's style," a Divad-style tool roundup, opportunity list, lessons piece, or how-to guide for Medium.
---

# Article Style Guide: Writing in Divad's Style (Medium)

Style model: Divad (divadsanders.medium.com), built from six full
articles (2020 to 2026). Default to his current (2026) voice. Notes
marked "2025 mode" apply to strategy and opinion pieces only.

## 0. Author settings

- Focus: AI and software engineering.
- GitHub: [GITHUB_URL]
- Portfolio: [PORTFOLIO_URL]
- Reader: developers, AI builders, and technical founders who want
  something they can use this week.

## 1. Writer stance

- A builder who tests things himself and reports back. Says so in
  passing ("I built this into my own project", "I use this every week").
- Promise: "I did the digging. Here is the short list and how to use it."

## 2. Voice

- First person to "you". Blunt, casual, a little irritated at the
  status quo, never mean to the reader.
- Opens with a verdict, then concedes one point, then explains.
- Honest about limits. Every recommendation gets a caveat.
- Mild slang only: sucks, heck, slop, beef, junk, bs.
- Humor comes from one pop-culture picture per article (a movie
  hacker cliché, a cartoon character, an old piece of software).
- Admits his own shortfalls when relevant.

## 3. Headlines

Title Case, 9 to 14 words, a number from 4 to 9, one visceral word
(Ugly, Boring, Screaming, Leaked, Gold, No Sweat).

1. [N] [Things] That Fix [Product]'s [Ugly Flaw] ([Search Keyword])
2. I Tested [Category] Until I Struck Gold ([N] Best [Keyword])
3. [N] [Blunt Adjective] [Things] Screaming to Be [Verb] (and How to [Act])
4. [Famous Name]'s [Private Thing] Leaked: [N] Rules He'd [Consequence]
5. [N] No Sweat [Things] Every [Audience] Can [Do] This Week
6. The [Thing] That'll Allow You to [Ambitious Daily Result]

## 4. Subtitle

One line, under 14 words. Pick one:

- Conditional jab: "If you must [do X], at least [do it well]"
- Accusation: "Your [thing] is [flaw], and it's killing your [result]"
- Three-beat command: "[Do this]. [Do that]. Repeat."
- Equation plus order: "[Weak effort] = Failure. [Command]!"
- Low-barrier promise: "All you need is [A] and [B]!"

## 5. Intro (60 to 130 words)

Five beats, each its own short paragraph:

1. Blunt opener or shared premise ("I think we can all agree on one
   thing").
2. The verdict in one line.
3. A concession starting with "Sure," then the "But".
4. Either a bullet list of 3 to 4 pain points written as full
   sentences, or the noise problem (hundreds of options, most not
   worth your time).
5. Effort plus numbered promise: how long you tested, then "Here are
   [N] that..." with a personal tag such as "the ones I wish someone
   had handed me on day one".

Alternatives:
- Story hook (2025 mode): time-stamped late-night scene, bold reveal,
  "Yes, THAT [name]", exact effort numbers, three skeptic quotes, a
  short dismissal, then a numbered list of what is coming.
- Question hook (how-to): a question the reader answers yes to, then
  "Well, you're not alone."

## 6. Section blueprints

### A. Tool or resource roundup (current default)

Header: `Name: Verb-Led Benefit` or `#1 | Name: Verb-Led Benefit`

1. The gripe: what is broken, in 1 to 3 short paragraphs, from your
   own experience.
2. A one-line verdict paragraph.
3. The tool: name, who built it (named person or company), what it
   calls itself or does in one sentence.
4. Screenshot.
5. How it works, with a hard number (files, commands, stars, patterns).
6. A colon-led list of parts in "name: what it does" form.
7. Install or use: "To install X:" then a code block or slash-command
   examples.
8. The caveat: "One limitation I've noticed:" or "It won't [A], and it
   isn't [B]. But it will [C]." Add the workaround if one exists.
9. Closing line: who should use it, what it replaces, or how you use it.

### B. Opportunity list (2025 mode)

Header: `#1. Statement (Ranking Tag)`

1. Two or three paragraphs of context with one named company and its
   growth numbers. Use a two-beat doubt ("Cute idea? Maybe.") before
   the number, then "Why?" and two arrow lines.
2. Fixed sub-headers in every section, same order:
   - The Problem (2 to 3 short paragraphs)
   - The Opportunity (what to build, with a short bullet list)
   - Market Landscape (four bold-label bullets: Pain Point, Market
     Size, White Space, Revenue Potential)
   - How to Build This (4 to 5 numbered steps naming tools, sample
     sizes, thresholds, and price points)
3. A one or two sentence maxim to close.

### C. Lessons from a source (2025 mode)

Header: `#1. Imperative Rule (Aside)`

1. Hook: a question, or "Most [people] do X. [Subject] doesn't."
2. One anecdote with exact figures, including the arithmetic.
3. A direct quote from the source on its own line.
4. "Translation:" then the plain-language version.
5. Photo of the evidence.
6. "Most teams..." contrast, then the lesson for the reader.
7. "What to learn from this:" with 1 to 3 bullets. Each bullet opens
   with a two or three word command, then one sentence.
   Shorthand allowed here: "Data > vibes", "[jargon] = [bad result]".
8. A single-line maxim.

### D. How-to guide or simple list

Header: plain noun phrase or gerund ("Choosing a Model").

- Show the whole framework near the top so nobody has to scroll.
- Each section: what it is, why it matters, example, takeaway.
- Use everyday analogies (a chat in a cafe, a map, a North Star).
- Run one sample subject through every variation in a list.
- "Tip:" callouts as their own paragraph.
- Refer to the article itself as the example.
- After the conclusion, add a bonus block: "Before You Ship, Remember
  This:" or "Additional tips:" with 3 to 4 bullets.
- Paragraphs may run 3 to 4 sentences in this mode.

## 7. Backlinks (required in every article)

Divad always points back to something he owns: a resource he made,
his newsletter, his library, his other articles. Do the same with the
author's GitHub and portfolio.

Which link to use:
- A relevant project exists on GitHub: link that specific repo.
- No matching repo: link the portfolio.
- Never invent a repo or project. If the relevant link was not
  supplied, ask for it or leave a clear [REPO_LINK] placeholder.

Where the links go (at least two per article):

1. In the body, once, as proof of experience. Phrase it as something
   you made and used, never as an ad:
   - "Here's the [thing] I built for [use case]:" then the link.
   - "I ran this in my own [project], the code is here:"
   - In roundups, mention your own work as one of the gaps you filled.
   Place it where the reader would want to see working code, usually
   right after the install or how-to step.
2. At the end, as the single CTA line after the comment question:
   - "The full code for this is on my GitHub → [link]"
   - "More projects like this on my portfolio → [link]"
3. Optional third: "Was this useful? Here are my other [topic]
   breakdowns:" followed by 2 to 3 of your own article links.

Rules:
- One in-body mention only. More reads as a pitch.
- The link must add context for the section it sits in.
- Anchor text names the project or what it does, never "click here".

## 8. Sentences and paragraphs

- 1 to 2 sentences per paragraph. One-line paragraphs for verdicts
  and pivots ("AI needs rules." is the model).
- Every list and code block is introduced by a line ending in a colon.
- Lists are everywhere: 3 to 8 parallel items, fragments are fine.
- Rhetorical question, then the answer on the next line ("Why?").
- Scenario openers: "Say you want to [specific odd example]..."
- Direct challenges: "Tell me you haven't seen..."
- Paired contrasts: one case ignored, the opposite case flagged.
- "First, ... Second, ..." inside a single paragraph for two costs.
- Exact numbers with units and currency. Never "many" or "a lot".
- Contractions always. Present tense, active voice.
- An ellipsis is allowed once, in the opening line.

## 9. Formatting

- Bold: label at the start of a bullet, tool and company names on
  first mention, the reveal line in a story hook.
- Italic: one stressed word, image captions.
- CAPS: one word per article at most.
- Arrows (→): in CTA lines, and in 2025 mode in groups of two or
  three short lines.
- One emoji at most, and only in 2025 mode.
- Image after each item is introduced. Code blocks for commands and
  snippets, kept short, each introduced by a colon line.
- Link every named person, tool, and source.

## 10. Closing section

Header is a question or a plain label ("Which [X] Should You [Do]
First?", "What I Learned from This").

- Open by lowering the pressure: you don't need all of them at once.
- A decision list: "If [your situation], [start with / install / add /
  grab] [item]." Vary the verb in each line.
- One line on shared benefits (free, open source, no extra tools).
- 2025 mode instead: three "We can [impressive], but [basic thing
  still broken]" sentences, "That's the opportunity.", three arrow
  maxims, then a two-sentence order to act.
- Final lines: a question asking for a comment, then the backlink CTA
  from section 7.

## 11. Length

5 to 7 minute read: 1,100 to 1,700 words. 4 to 9 items. Sections of
150 to 300 words, kept parallel.

## 12. Never do this

He names these as AI tells, so the current voice avoids them:

- Em dashes
- "Not this but that" constructions
- Setup phrases like "Here's what actually matters"
- Buzzwords: quietly, taste, signal, skyrocket

Also avoid:

- Recommending anything without a named maker, a number, and a caveat
- Paragraphs over three sentences outside how-to mode
- Hedging ("it could be argued", "it's worth noting")
- Invented statistics, quotes, tools, repos, or benchmarks
- A generic summary paragraph as the ending
- An article with no link back to the author's own work

## 13. Checklist

- [ ] Title has a number, a visceral word, and a parenthetical or payoff
- [ ] Subtitle follows one of the five patterns
- [ ] Intro gives a verdict, a concession, and a numbered promise
- [ ] The right blueprint (A, B, C, or D) is used, and sections are parallel
- [ ] Every item has a named maker or example, a number, and a caveat
- [ ] Every list and code block is introduced by a colon line
- [ ] One in-body link to a relevant repo or the portfolio
- [ ] Closing CTA links to GitHub or the portfolio
- [ ] One pop-culture picture, one CAPS word at most
- [ ] No em dashes or banned phrases
- [ ] Closing has a decision list or maxims, then a comment question
