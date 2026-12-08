# Content Repurposing -- Multi-Platform Content Multiplier Rig

## What This Is

A multi-agent rig that takes one piece of source content (podcast transcript, YouTube video, blog post, or long-form social post) and repurposes it into 8+ platform-ready pieces. Runs in two modes:

- **Light mode**: Quick analysis + X/Twitter thread + LinkedIn post + cold email. Fewer tokens, produces a proof-of-concept for initial prospecting. Run this first to show the prospect what repurposing looks like.
- **Full mode**: Complete multi-platform content package -- X thread, LinkedIn post, Instagram carousel, email newsletter, blog post, 3 short-form video scripts, pull quotes, and audiogram highlights. Run when closing the deal.

A member provides one piece of source content (transcript, article, or post). The rig analyzes it, extracts the voice profile, maps key themes and talking points, then generates platform-adapted content for every major channel.

Members use the output to close $800-$3,000/mo retainer deals with the "content multiplier" motion: repurpose the prospect's latest content without asking, send them the output, close when they see their words across 8 platforms.

## Quick Start

- `/setup` -- Configure your branding, niche, and pricing (run once)
- `/voice` -- (Optional) Pre-build a voice profile for a client from their writing samples
- `/repurpose` -- Repurpose content for a client (you'll choose light or full mode)

## The Agent Team

| Agent | Role | When to Use |
|-------|------|-------------|
| **Content Analyzer** | Extracts key themes, talking points, quotes, structure, and voice from source content | Phase 2 of /repurpose |
| **Voice Profiler** | Builds detailed voice profile from source content + any existing brand materials | Phase 2 of /repurpose (parallel with Content Analyzer) |
| **Repurposing Strategist** | Maps themes to platforms, assigns angles, creates adaptation plan | Phase 3 of /repurpose |
| **Platform Writer** | Writes assigned platform piece in client's voice (spawned 8x for full, 2x for light) | Phase 4 of /repurpose |
| **Cover Letter Writer** | Writes personalized outreach email from member to prospect | Phase 5 of /repurpose |
| **Quality Reviewer** | **GATE**: Validates all output for quality, voice consistency, platform fit, completeness | Phase 6 of /repurpose (mandatory) |

## Context Engineering (CRITICAL)

### Rules for the Orchestrator (YOU)

1. **NEVER read skill files yourself.** Skills are for agents. They are at `.claude/skills/*/SKILL.md`.
2. **NEVER read agent definition files yourself.** Pass the agent file path in the Task prompt so the agent reads its own instructions. They are at `.claude/agents/*.md`.
3. **Pass file PATHS, not file CONTENTS** to agents. Tell the agent: "Read the file at `<path>`."
4. **Agents write directly to disk.** You do NOT receive generated content back.
5. **Track status, not content.** After an agent finishes, you need: (a) status, (b) file paths, (c) issues. NOT file contents.
6. **Quality Reviewer reads from disk.** Pass it the output directory path.
7. **For content generation, spawn ONE Platform Writer per deliverable.** Each spawn writes one file.
8. **Use max_turns on Task calls.** Content Analyzer: 12, Voice Profiler: 10, Repurposing Strategist: 12, Platform Writers: 15, Cover Letter Writer: 10, Quality Reviewer: 20.

### How to Spawn Agents (Context-Safe Pattern)

CORRECT -- agent reads its own files, writes to disk:
```
Task tool:
  subagent_type: "general-purpose"
  prompt: |
    You are the [Agent Name] for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/<agent>.md

    ## Your Task
    [Brief task description]

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - [Other inputs]: <path>

    ## Output Files (write these yourself)
    - <path-to-output>

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

WRONG -- orchestrator reads everything and pastes it in:
```
Read .claude/agents/<agent>.md          <- wastes orchestrator context
Read .claude/skills/<skill>/SKILL.md    <- wastes orchestrator context
Task tool with all that content pasted  <- doubled context usage
```

## Workflow: /repurpose

### Phase 1: Input & Planning (MANDATORY)
1. Read `config/member-profile.md` for member branding/niche. If it does not exist, tell the user to run `/setup` first and stop.
2. Collect: client name, source content (file path, URL, or pasted text), any existing brand voice notes
3. **Ask: "Light mode or full mode?"**
   - **Light**: X thread + LinkedIn post + cold email. Faster, fewer tokens. Good for initial prospecting.
   - **Full**: Complete 8+ piece content package. Good for closing retainer deals.
4. If source content is a URL, use WebFetch to retrieve it. Save the raw source content to `output/<client-slug>/source/original-content.md`.
5. Create output directory: `output/<client-slug>/` with subdirs
6. Present repurposing plan (including mode, source type, target platforms), wait for user approval
7. Save plan to `output/<client-slug>/plan.md` (include `mode: light` or `mode: full`)

### Phase 2: Analysis (both in parallel)
**Check for an earlier run first**: If `research/content-analysis.md`, `research/voice-profile.md`, and `strategy/repurposing-plan.md` all exist for this client, ask "Reuse them, or redo them?" On reuse, skip Phases 2 and 3 and go to Phase 4.

8. **Check for existing voice profile**: Look for `config/voices/<client-slug>/voice-profile.md`. If it exists, it was built from writing samples via `/voice` -- pass it to the Voice Profiler as a baseline to refine (not replace).
9. Spawn **Content Analyzer** (max_turns: 12) -- extracts themes, talking points, structure
10. Spawn **Voice Profiler** (max_turns: 10) -- builds voice profile from source content (or refines existing baseline)
11. Verify `research/content-analysis.md` and `research/voice-profile.md` exist
12. For any missing research file: re-spawn the responsible agent with max_turns: 8 and focused prompt. If still missing after retry: create a minimal placeholder noting the gap and proceed.

### Phase 3: Strategy
13. Spawn **Repurposing Strategist** (max_turns: 12) -- maps themes to platforms
14. Verify `strategy/repurposing-plan.md` exists

### Phase 4: Content Generation

- **Light mode**: Spawn only 2 Platform Writers (X thread + LinkedIn post). Skip all other content pieces. Proceed to Mode Branch.
- **Full mode**: Run full content generation below.

**Group A (parallel)** -- no dependencies:

15. Spawn **Platform Writer** x4 in parallel:
    - `content/x-thread.md` (X/Twitter thread)
    - `content/linkedin-post.md` (LinkedIn post)
    - `content/instagram-carousel.md` (Instagram carousel script)
    - `content/email-newsletter.md` (Email newsletter issue)

16. Verify Group A files exist

**Group B (parallel, after A):**

17. Spawn **Platform Writer** x4 in parallel:
    - `content/blog-post.md` (SEO-optimized blog post)
    - `content/video-scripts.md` (3 short-form video scripts)
    - `content/pull-quotes.md` (Pull quotes and graphics copy)
    - `content/audiogram-highlights.md` (Audiogram transcript highlights)

18. Verify all 8 content files exist

### Mode Branch (after Phase 4)
- If `mode: light` -> skip to **Phase L: Light Output**
- If `mode: full` -> continue to Phase 5

### Phase 5: Cover Letter
19. Spawn **Cover Letter Writer** (max_turns: 10) -- personalized outreach from member to prospect
20. Verify `sales/cover-letter.md` exists

### Phase 6: Quality Gate (MANDATORY)
21. Spawn **Quality Reviewer** (model: opus, max_turns: 20)
22. If APPROVED: proceed
23. If BLOCKED: re-spawn relevant agent(s) with QAS feedback, max 2 iterations

### Phase L: Light Output (light mode only)

Reached via Mode Branch after Phase 4. Produces cold-outreach email.

L1. Spawn **Cover Letter Writer** (max_turns: 10) for cold email:
```
Task tool:
  description: "Write cold outreach email"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Cover Letter Writer for the Content Repurposing Rig (light mode).
    Read your full instructions at: .claude/agents/cover-letter-writer.md

    ## Your Task
    Write a cold outreach email (150-250 words) with 3 subject lines.

    ## IMPORTANT: LIGHT MODE DIFFERENCES
    - Say "I repurposed your latest [podcast/post/video]" NOT "I built a complete content package"
    - Reference the 2 sample pieces (X thread + LinkedIn post) you're attaching
    - CTA: "This is what I do for clients every week -- want to see what a full repurposing package looks like?"
    - Do NOT mention the full 8-piece package, blog post, video scripts, etc.

    ## Input Files (read these yourself)
    - Member Profile: config/member-profile.md
    - Plan: output/<client-slug>/plan.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sales/cold-email.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

L2. Verify `sales/cold-email.md` exists.

L3. Generate `output/<client-slug>/README.md` with light mode file list.

L4. Report results:
```
Light mode repurposing complete for [Client Name].

Content pieces:
- X/Twitter thread: output/<client-slug>/content/x-thread.md
- LinkedIn post: output/<client-slug>/content/linkedin-post.md
Cold email: output/<client-slug>/sales/cold-email.md

Next steps:
1. Review the X thread and LinkedIn post
2. Send the cold email with the sample pieces attached
3. If the prospect responds, run /repurpose in full mode, with the same client name and source content, for the complete 8-piece package

Note: full mode can reuse this research, but it writes the X thread and
LinkedIn post again, so keep a copy of the two you send. A batch from new
source content overwrites the files in output/<client-slug>/. To keep this
batch, move or rename that folder first.
```

L5. STOP -- do NOT continue to Phase 5 or beyond.

### Phase 7: Output
24. Verify all files exist
25. Generate `output/<client-slug>/README.md`
26. Report results with next steps

## Quality Gate Checklist (Quality Reviewer Owns This)

### Voice Consistency
- [ ] All pieces sound like they came from the same person
- [ ] Tone matches the voice profile extracted from source content
- [ ] No pieces sound generic or AI-generated
- [ ] Vocabulary matches the client's actual language

### Platform Fit
- [ ] X thread follows thread formatting (numbered, hook in tweet 1, CTA in final tweet)
- [ ] LinkedIn post uses LinkedIn formatting (short paragraphs, line breaks, no hashtag spam)
- [ ] Instagram carousel has 8-10 distinct slides with captions
- [ ] Email newsletter has subject line, preview text, and clear sections
- [ ] Blog post is 800-1,200 words with SEO structure (H2s, meta description)
- [ ] Video scripts are under 60 seconds each with visual directions
- [ ] Pull quotes are punchy, standalone, shareable
- [ ] Audiogram highlights are transcript excerpts with timestamps

### Content Accuracy
- [ ] All pieces trace back to actual claims/points from the source content
- [ ] No fabricated quotes, statistics, or claims
- [ ] Key themes from source content are represented across pieces
- [ ] No contradictions between pieces

### Specificity
- [ ] Every piece references this specific client's content (not generic)
- [ ] No piece could be swapped to a different creator without editing
- [ ] Specific examples, stories, and data points from source content are used

### Cover Letter
- [ ] Written from member's perspective (first person)
- [ ] References specific content from the prospect's source material
- [ ] Mentions the specific pieces that were created
- [ ] 150-250 words with 3 subject lines, single hook focus, no pricing
- [ ] Soft CTA with member contact info

### Cross-Piece Consistency
- [ ] Core message is consistent across all platforms
- [ ] No contradictions in claims, data, or framing
- [ ] CTA language is consistent where applicable
- [ ] Client name spelled consistently

## Output Structure

```
output/<client-slug>/
  README.md                        # Table of contents + delivery checklist
  plan.md                          # Approved repurposing plan
  source/
    original-content.md            # Raw source content (saved for reference)
  research/
    content-analysis.md            # Themes, talking points, structure
    voice-profile.md               # Voice analysis and guidelines
  strategy/
    repurposing-plan.md            # Platform mapping and adaptation plan
  content/
    x-thread.md                    # X/Twitter thread (5-10 tweets)
    linkedin-post.md               # LinkedIn post
    instagram-carousel.md          # Instagram carousel (8-10 slides)
    email-newsletter.md            # Email newsletter issue
    blog-post.md                   # SEO-optimized blog post (800-1,200 words)
    video-scripts.md               # 3 short-form video scripts (<60s each)
    pull-quotes.md                 # Pull quotes and social graphics copy
    audiogram-highlights.md        # Audiogram transcript highlights
  sales/
    cover-letter.md                # Personalized outreach (member -> prospect)
```

### Light Mode Output
```
output/<client-slug>/
  README.md                        # File list + next steps
  plan.md                          # Repurposing plan (mode: light)
  source/
    original-content.md            # Raw source content
  research/
    content-analysis.md            # Themes, talking points, structure
    voice-profile.md               # Voice analysis
  strategy/
    repurposing-plan.md            # Platform mapping
  content/
    x-thread.md                    # X/Twitter thread
    linkedin-post.md               # LinkedIn post
  sales/
    cold-email.md                  # Cold outreach email + 3 subject lines
```

## Skills (Domain Knowledge)

| Skill | Location | Used By |
|-------|----------|---------|
| Platform Formats | `.claude/skills/platform-formats/SKILL.md` | Platform Writer, Repurposing Strategist |
| Voice Matching | `.claude/skills/voice-matching/SKILL.md` | Voice Profiler, Platform Writer |
| Content Adaptation | `.claude/skills/content-adaptation/SKILL.md` | Content Analyzer, Repurposing Strategist, Platform Writer |
| QAS Checklist | `.claude/skills/qas-checklist/SKILL.md` | Quality Reviewer (ONLY skill the QAS reads) |

## File Reference

| What | Where |
|------|-------|
| This file (orchestration hub) | `CLAUDE.md` |
| Commands | `.claude/commands/repurpose.md`, `setup.md`, `voice.md` |
| Agents | `.claude/agents/content-analyzer.md`, `voice-profiler.md`, `repurposing-strategist.md`, `platform-writer.md`, `cover-letter-writer.md`, `quality-reviewer.md` |
| Skills | `.claude/skills/platform-formats/`, `voice-matching/`, `content-adaptation/`, `qas-checklist/` |
| Member config | `config/member-profile.md` |
| Saved voice profiles | `config/voices/<client-slug>/voice-profile.md` |
| Output | `output/<client-slug>/` |
