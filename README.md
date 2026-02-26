# Content Repurposing Rig

A Claude Code rig that takes one piece of source content (podcast transcript, YouTube video, blog post, or social post) and repurposes it into 8+ platform-ready content pieces. Runs in two modes: **light mode** (X thread + LinkedIn post + cold email for prospecting) and **full mode** (complete 8-piece content package with cover letter). Feed it a transcript, blog post, or video -- it analyzes the content, extracts the creator's voice, maps key themes, and generates platform-adapted content for every major channel.

Built for the "content multiplier" sales motion: repurpose the prospect's latest content without asking, send them the output, close when they see their words across 8 platforms.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed and configured

## Setup

1. Clone this repo
2. Open the `content-repurposing/` directory in Claude Code
3. Run `/setup` to configure your branding, niche, and pricing
4. (Optional) Run `/voice [client name]` to pre-build a voice profile from writing samples
5. Run `/repurpose` to generate your first content batch

## Usage

### Repurpose content

```
/repurpose
```

You'll be asked for:
- Client name
- Source content (file path, URL, or paste)
- Target platforms (all or custom selection)
- Mode: light or full

The rig runs a 6-agent pipeline:

1. **Content Analyzer** -- extracts key themes, talking points, quotes, and structure
2. **Voice Profiler** -- builds a detailed voice profile for platform adaptation
3. **Repurposing Strategist** -- maps themes to platforms, assigns angles
4. **Platform Writer** (x8 full, x2 light) -- writes platform-native content in the creator's voice
5. **Cover Letter Writer** -- writes a personalized outreach email (150-250 words, 3 subject lines)
6. **Quality Reviewer** -- validates voice consistency, platform fit, and content accuracy

Output lands in `output/<client-slug>/`.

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

Light mode runs analysis + voice profiling + strategy + 2 content pieces, then produces a cold email. Send the email with the sample pieces, run full mode if the prospect responds.

## How the Sales Motion Works

1. **Find a content creator** -- podcaster, YouTuber, coach, business owner who publishes regularly
2. **Grab their latest content** -- podcast transcript, blog post, or video
3. **Run `/repurpose`** -- use light mode for initial prospecting (2 samples + cold email). If the prospect responds, run full mode for the complete 8-piece package.
4. **Send the cold email** with the sample content pieces attached
5. **Close the retainer** -- the prospect sees their own words professionally repurposed across platforms. The value is instantly obvious.

This is proof-of-work selling. You don't pitch "content repurposing services" -- you show them their content already transformed.

## Configuration

Your settings live in `config/member-profile.md`. Run `/setup` to configure, or edit directly.

## Commands

| Command | What it does |
|---------|-------------|
| `/setup` | Configure your branding, niche, and preferences |
| `/voice` | (Optional) Pre-build a voice profile from a client's writing samples |
| `/repurpose` | Repurpose content for a client |
