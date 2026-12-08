# /setup -- Member Customization Wizard

Walk the member through configuring their Content Repurposing instance. Fills out `config/member-profile.md` with their business details, niche, and pricing.

## Input: $ARGUMENTS

No arguments expected. This is an interactive wizard.

## Context Rules (MANDATORY)

Follow the Context Engineering rules in CLAUDE.md:
- This command runs directly (no agent spawning needed)
- Write the completed profile to `config/member-profile.md`

## Pipeline

### Step 1: Welcome

Tell the member:

```
Welcome to Content Repurposing setup.

I'll ask you a few questions to configure your branding, niche, and pricing.
This only needs to be done once -- your settings will be used for every
repurposing batch you run.
```

### Step 2: Collect Information

Ask the member for the following information. Use AskUserQuestion where appropriate for choices. Collect in this order:

**Your Business**
1. What's your business or agency name?
2. What's your name?
3. What's your website URL?
4. What's your contact email?

**Your Niche**
5. What industry do you primarily serve? (e.g., podcasters, coaches, YouTubers, creators, agencies, general)
6. What terms do your prospects use? (niche-specific language)
7. What are the common pain points in this niche?

**Your Service Packaging**
8. What do you charge per content batch (1 piece repurposed)? (e.g., $350)
9. What do you charge for a weekly retainer (4 batches/mo)? (e.g., $1,200/mo)
10. What do you charge for full repurposing + scheduling? (e.g., $2,500/mo)

### Step 3: Write Profile

Write the completed profile to `config/member-profile.md`:

```markdown
# Member Profile

## Your Business
- Business name: [answer]
- Your name: [answer]
- Website: [answer]
- Email: [answer]

## Your Niche
- Target industry: [answer]
- Niche-specific language: [answer]
- Common pain points in this niche: [answer]

## Your Service Packaging
- Single batch price: [answer]
- Weekly retainer price: [answer]
- Full repurposing + scheduling price: [answer]
```

### Step 4: Confirm

Tell the member:

```
Setup complete. Your profile is saved at config/member-profile.md.

You can edit it anytime. Next steps:

  /repurpose  -- Generate your first content batch
  /voice      -- (Optional) Pre-build a voice profile for a client
                 by analyzing their writing samples. This gives
                 /repurpose a head start on matching their tone.

Note: Tool permissions are pre-configured in .claude/settings.json.
Depending on your Claude Code permission mode, you may still be asked
to approve file writes during repurposing runs.
```
