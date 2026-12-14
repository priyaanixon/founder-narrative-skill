
# Founder Narrative Skill (Claude)

Turn messy founder voice-note transcripts, internal engineering debates, and customer Slack threads into opinionated LinkedIn posts, Substack essays, podcast talking points, and community seeding prompts.

## What you get
- **Founder LinkedIn post** — 140–200 words, the founder's own hook, a real scar, product under 15%, and no tidy moral unless the founder drew one.
- **Substack essay** — 500–750 words with the timeline preserved, the trade-offs named, and an ending that's allowed to stay unresolved.
- **Podcast talking points** — three soundbites sayable in one breath, an anchor story with the cost named, and two questions that give the host a story to tell.
- **Dark social prompts** — peer community posts with the register named, no link in the first post, and no self-promotion disguised as a question.
- **A voice check** — source-traceable lines, invented-story counts, composite checks, and the product-mention ratio, saved as `00-voice-check.md`.

## What this showcases (Product Marketing)
- **Dark-social GTM execution:** Packages real operator insights for channels buyers actually trust (peer Slack groups, podcasts, founder feeds) instead of sterile brand accounts — with the community register named for each.
- **Point-of-view extraction:** Pulls contrarian product decisions and customer friction out of raw internal chatter without turning them into corporate press releases.
- **Voice preservation:** Keeps the founder's natural cadence, specific stories, and honest trade-offs intact — with a test that quotes a line from the raw dump in every deliverable.
- **Story discipline:** No composites, no reordered timelines, no manufactured lessons. If the founder didn't resolve it, the deliverable doesn't either.

## Requirements
- Claude.ai (web/desktop) with Projects, **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in `context/founder-voice.md` and `context/narrative-guardrails.md` (templates included).
- **At least two real writing samples in the voice profile.** The file is only as good as its samples — placeholders fall back to rules, and rules alone produce a generic voice.

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `Founder Narrative Skill`.
2. Open `.claude/skills/founder-narrative/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/founder-voice.md`
   - `context/narrative-guardrails.md`
   - All 4 files inside `.claude/skills/founder-narrative/templates/`
4. Start a chat in that project and paste a voice-note transcript, Slack thread, or engineering debate (or test with `inputs/example-raw-dump.md`).

On a free plan? Paste `SKILL.md`, both `context/` files, and the four templates into a normal chat along with your raw notes — the skill reads all of them.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/founder-narrative-skill.git
   cd founder-narrative-skill
