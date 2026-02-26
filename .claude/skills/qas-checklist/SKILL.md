---
name: QAS Checklist (Content Repurposing)
version: 1.0.0
description: Consolidated validation criteria for the Quality Reviewer agent. Contains all quality checks, platform requirements, voice consistency rules, and common failure patterns. This is the ONLY skill file the QAS needs to read.
---

# QAS Checklist -- Content Repurposing

This file contains everything you need to validate a content repurposing batch. You do NOT need to read the individual domain skill files (platform-formats, voice-matching, content-adaptation). All validation criteria are consolidated here.

## Reading Strategy (CRITICAL)

Read output files in this priority order to manage your turn budget:
1. **Voice profile first**: `research/voice-profile.md` (your reference for all voice checks)
2. **Content pieces second**: `content/*.md` (the deliverables that ship)
3. **Sales files**: `sales/cover-letter.md` or `sales/cold-email.md`
4. **Strategy for reference**: `strategy/repurposing-plan.md`, `research/content-analysis.md`
5. **Source content last**: `source/original-content.md` (for quote verification)

Use Grep before deep reading:
- `Grep for "[VERIFY]" in content/` -- catches unverified claims
- `Grep for "[PLACEHOLDER]" in content/` -- catches unfilled placeholders
- `Grep for "BRACKET" in content/` -- catches leftover instruction brackets

---

## Voice Consistency Checks (Priority #1)

Voice consistency is the single most important quality signal. If pieces sound like different people wrote them, the batch fails.

- [ ] All pieces sound like they came from the same person
- [ ] Tone matches voice profile across all dimensions (formality, energy, warmth, authority, humor)
- [ ] Signature phrases from voice profile are used where natural (not forced)
- [ ] Words on the "avoid list" are NOT used anywhere
- [ ] Reading level is consistent with the voice profile
- [ ] No pieces sound generic, corporate, or obviously AI-generated
- [ ] Per-platform adaptations follow the voice profile's guidance (e.g., LinkedIn slightly more professional, email more intimate)
- [ ] No "corporate drift" in the second half of longer pieces (blog post, email)

**Red flags**:
- "Furthermore", "In conclusion", "It is important to note" -- corporate language a casual creator wouldn't use
- Sudden shift in sentence length patterns
- Loss of signature phrases in later pieces
- Perfect grammar where the creator uses casual, imperfect language

---

## Platform-Specific Checks

### X/Twitter Thread
- [ ] Hook tweet grabs attention (bold claim, surprising stat, or contrarian take)
- [ ] 5-10 tweets
- [ ] Each tweet under 280 characters (count carefully)
- [ ] Thread builds logically (each tweet adds new value)
- [ ] Final tweet has clear CTA (follow, repost, engage)
- [ ] No hashtags except possibly in the final tweet
- [ ] No tweet is just a transition ("Let me explain..." on its own is wasted)
- [ ] Content traces back to actual source material

### LinkedIn Post
- [ ] Opening lines hook before "see more" truncation (~first 2 lines)
- [ ] Short paragraphs with line breaks between them (LinkedIn formatting)
- [ ] Professional angle appropriate for the platform
- [ ] 1,000-1,500 characters (sweet spot for engagement)
- [ ] 3-5 relevant hashtags at the bottom (not inline)
- [ ] CTA drives comments or engagement
- [ ] No links in the post body (mention "link in comments" if needed)

### Instagram Carousel
- [ ] 8-10 slides with distinct content per slide
- [ ] Cover slide has bold, attention-grabbing headline (5-8 words max)
- [ ] Each slide has headline + brief body (not walls of text)
- [ ] Final slide has clear CTA (save/share/follow)
- [ ] Caption is conversational with CTA and hashtags (15-20)
- [ ] Visual direction notes included for each slide
- [ ] Text would be readable on mobile without zooming

### Email Newsletter
- [ ] Subject line 40-60 characters
- [ ] Preview text 90-140 characters, does NOT repeat subject line
- [ ] Personal, intimate tone (subscriber relationship, not broadcast)
- [ ] 400-800 words
- [ ] Clear CTA (reply, click, share, or implement)
- [ ] Sign-off matches voice profile
- [ ] One primary idea per issue (not a content roundup)

### Blog Post
- [ ] SEO-optimized title (50-65 characters)
- [ ] Meta description (150-160 characters) includes target keyword
- [ ] 800-1,200 words
- [ ] Proper H2 structure (3-4 sections minimum)
- [ ] Target keywords used naturally (no keyword stuffing)
- [ ] Introduction hooks the reader and sets up the thesis
- [ ] Conclusion has CTA
- [ ] Paragraphs are 2-4 sentences (no walls of text)

### Video Scripts (3 required)
- [ ] Each script under 60 seconds when read aloud (~150 words max per script)
- [ ] Hook in first 3 seconds of each script
- [ ] Visual direction notes included
- [ ] Text overlay suggestions included
- [ ] CTA at end of each script
- [ ] Scripts work as standalone pieces (no context from other scripts needed)
- [ ] Three DIFFERENT talking points (not the same idea three ways)

### Pull Quotes
- [ ] All quotes are EXACT phrases from source content (verify against source)
- [ ] 5-8 quotes included
- [ ] Platform and visual style suggestions per quote
- [ ] Mix of short (under 10 words) and medium (10-25 words)
- [ ] Attribution included on every quote
- [ ] Each quote makes sense without context (standalone test)

### Audiogram Highlights
- [ ] Transcript excerpts are 30-60 seconds of speech
- [ ] 4-6 highlights selected
- [ ] Each has explanation of why it was selected
- [ ] Quick clips (under 15 seconds) included
- [ ] Timestamps included where available
- [ ] Excerpts are EXACT transcript passages (not paraphrased)

---

## Content Accuracy Checks

- [ ] All pieces trace back to actual claims/points from the source content
- [ ] No fabricated quotes (spot-check at least 3 "exact quotes" against source)
- [ ] No fabricated statistics or data points
- [ ] No claims that go beyond what the source content states
- [ ] No exaggeration of the creator's original claims
- [ ] [VERIFY] markers either resolved or clearly flagged for the member
- [ ] No misattribution (quote assigned to wrong person)

---

## Cover Letter Checks

- [ ] Written from member's perspective (first person, "I listened to...", "I repurposed...")
- [ ] References specific content from the prospect's source material (not generic)
- [ ] Mentions the specific pieces that were created
- [ ] 150-250 words
- [ ] 3 subject line options (proof hook, gap hook, curiosity hook)
- [ ] Single hook focus (content stuck on one platform)
- [ ] No pricing mentioned
- [ ] No corporate filler phrases ("I hope this finds you well", "I was amazed by your incredible content")
- [ ] Soft CTA with member contact info (name/email from member profile)
- [ ] Tone matches member's niche from profile

---

## Cross-Piece Consistency

- [ ] Core message is consistent across all platforms (no contradictions)
- [ ] Same terminology for key concepts (don't call it "content strategy" on LinkedIn and "posting plan" on X)
- [ ] Client/creator name spelled consistently everywhere
- [ ] No piece references another piece ("as I said in my LinkedIn post")
- [ ] Each piece can stand alone (no "see my other post for context")
- [ ] CTA language is consistent where applicable

---

## Common Failure Patterns (Grep for These)

| Pattern | What It Means | How to Check |
|---------|--------------|--------------|
| `[VERIFY]` in content files | Unverified claim needs checking | `Grep for "[VERIFY]" in content/` |
| `[PLACEHOLDER]` in content files | Unfilled template element | `Grep for "[PLACEHOLDER]" in content/` |
| `[` followed by ALL CAPS in content | Instruction bracket not removed | `Grep for "\[[A-Z]" in content/` |
| "Furthermore" or "In conclusion" | Corporate voice creep | `Grep for "Furthermore\|In conclusion\|It is important" in content/` |
| Same first sentence across files | Copy-paste between platforms | Compare opening lines of all content/*.md files |
| Quotes not in source | Fabricated quote | Cross-reference pull-quotes.md against source/original-content.md |

---

## Severity Levels

- **CRITICAL**: Must fix. Fabricated quotes, voice that sounds nothing like the creator, platform format violations (over character limit, wrong structure), missing required files, factual errors.
- **IMPORTANT**: Should fix. Voice drift (mostly right but some sections feel off), generic phrasing that could apply to any creator, weak hooks, missing platform-specific elements (no hashtags on LinkedIn, no visual direction on carousel).

Do NOT flag minor stylistic preferences. Focus on the top 5-10 most impactful issues.

---

## Quick Reference: What Must Exist

### Full Mode
- `content/x-thread.md`
- `content/linkedin-post.md`
- `content/instagram-carousel.md`
- `content/email-newsletter.md`
- `content/blog-post.md`
- `content/video-scripts.md`
- `content/pull-quotes.md`
- `content/audiogram-highlights.md`
- `sales/cover-letter.md`

### Light Mode
- `content/x-thread.md`
- `content/linkedin-post.md`
- `sales/cold-email.md`
