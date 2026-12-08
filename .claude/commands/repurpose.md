# /repurpose -- Repurpose Content Across Platforms

Take one piece of source content and generate platform-ready content pieces for multiple channels. Choose light mode (X thread + LinkedIn post + cold email for prospecting) or full mode (8+ piece content package).

## Before Anything Else

If `config/member-profile.md` does not exist, tell the user "Run /setup first. It saves your branding and niche, which every repurposing batch uses." and stop. Do not ask for any input below.

## Input: $ARGUMENTS

If no arguments provided, ask the user for:
1. **Client name**: The content creator or business name
2. **Source content**: One of:
   - File path to a transcript, blog post, or article
   - URL to a blog post, podcast page, or YouTube video
   - "paste" (user will paste the content directly)
3. **Mode**: Light or Full?
   - **Light**: X thread + LinkedIn post + cold email (~5 min, fewer tokens). Good for initial prospecting.
   - **Full**: Complete 8-piece content package (~12-15 min). Good for closing retainer deals.
4. **Brand voice notes** (optional): Any existing brand guidelines or voice notes the client has shared

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- Do NOT read agent or skill files yourself
- Pass file PATHS to agents, not contents
- Agents write to disk directly
- You track status and file paths only

## Pipeline

### Phase 1: Input & Planning

1. Read `config/member-profile.md` for member branding and niche
2. Collect client details (from $ARGUMENTS or by asking)
3. Create a URL-safe client slug from the client name (lowercase, hyphens, no special chars)
4. Retrieve source content:
   - If file path: Read and save to `output/<client-slug>/source/original-content.md`
   - If URL: Use WebFetch to retrieve, save to `output/<client-slug>/source/original-content.md`
   - If "paste": Ask user to paste, save to `output/<client-slug>/source/original-content.md`
5. Create output directory structure:
   ```
   output/<client-slug>/
     source/
     research/
     strategy/
     content/
     sales/
   ```
6. Present a brief repurposing plan to the user:
   - Client: [name]
   - Source: [content type and title/topic]
   - Mode: [light / full]
   - Target platforms: [full: all 8 / light: all 8 planned, X thread and LinkedIn post written now]
   - Approach: [brief description of repurposing direction]
7. Wait for user approval before proceeding
8. Save the approved plan to `output/<client-slug>/plan.md` (include mode, platforms, brand voice notes)

### Phase 2: Analysis (parallel)

**Check for an earlier run**: Check if all three of these files exist from an earlier run for this client:
- `output/<client-slug>/research/content-analysis.md`
- `output/<client-slug>/research/voice-profile.md`
- `output/<client-slug>/strategy/repurposing-plan.md`

If all three exist, ask the user: "I found research and strategy from an earlier run for this client. Reuse them, or redo them? Choose redo if the source content is new."
- **Reuse**: skip Phase 2 and Phase 3. Go straight to Phase 4, which writes every content piece for the mode again.
- **Redo**: continue below. The new files replace the old ones.

If any of the three is missing, continue below without asking.

**Before spawning**: Check if `config/voices/<client-slug>/voice-profile.md` exists. This is a pre-built voice profile from `/voice`. If it exists, pass it to the Voice Profiler as a baseline.

9. Spawn **Content Analyzer** and **Voice Profiler** in parallel:

Content Analyzer:
```
Task tool:
  description: "Analyze source content"
  subagent_type: "general-purpose"
  max_turns: 12
  prompt: |
    You are the Content Analyzer for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/content-analyzer.md

    ## Your Task
    Analyze the source content to extract key themes, talking points, quotes, and structure.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Source Content: output/<client-slug>/source/original-content.md

    ## Output Files (write these yourself)
    - output/<client-slug>/research/content-analysis.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Voice Profiler (if NO existing voice profile):
```
Task tool:
  description: "Build voice profile"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Voice Profiler for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/voice-profiler.md

    ## Your Task
    Analyze the source content to build a detailed voice profile for platform adaptation.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Source Content: output/<client-slug>/source/original-content.md

    ## Output Files (write these yourself)
    - output/<client-slug>/research/voice-profile.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Voice Profiler (if existing voice profile EXISTS at `config/voices/<client-slug>/voice-profile.md`):
```
Task tool:
  description: "Refine voice profile"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Voice Profiler for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/voice-profiler.md

    ## Your Task
    Refine an existing voice profile using the source content for this batch.
    A baseline voice profile was built from separate writing samples via /voice.
    Use it as your starting point and confirm/refine with the source content.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Source Content: output/<client-slug>/source/original-content.md
    - Existing Voice Profile (BASELINE): config/voices/<client-slug>/voice-profile.md

    ## IMPORTANT
    - The existing profile was built from multiple writing samples -- treat it as high-confidence
    - Use the source content to CONFIRM, REFINE, or ADD NUANCE -- not to start over
    - Note which patterns are confirmed and which are new discoveries

    ## Output Files (write these yourself)
    - output/<client-slug>/research/voice-profile.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Baseline used: yes
    - Issues: [any problems encountered]
```

10. Verify `research/content-analysis.md` and `research/voice-profile.md` exist.
    - For any missing file: re-spawn the responsible agent with `max_turns: 8` and focused recovery prompt.

### Phase 3: Strategy

11. Spawn **Repurposing Strategist**:

```
Task tool:
  description: "Plan repurposing strategy"
  subagent_type: "general-purpose"
  max_turns: 12
  prompt: |
    You are the Repurposing Strategist for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/repurposing-strategist.md

    ## Your Task
    Design the content adaptation plan -- map themes to platforms, assign angles.

    ## Input Files (read these yourself)
    - Plan: output/<client-slug>/plan.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md

    ## Output Files (write these yourself)
    - output/<client-slug>/strategy/repurposing-plan.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

12. Verify `strategy/repurposing-plan.md` exists.
    - If MISSING: re-spawn with `max_turns: 8` and focused recovery prompt.

### Phase 4: Content Generation

**Light mode**: Spawn only 2 Platform Writers (X thread + LinkedIn post). Skip Groups A and B. Proceed to Mode Branch after verifying both files.

**Full mode**: Run full content generation below.

**Group A (parallel)** -- no dependencies:

13. Spawn **Platform Writer** x4 in parallel:

X/Twitter thread:
```
Task tool:
  description: "Write X/Twitter thread"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Platform Writer for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/platform-writer.md

    ## Your Task
    Write an X/Twitter thread (5-10 tweets).

    ## Input Files (read these yourself)
    - Repurposing Plan: output/<client-slug>/strategy/repurposing-plan.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Source Content: output/<client-slug>/source/original-content.md

    ## Output Files (write these yourself)
    - output/<client-slug>/content/x-thread.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

LinkedIn post:
```
Task tool:
  description: "Write LinkedIn post"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Platform Writer for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/platform-writer.md

    ## Your Task
    Write a LinkedIn post (narrative or listicle format).

    ## Input Files (read these yourself)
    - Repurposing Plan: output/<client-slug>/strategy/repurposing-plan.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Source Content: output/<client-slug>/source/original-content.md

    ## Output Files (write these yourself)
    - output/<client-slug>/content/linkedin-post.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Instagram carousel:
```
Task tool:
  description: "Write Instagram carousel"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Platform Writer for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/platform-writer.md

    ## Your Task
    Write an Instagram carousel script (8-10 slides with captions).

    ## Input Files (read these yourself)
    - Repurposing Plan: output/<client-slug>/strategy/repurposing-plan.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Source Content: output/<client-slug>/source/original-content.md

    ## Output Files (write these yourself)
    - output/<client-slug>/content/instagram-carousel.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Email newsletter:
```
Task tool:
  description: "Write email newsletter"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Platform Writer for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/platform-writer.md

    ## Your Task
    Write an email newsletter issue.

    ## Input Files (read these yourself)
    - Repurposing Plan: output/<client-slug>/strategy/repurposing-plan.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Source Content: output/<client-slug>/source/original-content.md

    ## Output Files (write these yourself)
    - output/<client-slug>/content/email-newsletter.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

14. Verify all Group A files exist.
    - For any missing file: re-spawn with `max_turns: 10` and focused recovery prompt.

**Group B (parallel, after A):**

15. Spawn **Platform Writer** x4 in parallel:

Blog post:
```
Task tool:
  description: "Write blog post"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Platform Writer for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/platform-writer.md

    ## Your Task
    Write an SEO-optimized blog post (800-1,200 words).

    ## Input Files (read these yourself)
    - Repurposing Plan: output/<client-slug>/strategy/repurposing-plan.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Source Content: output/<client-slug>/source/original-content.md

    ## Output Files (write these yourself)
    - output/<client-slug>/content/blog-post.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Video scripts:
```
Task tool:
  description: "Write video scripts"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Platform Writer for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/platform-writer.md

    ## Your Task
    Write 3 short-form video scripts (under 60 seconds each) for YouTube Shorts / TikTok / Reels.

    ## Input Files (read these yourself)
    - Repurposing Plan: output/<client-slug>/strategy/repurposing-plan.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Source Content: output/<client-slug>/source/original-content.md

    ## Output Files (write these yourself)
    - output/<client-slug>/content/video-scripts.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Pull quotes:
```
Task tool:
  description: "Extract pull quotes"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Platform Writer for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/platform-writer.md

    ## Your Task
    Extract and format pull quotes for social media graphics and text overlays.

    ## Input Files (read these yourself)
    - Repurposing Plan: output/<client-slug>/strategy/repurposing-plan.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Source Content: output/<client-slug>/source/original-content.md

    ## Output Files (write these yourself)
    - output/<client-slug>/content/pull-quotes.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

Audiogram highlights:
```
Task tool:
  description: "Select audiogram highlights"
  subagent_type: "general-purpose"
  max_turns: 15
  prompt: |
    You are the Platform Writer for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/platform-writer.md

    ## Your Task
    Select and format the best transcript moments for audiogram clips and quick clips.

    ## Input Files (read these yourself)
    - Repurposing Plan: output/<client-slug>/strategy/repurposing-plan.md
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Source Content: output/<client-slug>/source/original-content.md

    ## Output Files (write these yourself)
    - output/<client-slug>/content/audiogram-highlights.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

16. Verify all 8 content files exist.
    - For any missing file: re-spawn with `max_turns: 10` and focused recovery prompt.

### Mode Branch (after Phase 4)
- If `mode: light` -> skip to **Phase L: Light Output**
- If `mode: full` -> continue to Phase 5

### Phase 5: Cover Letter

17. Spawn **Cover Letter Writer**:

```
Task tool:
  description: "Write sales cover letter"
  subagent_type: "general-purpose"
  max_turns: 10
  prompt: |
    You are the Cover Letter Writer for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/cover-letter-writer.md

    ## Your Task
    Write a personalized sales cover letter from the member to the prospect.

    ## Input Files (read these yourself)
    - Member Profile: config/member-profile.md
    - Plan: output/<client-slug>/plan.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Repurposing Plan: output/<client-slug>/strategy/repurposing-plan.md

    ## Output Files (write these yourself)
    - output/<client-slug>/sales/cover-letter.md

    ## Return Format
    Return ONLY:
    - Status: SUCCESS or FAILED
    - Files created: [list of paths]
    - Issues: [any problems encountered]
```

18. Verify `sales/cover-letter.md` exists.

### Phase 6: Quality Gate (MANDATORY)

19. Spawn **Quality Reviewer**:

```
Task tool:
  description: "QA review all output"
  subagent_type: "general-purpose"
  model: "opus"
  max_turns: 20
  prompt: |
    You are the Quality Reviewer (QAS) for the Content Repurposing Rig.
    Read your full instructions at: .claude/agents/quality-reviewer.md

    ## Your Task
    Review ALL output files for voice consistency, platform fit, content accuracy, and completeness.

    ## Files to Review (read these yourself)
    - Content files: output/<client-slug>/content/ (all .md files)
    - Voice Profile: output/<client-slug>/research/voice-profile.md
    - Content Analysis: output/<client-slug>/research/content-analysis.md
    - Source Content: output/<client-slug>/source/original-content.md
    - Repurposing Plan: output/<client-slug>/strategy/repurposing-plan.md
    - Cover Letter: output/<client-slug>/sales/cover-letter.md
    - Member Profile: config/member-profile.md

    ## Return Format
    Return:
    ## QAS REVIEW: APPROVED (or BLOCKED)
    [If BLOCKED: list specific issues with file paths]
    [If APPROVED: one-line summary per file]
```

20. If **APPROVED**: proceed to Phase 7.
21. If **BLOCKED**: Re-spawn the relevant agent(s) with the specific issues from QAS. Include the QAS feedback in the task prompt so the agent knows what to fix. Maximum 2 re-review iterations. If still blocked after 2 iterations, report the remaining issues to the user.

### Phase L: Light Output (light mode only)

Reached via Mode Branch after Phase 4.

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
    - Say "I repurposed your latest [podcast/video/post]" NOT "I built a complete content package"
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

L3. Generate `output/<client-slug>/README.md`:
```markdown
# Light Mode Repurposing: [Client Name]

Generated by [Member Name] using Content Repurposing Rig (light mode)

## Files
| File | Description |
|------|-------------|
| `content/x-thread.md` | X/Twitter thread (5-10 tweets) |
| `content/linkedin-post.md` | LinkedIn post |
| `sales/cold-email.md` | Cold outreach email with 3 subject lines |

## Next Steps
1. Review the X thread and LinkedIn post for accuracy
2. Send the cold email with the sample pieces attached
3. If the prospect responds, run /repurpose in full mode, with the same client name and source content, for the complete 8-piece package

## Research Data
Research and voice analysis saved in `research/` and `strategy/` for full mode upgrade. Full mode writes the X thread and LinkedIn post again, so keep a copy of the two you send.
```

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

22. Verify all files exist in `output/<client-slug>/`:
    - `source/original-content.md`
    - `research/content-analysis.md`
    - `research/voice-profile.md`
    - `strategy/repurposing-plan.md`
    - `content/x-thread.md`
    - `content/linkedin-post.md`
    - `content/instagram-carousel.md`
    - `content/email-newsletter.md`
    - `content/blog-post.md`
    - `content/video-scripts.md`
    - `content/pull-quotes.md`
    - `content/audiogram-highlights.md`
    - `sales/cover-letter.md`

23. Generate `output/<client-slug>/README.md`:

```markdown
# Content Repurposing Package: [Client Name]

Generated by [Member Name] using Content Repurposing Rig

## Source Content
- Type: [podcast / blog post / video / etc.]
- Title: [if available]

## Deliverables

| File | Description | Platform |
|------|-------------|----------|
| `content/x-thread.md` | Thread (5-10 tweets) | X/Twitter |
| `content/linkedin-post.md` | Professional post | LinkedIn |
| `content/instagram-carousel.md` | Carousel script (8-10 slides) | Instagram |
| `content/email-newsletter.md` | Newsletter issue | Email |
| `content/blog-post.md` | SEO-optimized article (800-1,200 words) | Blog |
| `content/video-scripts.md` | 3 short-form scripts (<60s each) | YouTube Shorts / TikTok / Reels |
| `content/pull-quotes.md` | Shareable quotes for graphics | All platforms |
| `content/audiogram-highlights.md` | Audio clip selections | Podcast platforms / Stories |
| `sales/cover-letter.md` | Personalized outreach email | Email to prospect |

## Client Delivery Checklist

- [ ] Review all content pieces for accuracy and voice
- [ ] Replace any [PLACEHOLDER] or [VERIFY] content
- [ ] Post X thread (schedule via Buffer, Typefully, or native)
- [ ] Post LinkedIn article
- [ ] Create Instagram carousel graphics (use slide scripts as text)
- [ ] Schedule email newsletter (copy into your email platform)
- [ ] Publish blog post (copy into CMS)
- [ ] Record or produce short-form videos (use scripts as guides)
- [ ] Create quote graphics (use pull quotes with Canva or similar)
- [ ] Create audiogram clips (use highlights with Headliner, Descript, or similar)
- [ ] Review and personalize the cover letter (`sales/cover-letter.md`)
- [ ] Send prospect the cover letter + sample content pieces
```

24. Report results to the user:

```
Content repurposing complete for [Client Name].

8 content pieces generated:
- X thread: output/<client-slug>/content/x-thread.md
- LinkedIn post: output/<client-slug>/content/linkedin-post.md
- Instagram carousel: output/<client-slug>/content/instagram-carousel.md
- Email newsletter: output/<client-slug>/content/email-newsletter.md
- Blog post: output/<client-slug>/content/blog-post.md
- Video scripts (3): output/<client-slug>/content/video-scripts.md
- Pull quotes: output/<client-slug>/content/pull-quotes.md
- Audiogram highlights: output/<client-slug>/content/audiogram-highlights.md

Cover letter: output/<client-slug>/sales/cover-letter.md

Next steps:
1. Review all content pieces for accuracy and voice
2. Replace any [PLACEHOLDER] or [VERIFY] content
3. Send the prospect the cover letter with sample content attached
4. Start posting and scheduling content across platforms

Note: a new /repurpose run for [Client Name] overwrites the files in
output/<client-slug>/. To keep this batch, move or rename that folder first.
```
