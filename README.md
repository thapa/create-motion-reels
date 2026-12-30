# Motion Reels Studio

A skill for Claude Code that plans Instagram Reels for websites, Shopify stores, apps and product customisers.

Give it a topic and it writes:

- three different ideas, with one recommended
- a full timed script for that idea (about 25 seconds, vertical), with the exact on-screen words
- three alternative hooks
- a list of what to record or make
- short editing notes

It writes the plan only. It does not make or publish the video.

## Install

Mac, Linux or Git Bash:

```bash
git clone https://github.com/thapa/create-motion-reels.git ~/.claude/skills/create-motion-reels
```

Windows PowerShell:

```powershell
git clone https://github.com/thapa/create-motion-reels.git "$HOME\.claude\skills\create-motion-reels"
```

Then start a new Claude Code session.

## Use

Type `/create-motion-reels` and your topic, or just ask:

- "Ideas and script for a Reel about my Shopify store"
- "Make a website showcase Reel, 20 seconds"
- "Only ideas, let me choose first"

## Update

```bash
git -C ~/.claude/skills/create-motion-reels pull
```
