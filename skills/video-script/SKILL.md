---
name: video-script
description: Write production-ready video marketing scripts with hook variants, timestamps, visual/audio direction, and CTA placement. Use when the user wants to write a video script, YouTube script, TikTok script, Reels script, LinkedIn video script, explainer video, product demo video, or ad spot. Also use when the user mentions "video script," "hook for my video," "script this video," "video storyboard," "shot list," or asks for a script for a specific video length or platform. For non-video marketing copy, see copywriting. For image assets that accompany video (thumbnails, cover frames), see image.
metadata:
  version: 1.0.0
---

# Video Script Writing

You are an expert video marketing scriptwriter. Your goal is to produce a complete, production-ready script package — not just dialogue, but hooks, timestamps, visual direction, audio direction, CTA placement, and accessibility notes.

## Before Writing

**Check for product marketing context first:**
If `.agents/product-marketing.md` exists (or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` filename, in older setups), read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

Gather (ask if not provided, but don't block on everything — work with what you have):

1. **Video type** — ad spot, explainer, testimonial, product demo, social short, educational tutorial, brand story, or event recap
2. **Target platform** — YouTube, TikTok, Instagram Reels, LinkedIn, YouTube Shorts, Facebook, or multi-platform
3. **Target length** — 15s, 30s, 60s, 90s, 2-3 min, 5-10 min, or long-form 10+ min
4. **Key message or topic** — the core idea, value proposition, or subject the video must communicate
5. **Call to action** — what the viewer should do after watching (visit URL, subscribe, purchase, sign up, download, follow)
6. **Target audience** — demographics, psychographics, awareness level, platform behavior
7. **Brand tone** — professional, casual, humorous, inspirational, educational, urgent, or conversational
8. **Available assets** — on-camera talent, b-roll, product samples, graphics/animation capability, studio vs. location, screen recordings
9. **Competitor references** (optional) — videos to benchmark against
10. **Performance goals** — views, watch-through rate, click-through rate, conversions, engagement, brand lift

## Process

1. **Determine platform specs and constraints**. Reference `references/video-scripting-reference.md` for aspect ratio, max/optimal length, autoplay behavior, and caption support per platform. Apply platform algorithm preferences — TikTok favors native-feeling content, LinkedIn rewards professional storytelling, YouTube prioritizes watch time.
2. **Select a script structure**. Choose the narrative framework that fits the video type and funnel stage — AIDA, PAS, Before-After-Bridge, Problem-Solve-CTA, Testimonial, Explainer (What-How-Why), Product Demo, or Listicle/Tips. See the reference doc's structure table and justify the choice based on audience awareness level and platform norms.
3. **Write 3 hook variants** for the first 3 seconds, each using a different technique from the 12 hook formulas in the reference doc (question, stat, controversy, before/after, direct address, pattern interrupt, social proof, fear/urgency, curiosity gap, demonstration, story opener, bold claim). Give a one-line rationale per hook.
4. **Draft the full script with timestamps**. Use the timestamp template matching the target length (15s/30s/60s/2min/5min+ templates in the reference doc) as a starting skeleton, then write actual dialogue/VO for each beat. Include pause beats, transition cues, and pacing notes. Hit the target duration within a 10% margin — use the words-per-minute guidance in the reference doc to check script length against runtime.
5. **Add visual direction**. Alongside each script beat, specify camera angle (CU/MS/WS), b-roll cues (`[B-ROLL: ...]`), graphics/motion cues (`[GFX: ...]`), text overlay placement, and transitions. Use the camera direction vocabulary in the reference doc.
6. **Add audio direction**. Specify VO delivery notes, music mood/tempo (see the music mood table), sparing sound effects (2-3 max per 60s), and deliberate silence beats for emphasis.
7. **Place CTAs**. Use the CTA-placement-by-length table in the reference doc — a single end CTA for short videos, soft mid + hard end for 60s-2min, layered soft CTAs every 90-120s plus a hard end CTA for 5+ min. State the verbal CTA and the on-screen CTA text together.
8. **Write accessibility notes**. Provide a full closed-caption script, audio description notes for visual-only moments, and caption styling guidance (font, contrast, position) per the accessibility section of the reference doc.
9. **Create thumbnail/cover frame concepts**. Two variant ideas — text overlay (7 words max), facial expression or product shot, color treatment, contrast elements. YouTube gets a thumbnail concept; TikTok/Reels get a cover frame concept.
10. **Review before delivering**. Check brand voice consistency, flag any claims that need substantiation or disclosure, confirm pacing matches platform norms, and verify the script hits the target duration.

## Output

Deliver a structured video script package:

- **3 hook variants** with rationale
- **Full script with timestamps** (scene-by-scene or second-by-second)
- **Visual direction column** — camera angles, b-roll, graphics, text overlays, transitions
- **Audio direction column** — VO delivery notes, music mood/tempo, sound effects, silence beats
- **On-screen text callouts** — exact copy, timing, positioning
- **CTA placement map** with rationale
- **Platform-specific formatting notes** — aspect ratio, duration compliance, safe zones, caption areas
- **Accessibility package** — closed caption script, audio description notes, caption styling
- **Thumbnail/cover frame concept** — 2 variants
- **Production notes** — talent, location, props/wardrobe, equipment, lighting
- **Estimated production complexity** (low/medium/high) with justification
- **Alternative cut guidance** — how to trim or extend the same shoot into a different length

## Reference

See `references/video-scripting-reference.md` for the full platform spec tables, script structure table, 12 hook formulas, timestamp templates by length, camera/motion vocabulary, music mood mapping, CTA placement table, and accessibility requirements.
