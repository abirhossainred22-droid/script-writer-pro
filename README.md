# Script Writer Pro

A skill for [Claude](https://claude.com) that helps you write scripts people stop for and then finish. It covers hooks, story structure, pacing and fact-checking for short-form video, YouTube, talks, posts, emails and ads.

**[Download the skill (zip)](https://github.com/abirhossainred22-droid/script-writer-pro/releases/latest/download/script-writer-pro.zip)**

## Install

### Claude app or claude.ai

1. Download [script-writer-pro.zip](https://github.com/abirhossainred22-droid/script-writer-pro/releases/latest/download/script-writer-pro.zip). Keep it zipped. If your browser unzips it automatically, compress the `script-writer-pro` folder again.
2. In Claude, open **Customize > Skills**.
3. Click **+**, then **+ Create skill**, then **Upload a skill**, and choose the zip.
4. Make sure the skill is switched on.

Skills need code execution to be enabled in your Claude settings. On a Team or Enterprise plan, an owner may need to allow skills first. Menu names can change; see [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) for the current steps.

### Claude Code (Mac or Linux)

```bash
git clone https://github.com/abirhossainred22-droid/script-writer-pro.git
mkdir -p ~/.claude/skills
cp -R script-writer-pro/script-writer-pro ~/.claude/skills/
```

On Windows, unzip the download and put the `script-writer-pro` folder in `%USERPROFILE%\.claude\skills\`.

The finished path should be `~/.claude/skills/script-writer-pro/SKILL.md`. Start a new Claude Code session if the skill doesn't show up.

## Use it

Ask for a script in your own words, and Claude picks up the skill when it fits:

- "Write a 60-second Reel script about why most people quit the gym in February."
- "Give me 10 hooks for a video about saving money on groceries."
- "Review this script and tell me where viewers will drop off."
- "Turn this story into a YouTube intro."

In Claude Code you can also call it directly:

```text
/script-writer-pro write a 30-second TikTok script about cold brew
```

You'll get better scripts if you include your audience, platform, length, goal and any real facts or results you want to use.

## What you get back

For a full script, Claude delivers:

1. The angle, and why it was chosen
2. A five-line story outline
3. The top 3 of 10 drafted hooks, with on-screen text, spoken line and visual for the winner
4. The script as a table: time, voiceover, on-screen text and visuals
5. Three alternative hooks
6. A fact-check table for any factual claims
7. Notes on assumptions and details you need to fill in

## What's inside

| File | What it covers |
|---|---|
| [`SKILL.md`](script-writer-pro/SKILL.md) | The main process: brief, story, hook, opening, body, ending, polish and a final checklist |
| [`references/hooks.md`](script-writer-pro/references/hooks.md) | Hook psychology, the 4 S's, text, spoken and visual hooks, power words, hook bank |
| [`references/frameworks.md`](script-writer-pro/references/frameworks.md) | Story frameworks, the addiction loop, loop chains, common mistakes, worked example |
| [`references/workflow.md`](script-writer-pro/references/workflow.md) | Word counts, script structure, pattern-interrupt timing, 3-Pass Fact Check, tracking results |

The skill is only text instructions. It contains no scripts or programs.

## Good to know

- Claude can still get facts wrong. Open the sources yourself before you publish, especially for claims in the hook.
- No script can guarantee views.

## Credits

This skill summarizes ideas taught by Kallaway, Philipp Humm, Tim Runia, Seo Brothers and FXJ Studio. Links to the original videos and pages are in the [Sources section](script-writer-pro/SKILL.md#sources). Please support their work. This project isn't affiliated with or endorsed by them or by Anthropic.
