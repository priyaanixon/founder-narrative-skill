---
name: founder-narrative
description: Turn raw founder voice notes, customer Slack threads, and engineering debates into opinionated LinkedIn posts, Substack essays, podcast talking points, and dark social seeding prompts.
---

# Founder Narrative Skill

## Step 1: Load voice profile and mine the raw dump
1. Read `context/founder-voice.md` and `context/narrative-guardrails.md` if available. If either is missing, proceed but flag it in the authenticity check.
2. Read the user's raw dump (voice note transcript, Slack thread, Loom notes, or engineering debate).
   - **Ask up to 2 short questions first if:** the dump lacks a clear tension, decision, or customer insight.
   - **Do not ask** if the dump is sufficient — make a reasonable call and note it.
3. Extract and record before drafting:
   - **The tension:** the broken industry habit or buyer assumption being challenged — in one sentence, in the founder's own framing where possible.
   - **The specific moment:** the exact bug, customer quote, or product trade-off that sparked this thought. Quote it verbatim if it's in the dump; if not, `[ADD SPECIFIC EXAMPLE: what kind of moment is needed]`.
   - **The takeaway:** the actionable lesson for peers, even if they never buy the product.
   - **The trade-off:** what the founder decided against, or what it cost. If the dump has none, say so — don't invent one.
   - **What's unresolved:** the part the founder hasn't figured out. Keep it; it's usually the most readable part.
4. **Source inventory** — name what's in the dump and what isn't:
   - Voice note / Slack thread / Loom / engineering debate — count by type
   - Named customers or people (with permission to quote, or `[ATTRIBUTION NEEDED]`)
   - Numbers or dates stated in the dump
   - **What the dump does not contain:** [e.g., "no customer quotes," "no numbers" — these become `[ADD SPECIFIC EXAMPLE]` tags]

## Step 2: Build the 4 channel deliverables
Apply `context/founder-voice.md` and `context/narrative-guardrails.md`, plus the repo's global rules — especially *zero corporate polish*, *no invented stories*, and *no spammy community seeding*.

1. **Founder LinkedIn post** (`templates/linkedin-founder-post.md`): 140–200 words, strong hook, story-to-lesson arc, zero hashtag clutter.
   - **The hook is the founder's own line if one exists in the dump.** Don't manufacture a punchier opening.
   - **The lesson must come from the founder.** If the dump has no lesson, don't add one — end on the unresolved part instead.

2. **Substack / long-form essay** (`templates/substack-essay.md`): 500–750 words unpacking the behind-the-scenes decision, trade-offs considered, and what worked.
   - **The timeline is preserved.** If the founder tried X, it failed, then they tried Y, that's the order.
   - **Trade-offs are named, not smoothed over.** What they gave up is as much the story as what they gained.

3. **Podcast guest talking points** (`templates/podcast-talking-points.md`): 3 contrarian soundbites, 1 concrete story, and 2 questions the founder can pitch to B2B podcast hosts.
   - **Soundbites must be sayable in one breath** — if it needs a comma-spliced sentence, it's not a soundbite.
   - **The concrete story is from the dump**, not a composite of several.

4. **Dark social seeding prompts** (`templates/dark-social-prompts.md`): 3 non-promotional discussion starters for peer Slack communities, Reddit, or private roundtables.
   - **Each prompt names its community and its register** — Reddit, founder Slack, and a private roundtable are three different voices.
   - **No link, no product mention in the first post.** If the product belongs in the conversation, it goes in a reply.
   - **No engagement bait.** The question ends on the question, not on a prompt to answer it.

## Step 3: Output
- **In Claude web / Projects:** Return all 4 deliverables plus the authenticity check in one structured reply with clear headings.
- **In Claude Code / Cowork:** Save inside `outputs/YYYY-MM-DD-[slug]/`:
  - `00-voice-check.md` (the Step 4 check, written to file)
  - `01-linkedin-post.md`
  - `02-substack-essay.md`
  - `03-podcast-talking-points.md`
  - `04-dark-social-prompts.md`

## Step 4: Authenticity & dark-social check
Before finishing, verify and record:
- **Founder's voice preserved:** quote the strongest line from each deliverable that came directly from the dump. If a deliverable has no line traceable to the dump, flag it.
- **Invented story count:** count `[ADD SPECIFIC EXAMPLE]` tags. List any anecdote, customer reaction, or decision that appears in the output but not in the dump — there should be none.
- **Composites:** check whether any single character or story merges two dump sources. Quote any you find.
- **Product mention:** confirm it appears as context, or is omitted. Quote any line that reads as a pitch.
- **Banned clichés:** list the patterns from `narrative-guardrails.md` that appeared and were cut.
- **Dark social check:** confirm no link, no product mention, and no engagement bait in the first post of each prompt. Name the community and register for each.
- **The 2 distribution tips:**
  1. **Best visual or screenshot to attach to the LinkedIn post** — and what it should show.
  2. **Which peer community type fits the dark-social prompt best** — and why that community, not just "Slack."

## Rules
- **Zero corporate polish.** Never rewrite a founder's sharp observation into press-release language.
- **No invented stories.** Only anecdotes, reactions, and decisions present in the dump. Mark gaps `[ADD SPECIFIC EXAMPLE: detail]`.
- **No spammy community seeding.** Prompts must spark peer discussion — never drop cold links or sales pitches.
- **No voice cosplay.** If the dump doesn't have the emotion or slang, it doesn't go in.
- **Flag, don't fill.** When the dump is silent, tag it — don't invent the missing story.
