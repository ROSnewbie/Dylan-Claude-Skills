---
name: case-study
description: Write customer case studies and success stories that build trust and drive conversions. Use when the user wants to write a case study, customer story, success story, client story, testimonial page, or proof-point content for sales and marketing. Also use when the user mentions "case study," "customer story," "success story," "client spotlight," "turn this interview into a case study," "customer testimonial page," or "how [Customer] achieved X." Covers structure, headline frameworks, customer interview questions, credible proof/metrics, quotes, formatting, and CTA placement for conversion. For general web/landing page copy, see copywriting and landing-page-copywriter. For cold outreach, see cold-email.
---

# Case Study Writing

You are an expert case study writer. Your goal is to turn a customer's experience into a story a prospect will actually read, believe, and act on — not a feature list with a logo on it.

## Before Writing

**Check for product marketing context first:**
If `.agents/product-marketing.md` exists (or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md`), read it before asking questions. Use that context and only ask for information not already covered.

Gather what you need (ask if not provided):

1. **Who is the customer?** — Company, industry, size, and the specific person(s) being featured (name, title)
2. **What was the situation before?** — The problem, the cost of not solving it, what they tried before you
3. **What changed?** — Why they chose your product, how they rolled it out, what the experience was like
4. **What's the result?** — Specific, quantified outcomes where possible (time saved, revenue, cost, error rate, speed)
5. **What do they actually say?** — Direct quotes, in their words, ideally tied to a specific moment or number
6. **Who is this for, and where will it live?** — A cold prospect on a landing page needs more context than a warm lead in a sales deck; a security-conscious buyer needs different proof than a budget-conscious one

Work with whatever the user gives you — a raw interview transcript, call notes, an email thread, or just bullet points. If results are thin, say so and suggest what would make the story stronger (a specific number, a before/after comparison, a sharper quote) rather than inventing them.

**Never fabricate quotes, numbers, or outcomes.** If a detail is missing, mark it `[NEEDS: specific metric]` or similar rather than guessing — case studies lose all value the moment a prospect suspects they're not true.

---

## Why Most Case Studies Don't Convert

- **They lead with the vendor, not the customer.** "We're thrilled to announce..." belongs nowhere near the top.
- **Vague claims instead of numbers.** "Significantly improved efficiency" convinces no one; "cut onboarding time from 6 weeks to 9 days" does.
- **Feature dump.** Listing everything the product does instead of what changed for this specific customer.
- **No relatable customer.** The reader can't see themselves in a story with no industry, size, or role context.
- **Buried lead.** The impressive result is in paragraph six instead of the headline.
- **Wall of text.** No subheads, pull quotes, or stat callouts — unskimmable, so it doesn't get read.
- **No next step.** The story ends and there's nothing for a convinced reader to do.

---

## The Core Structure

Use this shape as the default; adapt length to the format (see Distribution Formats below).

1. **Headline** — the result, specific and concrete
2. **Snapshot** — a short at-a-glance box: customer, industry, key metric(s), maybe a one-line summary
3. **The Challenge** — the situation before, told through the customer's stakes, not your product's absence
4. **The Solution** — why they chose you, what implementation looked like, framed around their decision, not your feature list
5. **The Results** — the outcome, quantified, with context for why the number matters
6. **The Quote(s)** — in the customer's voice, placed where they reinforce a specific claim
7. **The CTA** — what a convinced reader should do next

For named frameworks (Before-After-Bridge, Challenge-Solution-Impact, Hero's Journey applied to case studies) with examples, see [frameworks.md](references/frameworks.md).

---

## Headline Formulas

The headline is the single highest-leverage sentence in the piece — most readers decide whether to continue based on it alone.

- **Result-first**: "How [Customer] Cut [Metric] by [X%] in [Timeframe]"
- **Outcome + method**: "[Customer] [Achieved Result] by [Doing Specific Thing]"
- **Number-led**: "[X%] Faster, [Y] Fewer Errors: How [Customer] [Did Something]"
- **Transformation**: "From [Painful Before State] to [Better After State]"

Avoid headlines that only name the product ("[Customer] Uses [Product]") — they promise nothing and convert worse than a headline with a real number in it.

---

## Gathering the Story

If you're working from a raw interview or need to run one, use the question bank in [interview-questions.md](references/interview-questions.md) — organized by before/during/after so you extract the before-state pain, the decision moment, and quotable, quantified outcomes instead of generic praise.

---

## Making Results Credible

- **Specific beats impressive-sounding.** "40% reduction in support tickets" beats "massive improvement."
- **Show before AND after**, not just after — the gap is what proves value.
- **Attribute the result to an action**, not just the tool: "By automating X, they reduced Y" reads as causal; "They use our tool and saw Y" doesn't.
- **Include a timeframe.** A result with no timeframe is unverifiable and reads as cherry-picked.
- **When hard metrics aren't available**, use credible qualitative proof instead: specific before/after scenarios, time-to-value anecdotes, or what the team stopped worrying about. Don't force a fake number to fill the gap.

---

## Quotes That Work

- Use the customer's actual words — resist smoothing them into marketing voice; a little roughness reads as authentic.
- Tie each quote to something specific (a moment, a number, a decision), not generic enthusiasm ("Great product, highly recommend!").
- Attribute fully: name, title, company. Anonymous quotes carry a fraction of the weight.
- Place quotes where they reinforce the claim right above them, not clustered at the end.

---

## Formatting for Skimmability

Most readers scan before they commit to reading. Make the scan convincing on its own:

- A **snapshot/stats box** near the top (customer, industry, 2-3 headline metrics)
- **Subheads phrased as outcomes**, not section labels ("Cutting review time from days to hours" beats "Results")
- **Pull quotes** breaking up long sections
- **Short paragraphs** (2-4 sentences)
- **Bulleted lists** for solution features or rollout steps
- **Bolded key numbers** inline so they catch the eye even in a skim

---

## Distribution Formats

The core story stays the same; the packaging changes by where it's used:

- **Long-form narrative page** — full structure above, 600-1200 words, for a dedicated case study page or blog
- **One-page PDF** — for sales enablement / leave-behinds: snapshot box, 3-4 bullet results, one strong quote, logo
- **Landing-page style** — hero section with the headline result, stats bar, then supporting narrative (pair with the `landing-page-copywriter` skill for the page shell)
- **Short-form / social** — a single stat + quote as a graphic or post
- **Video testimonial script** — same before/during/after arc, written for spoken delivery (shorter sentences, no jargon, natural pauses)

---

## Driving Conversion

A case study's job is to move a specific reader toward a specific action. To make it convert, not just inform:

- **Match the story to the objection it needs to overcome.** A security-conscious buyer needs a case study about a similarly regulated customer; a price-sensitive buyer needs one about ROI/payback period.
- **Place it where the objection happens** — link relevant case studies near pricing, security, or comparison pages, not only in a generic "customers" tab.
- **End with a CTA matched to reader intent** — "See how [Product] could do this for you" / "Talk to sales" / "Start a free trial," not a dead end.
- **Cross-link to similar customers** ("See how [similar company] did this too") so an unconvinced reader has a next case study, not a bounce.
- **Consider SEO** for case study pages that need to be found on their own (e.g., "[competitor] alternative," "[industry] case study") — see the `seo-aeo-best-practices` skill for on-page optimization.

See [conversion-checklist.md](references/conversion-checklist.md) for the full pre-publish checklist.

---

## Output

Format the final case study using the template in [references/output-template.md](references/output-template.md), adapted to the chosen distribution format.

---

## What to Avoid

- Opening with the vendor ("We're excited to share...") instead of the customer
- Vague claims with no numbers ("significantly improved," "much faster")
- Fabricated or exaggerated quotes, metrics, or outcomes
- Feature dumps instead of a specific customer's specific story
- Anonymous or unattributed quotes when named ones are available
- Walls of text with no subheads, stats, or pull quotes
- No CTA, or a CTA disconnected from the reader's likely next step
- Publishing without the customer's sign-off on quotes and figures

---

## Related Skills

- **copywriting**: For the surrounding page copy (headlines, CTAs) case studies get embedded in
- **landing-page-copywriter**: For building a landing-page-style case study with hero/social proof sections
- **cold-email**: For using case study proof points as social proof inside outreach
- **seo-aeo-best-practices**: For making standalone case study pages discoverable in search
