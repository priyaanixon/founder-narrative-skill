# Raw Input Dump: Why We Killed Our "AI Auto-Send" Feature

**Source types:** 1 voice note transcript · 1 internal Slack thread · 1 customer reaction
**Founder:** [Name, role — confirm]
**Date collected:** [YYYY-MM-DD]
**The tension:** Selling "100% autonomous AI" is easier than selling "90% automated with a 10-second human sign-off" — but the autonomous version is the one real security teams refuse to buy.
**The scar:** We killed a nearly-shipped feature after an engineer pointed out the failure mode.

> **Fidelity note:** the three sources below are preserved verbatim. Extraction, tags, and interpretation are in the sections after them, not inside the quotes.

---

## Source 1: Founder voice note transcript (2 min)
> "We almost shipped an 'auto-approve and send' button for security questionnaires this week because two prospects asked for full automation on discovery calls. Then our lead engineer pointed out that if an LLM hallucinates even one SOC 2 encryption detail and sends it straight to a buyer's CISO, that security lead gets fired or loses trust with legal forever. So we killed auto-send. Instead, we built a 1-click Slack approval ping for the human owner. Honestly, '90% automated with a 10-second human sign-off' is way harder to market than '100% autonomous AI,' but it's the only thing a real security team will actually use."

**Extraction:**
- **The specific moment:** The lead engineer's objection, after two prospects asked for full automation. *"If an LLM hallucinates even one SOC 2 encryption detail and sends it straight to a buyer's CISO…"*
- **The tension:** "100% autonomous AI" is easier to market; "90% automated with a 10-second human sign-off" is the only thing security teams will actually use.
- **The trade-off:** Killed auto-send. Built a 1-click Slack approval ping instead.
- **What it cost:** A more marketable feature. The voice note names it directly — *"way harder to market."*
- **What's unresolved:** Nothing explicit. The founder has a clear position. *(Note: this is unusual — most dumps leave something open. Don't invent an unresolved question that isn't there.)*
- **The lesson (founder's own):** *"It's the only thing a real security team will actually use."*

## Source 2: Internal `#product-eng` Slack snippet
> **@dev_lead:** "If we auto-submit without a human sign-off, we're just helping customers send wrong answers faster."
>
> **@founder:** "Agreed. Let's make the Slack approval link the hero workflow and say why we don't auto-send right on the landing page."

**Extraction:**
- **The line worth keeping verbatim:** *"We're just helping customers send wrong answers faster."* — @dev_lead. This is the sharpest sentence in the dump and the most likely hook.
- **The decision:** Slack approval link becomes the hero workflow.
- **The marketing decision:** State why we don't auto-send on the landing page. This is a positioning choice, not just a product one — it turns a limitation into the pitch.
- **Attribution:** @dev_lead and @founder. Internal, so not quotable publicly without permission. `[CONFIRM: can we quote the engineer by name?]`

## Source 3: Customer reaction (beta security lead, 180-person SaaS)
> "Thank you for not making it auto-send. Every AI vendor pitches 'zero human touch' and that's the exact reason our CISO blocks them in procurement."

**Extraction:**
- **The scar, confirmed by a buyer:** The decision not to auto-send is a *purchase reason*, not just an ethical one.
- **The line worth keeping verbatim:** *"Every AI vendor pitches 'zero human touch' and that's the exact reason our CISO blocks them in procurement."*
- **Attribution:** Beta security lead, 180-person SaaS. Role and company size stated; name not stated. `[CONFIRM: permission to quote, and whether to name the company size]`
- **The market insight:** The competitor's marketing ("zero human touch") is the thing that gets them blocked. That's a positioning wedge for the founder.

---

## Source inventory
- **Voice note / Slack / customer reaction:** 1 of each.
- **Named people:** @dev_lead and @founder (internal); unnamed beta security lead (external).
- **Numbers or dates stated:** "180-person SaaS" (customer size), "two prospects" (discovery calls), "10-second human sign-off." No dates.
- **What the dump does not contain:** No launch date, no customer names, no revenue or deal-size impact, no competitor names, no quote from the prospects who asked for full automation. These become `[ADD SPECIFIC EXAMPLE]` tags if the deliverables need them.

## The core tension, in one sentence
**"100% autonomous AI" is easier to sell and worse for the buyer; "90% automated with a human sign-off" is harder to sell and the only thing security teams will actually use.**

## The scar
**We killed a nearly-shipped feature after an engineer named the failure mode.** The cost was a more marketable story; the benefit was a product real security teams will use.

## What's genuinely unresolved
- **How to market the limitation.** The founder says it's "way harder to market" and doesn't say how they solved it. `[ADD SPECIFIC EXAMPLE: how the landing page frames it]`
- **Whether the prospects who asked for full automation converted.** Not in the dump. `[CONFIRM]`
- **Whether the "10-second human sign-off" actually takes 10 seconds.** The number is stated, not measured. `[CONFIRM: is this measured or estimated?]`

## Asset fit
| Deliverable | Fit | Why |
|---|---|---|
| LinkedIn post | **Strong** | One sharp tension, a real scar, a quotable line from @dev_lead, and a buyer confirming the decision. |
| Substack essay | **Strong** | Enough material for the moment → playbook → trade-off → takeaway arc, with a real cost named. |
| Podcast talking points | **Strong** | The "send wrong answers faster" line is a soundbite; the customer reaction is an anchor story. |
| Dark social prompts | **Moderate** | The operational snag is real ("getting legal sign-off without a login"), but the dump has no community-specific language. The prompts will need to be built, not lifted. |

## Flags for the skill
- **`[FLAG: no unresolved tension]`** — the founder has a clear, settled position. Don't manufacture an open question to make the narrative feel more honest. A resolved story is allowed to be resolved.
- **`[FLAG: no composite risk]`** — all three sources are about the same decision. There's no temptation to merge unrelated stories.
- **`[FLAG: internal quotes]`** — @dev_lead's line is the best hook in the dump, but it's internal. Either get permission or attribute it as "our lead engineer."
- **`[FLAG: "10-second" is unverified]`** — the number appears in the marketing-facing line. Confirm it's measured before it goes in a post.
- **`[FLAG: product mention risk]`** — the Slack approval ping is the product feature at the center of the story. The LinkedIn post will need to keep it under 15%, which means the story has to carry the weight, not the feature.
