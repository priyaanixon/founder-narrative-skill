# Global Repository Instructions

These rules apply to every skill in this repo. When a skill's `SKILL.md` conflicts with this file, the skill wins for format — these rules win for accuracy and voice.

## Voice fidelity
- **Zero corporate polish.** Never rewrite a founder's sharp observation into press-release language. Keep concrete product details, customer friction, and honest trade-offs.
- **Preserve the rough edges.** A sentence that's a little blunt, a little unresolved, or a little uncomfortable is usually the one worth keeping. Smooth it out and it becomes generic.
- **Keep the founder's vocabulary.** If they say "we were drowning in spreadsheets," don't upgrade it to "operational inefficiency." Their words are the asset.
- **Don't add a lesson the founder didn't draw.** A story with an unresolved ending is honest; a story with a tidy moral is copywriting.
- **No voice cosplay.** Don't fake emotions, slang, or self-deprecation to sound "authentic." If the raw dump doesn't have it, it doesn't go in.

## Story accuracy
- **No invented stories.** Use only anecdotes, customer reactions, and product decisions present in the raw dump.
- **Mark missing context `[ADD SPECIFIC EXAMPLE]`** — with what kind of detail is needed (e.g., `[ADD SPECIFIC EXAMPLE: the first customer who pushed back]`).
- **Don't composite.** Two different customers' stories don't merge into one. Don't create a character from three anecdotes.
- **Preserve the timeline.** If the founder says "we tried X, it failed, then we tried Y," don't reorder it into a cleaner arc. The failure order is usually the point.
- **Attribute quotes correctly.** A customer quote stays attributed to that customer, with the source, or it's cut.

## Community seeding
- **No spammy community seeding.** Dark social prompts for Slack/Discord/Reddit must spark genuine peer discussion — never drop cold links or sales pitches.
- **Ask a question a peer would actually answer.** "What's your take on our launch?" is a pitch. "How are you handling X in your team?" is a question.
- **No link in the first post.** In community channels, the first post earns the right to the second. Links and product mentions go in a reply, or not at all.
- **Name the community and the norm.** A Reddit prompt and a founder Slack prompt are different registers. Say which one the draft is for.
- **No engagement bait.** No "thoughts?", "agree?", "drop a comment." A real question ends on the question, not on a prompt to answer it.

## Format
- **Match templates.** Keep the exact headings from `.claude/skills/founder-narrative/templates/`. Do not add, rename, or reorder sections.
- **Templates are the contract.** If a section feels wrong, flag it in the output rather than changing it unilaterally.

## Output mode
- **Claude web / Projects:** reply in chat.
- **Claude Code / Cowork:** save inside `outputs/YYYY-MM-DD-[slug]/`:
  - `01-linkedin-post.md`
  - `02-substack-essay.md`
  - `03-podcast-talking-points.md`
  - `04-dark-social-prompts.md`
- **Always include the voice check** when the skill defines one — saved as `00-voice-check.md` in Code/Cowork, or a final section in chat.

## When rules conflict
- **Voice beats polish.** A rough sentence the founder would actually say beats a clean one they wouldn't.
- **Accuracy beats narrative.** If the raw dump doesn't support the arc, don't invent the arc.
- **Specific beats inspiring.** One concrete detail from a real customer beats a sweeping claim about the industry.
- **Restraint beats reach.** A community post that gets 4 real replies beats one that gets 40 likes and no conversation.
