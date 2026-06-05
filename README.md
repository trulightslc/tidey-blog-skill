# Tidey Ocean Foundation — Blog Creator Skill

A Claude Code skill that writes science-grounded, mission-driven blog posts for [Tidey Ocean Foundation](https://tideyocean.org) and publishes them to the site by updating `data/blog-posts.json` in the repo.

---

## What this does

When you invoke `/tidey-blog-creator` in Claude Code, it:

1. Identifies the next post topic from a content plan (or you propose one)
2. Researches the science, finds peer-reviewed sources, and checks existing posts
3. Writes a 1,600 to 2,000 word post through an 8-pass quality system (outline, draft, burstiness, AI-pattern cleanup, human bookends, conversion, final check)
4. Reviews the draft for AI-sounding language and fabricated claims using a shared rubric
5. Assembles the JSON entry and prepends it to `data/blog-posts.json`
6. Runs a local build to confirm the post renders, then walks through the commit and push

The skill enforces the Tidey voice: specific operational data, no NGO platitudes, every scientific claim cited by journal and year.

---

## Requirements

- [Claude Code](https://claude.ai/code) installed and running
- Access to the `tidey-ocean` GitHub repo cloned locally at `~/code/tidey-ocean/`
- (Optional) [Codex CLI](https://github.com/openai/codex) for the pre-publish code review step

---

## Installation

Clone this repo directly into your Claude Code skills directory:

```bash
git clone https://github.com/trulightslc/tidey-blog-skill.git ~/.claude/skills-import/tidey-blog

# Then copy the three skill folders into your skills directory:
cp -r ~/.claude/skills-import/tidey-blog/tidey-blog-creator ~/.claude/skills/
cp -r ~/.claude/skills-import/tidey-blog/blog-engine ~/.claude/skills/
cp -r ~/.claude/skills-import/tidey-blog/blog-review ~/.claude/skills/
```

If you already have `blog-engine` or `blog-review` installed from a previous setup, skip copying those — the versions here are the same.

Restart Claude Code after installing. The skill appears as `/tidey-blog-creator` in your skill list.

---

## Folder layout

```
tidey-blog-skill/
├── tidey-blog-creator/
│   └── SKILL.md          ← main skill: Tidey brand profile and steps
├── blog-engine/
│   └── writing-engine.md ← shared 8-pass writing system (dependency)
└── blog-review/
    └── references/
        └── blog-review-rubric.md ← pre-publish review rubric (dependency)
```

The three folders mirror the structure of `~/.claude/skills/` so the paths in the skill file resolve correctly after installation.

---

## Usage

Open Claude Code in your terminal from any directory. Type:

```
/tidey-blog-creator
```

Claude will ask for the topic (or pull from the content plan if one exists at `~/Documents/Front Door Digital - Claude/references/tidey-blog-content-plan.md`) and walk you through every step.

---

## The Codex review step

Step 8 of the skill includes a Codex CLI review before pushing the post. If you do not have Codex CLI installed, skip that step and do a manual read of the diff before pushing. The review looks for any security or formatting issues introduced when editing the JSON file.

---

## Body format note

The Tidey blog renderer splits the `body` field on double newlines and wraps each block in a `<p>` tag. This means the skill writes plain prose paragraphs only: no HTML tags, no markdown headings, no inline images. Everything is formatted through paragraph structure.

---

Maintained by Front Door Digital. Questions: tom@thefrontdoordigital.com
