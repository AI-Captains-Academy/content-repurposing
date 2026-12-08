# Content Repurposing Rig

A Claude Code rig that takes one piece of source content (podcast transcript, YouTube video, blog post, or social post) and repurposes it into 8+ platform-ready content pieces. Runs in two modes: **light mode** (X thread + LinkedIn post + cold email for prospecting) and **full mode** (complete 8-piece content package with cover letter). Feed it a transcript, blog post, or video -- it analyzes the content, extracts the creator's voice, maps key themes, and generates platform-adapted content for every major channel.

Built for the "content multiplier" sales motion: repurpose the prospect's latest content without asking, send them the output, close when they see their words across 8 platforms.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/setup) CLI installed and configured
- [Git](https://git-scm.com/downloads), to copy the rig

## Setup

Copy the rig and open it in Claude Code:

```bash
git clone https://github.com/AI-Captains-Academy/content-repurposing.git
cd content-repurposing
claude
```

Then:

1. Run `/setup` to configure your branding, niche, and pricing
2. (Optional) Run `/voice [client name]` to pre-build a voice profile from writing samples
3. Run `/repurpose` to generate your first content batch

## Usage

### Repurpose content

```
/repurpose
```

You'll be asked for:
- Client name
- Source content (file path, URL, or paste)
- Mode: light or full

The rig runs a 6-agent pipeline:

1. **Content Analyzer** -- extracts key themes, talking points, quotes, and structure
2. **Voice Profiler** -- builds a detailed voice profile for platform adaptation
3. **Repurposing Strategist** -- maps themes to platforms, assigns angles
4. **Platform Writer** (x8 full, x2 light) -- writes platform-native content in the creator's voice
5. **Cover Letter Writer** -- writes a personalized outreach email (150-250 words, 3 subject lines)
6. **Quality Reviewer** (full mode only) -- validates voice consistency, platform fit, and content accuracy

Output lands in `output/<client-slug>/`. A new batch for the same client writes to the same folder and overwrites the earlier files. To keep an earlier batch, move or rename that folder first.

## What You Get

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
    cover-letter.md                # Personalized outreach (you -> prospect)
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

Light mode runs analysis + voice profiling + strategy + 2 content pieces, then produces a cold email. Send the email with the sample pieces, run full mode if the prospect responds. Give full mode the same client name and source content, and it asks whether to reuse the analysis, voice profile, and strategy. It writes the X thread and LinkedIn post again, so keep a copy of the two you sent.

## How the Sales Motion Works

1. **Find a content creator** -- podcaster, YouTuber, coach, business owner who publishes regularly
2. **Grab their latest content** -- podcast transcript, blog post, or video
3. **Run `/repurpose`** -- use light mode for initial prospecting (2 samples + cold email). If the prospect responds, run full mode for the complete 8-piece package.
4. **Send the cold email** with the sample content pieces attached
5. **Close the retainer** -- the prospect sees their own words professionally repurposed across platforms. The value is instantly obvious.

This is proof-of-work selling. You don't pitch "content repurposing services" -- you show them their content already transformed.

## Configuration

Your settings live in `config/member-profile.md` (made by `/setup`). Run `/setup` to configure, or edit directly.

## Commands

| Command | What it does |
|---------|-------------|
| `/setup` | Configure your branding, niche, and pricing |
| `/voice` | (Optional) Pre-build a voice profile from a client's writing samples |
| `/repurpose` | Repurpose content for a client |

## Credits

Inspired by the [safe-agentic-workflow](https://github.com/bybren-llc/safe-agentic-workflow) pattern by Bybren LLC.
