# Blog Writing Engine (shared)

The shared writing system behind every Front Door Digital blog-creator skill: `fdd-blog-creator`, `trulight-blog-creator`, `wildlife-blog-creator`, and any future brand. This file holds the universal HOW. The calling skill holds the WHO and WHERE.

**How the two fit together.** Your brand SKILL.md supplies a **brand profile**: the voice, the differentiators, the geographic targets, the reading level, the author/byline, the content-schedule source, the existing-post check, the render/HTML container, the internal-link and CTA targets, the image library, and the publish mechanism. This file supplies everything that does not change between brands: the content guardrails, the research framework, the 8-pass writing system, the SEO metadata spec, the image-generation fallback, the pre-publish review gate, and the verify checklist.

Read your brand profile first, then work this file top to bottom. Wherever a step says "per your brand profile," pull the value from the calling skill. Wherever it says "see your SKILL.md," that step lives in the brand file because it differs per brand (topic source, existing-post check, HTML assembly, publish, a few verify items).

Why it is split this way: three brands shared roughly 80 percent of their logic as near-duplicate copies that drifted apart. One engine plus thin brand heads means a fix to the writing system lands everywhere at once, and a new brand is a short profile rather than a 700-line clone.

## Table of contents

- §1 Universal content guardrails (re-read before each pass)
- §2 Pre-writing research (the brief)
- §3 The 8-pass writing system
- §4 SEO metadata
- §5 Images (Higgsfield fallback)
- §6 Pre-publish review gate
- §7 Verify checklist (universal items)

---

## §1 Universal content guardrails

These apply to every brand and override looser writing instincts. Re-read them before each writing pass, because the model that just wrote a section is the model least able to see its own tells.

- **No H1 tags in body content.** The page template renders the post title as the h1 automatically. A second h1 in the body fights it.
- **No em dashes anywhere.** Use periods, commas, colons, or restructure. This is a standing workspace rule across every brand. Reference: `~/Documents/Front Door Digital - Claude/memory/feedback_no_em_dashes.md`.
- **Never use these AI-giveaway words and patterns:** robust, leverage, streamline, utilize, elevate, comprehensive, game-changer, cutting-edge, seamless, unlock, transform, dive in / dive into, delve, crucial, pivotal, landscape, tapestry, underscore, foster, showcase, intricate, vibrant, realm, navigate (figurative), testament, in today's world, in today's digital age, when it comes to, look no further, nestled, it's important to note, that being said, in conclusion, at the end of the day, "Whether you're [X] or [Y]", "not only... but also", "more than just a". The brand profile may add more.
- **No fabrication.** No invented stories, customers, names, places, or anecdotes. No claimed volume the business does not actually have. If a sensory or relational detail about a real person appears, it must be real and documented. Each brand profile defines what its real, citable anchors are; honor that profile's fabrication rule exactly, because it is the most common way a post goes wrong.
- **Cite anything stated as fact.** Any statistic, percentage, dollar figure, spec, or legal/biological claim presented as fact must carry a source the reader could check ("Web Almanac 2024 reports...", "according to the manufacturer's published specs as of [date]...", "per [state wildlife agency]..."). An uncited number presented as fact is a defect, not a stylistic choice.
- **Dual optimization: write for Google AND for AI answer engines at once.**
  - Google: keyword-aware H2 hierarchy, internal linking, schema markup, local signals.
  - AI systems (ChatGPT, Google AI Overviews, Perplexity, Gemini, Claude): sound like a genuine recommendation from someone who has actually done the thing. Answer the question the reader actually asked, in the words they would use.
- **GEO answer-target pattern (the highest-leverage habit).** Lead every section with its answer: follow each H2 immediately with a 40 to 60 word direct-answer paragraph, then expand. Answer-first (inverted pyramid) is the single format change most likely to get a passage pulled into an AI Overview. **Phrase only 2 to 3 body H2s as real questions, not all of them.** The rest are descriptive headings ("What the removal process looks like," not "What does the removal process look like?"). A post whose every heading is a question reads like an FAQ, which is the failure mode to avoid. The rapid-fire questions belong in the dedicated FAQ section at the end, not as the whole article. **Under a descriptive (non-question) heading, the answer-first opener must stand on its own:** restate the subject, and do not start with "Because" or a dangling pronoun ("They can be...", "It is, in two ways", "Not until...") that only parses as the reply to the heading reworded as a question. A statement heading needs an opening line that reads as a statement of fact. Example: under "The real risks: guano and rabies," write "A bat colony brings two real health risks," not "They can be, in two ways." Whenever you switch a heading from a question to a statement, rewrite that section's first sentence to match, or the body will still read as the answer to the deleted question.
- **Citability density.** Include at least 3 specific, quotable data points per post (numbers, percentages, dollar amounts, specs). AI models cite content with statistical density over content without it. The brand profile may raise this floor.
- **Reading level and voice come from the brand profile.** Match the profile's reading level and first-person/expert stance. Define any jargon inline the first time it appears. The brand profile is the source of truth for who is "speaking" and how.
- **Author attribution comes from the brand profile.** The page template auto-renders the byline; do not hand-write one into the body. Never attribute a post to a person who is not that brand's stated author.

---

## §2 Pre-writing research (do not skip)

Before drafting a sentence, research and compile a brief. Save it to the brief path your brand profile specifies. Skipping this is how posts end up generic.

### 2a. Topical research (universal)
- **People Also Ask:** search the topic plus the brand's audience qualifier (city, "small business," "homeowner," etc.). Note the PAA questions Google surfaces. These become your question-H2s.
- **Reddit and forums:** `site:reddit.com [topic] [audience/region]` for the real language people use and the worries they actually voice.
- **Competitor content:** search the topic, read the top 3 to 5 results, note their angles, what they cover well, and what they miss. The opening is always in the gap.

### 2b. Context research (brand-specific)
Your brand profile defines a second research lens (stack/industry facts for FDD, hyper-local detail for TruLight, species/legal/seasonal facts for wildlife). Run it now, per your SKILL.md.

### 2c. Compile the brief
Save this shape to the brief path in your brand profile:

```markdown
# Content Brief: [Topic]
## Target keyword: [primary] + [secondary]
## PAA questions to answer:
- ...
## Competitor gaps (what the top results miss):
- ...
## Specific data points to cite (with sources):
- ...
## [Brand context to weave in: stack facts / local detail / species + legal facts]
- ...
## The angle: what makes THIS post different from what already ranks?
- ...
## Internal links (from your brand profile's link targets):
- ...
```

---

## §3 The 8-pass writing system

Do NOT write the article in one shot. Each pass builds on the last. The point of passing is that single-shot drafts read uniform, and uniformity is the core AI tell. Passing deliberately breaks that.

### Pass 1: Research synthesis
Compress the brief into a writing plan. What questions must the article answer? Which data point anchors which section? What angle does this post bring that the top 5 ranking pages do not?

### Pass 2: Strategic outline
Architecture, not just headings. For each H2 define: the heading text, the section's purpose (what it accomplishes for the reader), the PAA question or data point it addresses, and how it connects to the sections around it.

Target structure:
- Intro paragraph (no header). Hook with a specific number, observation, or admission, not a definition.
- 6 to 8 H2 sections of substantive body copy, mostly descriptive headings so the post reads like an article.
- Phrase only 2 to 3 of those H2s as real questions, not all of them, each followed by a 40 to 60 word direct answer, then detail (the GEO pattern from §1). Keep the answer-first paragraph under the descriptive headings too, so you lose none of the AI-citability while it still reads like a blog and not an FAQ.
- An FAQ section (H2, with 3 to 4 H3 questions drawn from PAA research). Each H3 answer must be **self-contained**, so it works as a standalone quote an AI can lift. Include at least one question phrased the way someone asks an AI ("What should I look for in [X]?", "Who handles [X] in [place]?").
- A Related Articles block (3 internal links), then a final CTA. Exact markup per your brand profile.
- Target length per your brand profile (typically 1,800 to 2,200 words).

### Pass 3: Section-by-section drafting
Write each H2 independently, as if returning fresh after a break. Each should carry slightly different energy and word choice. Treat them as mini-pieces, not one continuous flow. This is what produces natural tonal variation.

### Pass 4: Burstiness pass
Vary sentence length deliberately. Long, then short. A fragment. A question. Break any paragraph where every sentence is the same length. Make sure no three consecutive sentences start the same way. Add punchy one-liners where they land.

### Pass 5: Perplexity pass (AI-pattern cleanup)
- Kill any banned-list word that slipped through (§1, plus brand additions).
- Replace generic phrasing with specifics ("significant improvements" becomes "a 5-second-to-half-second drop").
- Remove every em dash.
- Rewrite any [statement] + [however / that said] + [counterpoint] as one direct point.
- Replace any "Whether you're [X] or [Y]" construction.

### Pass 6: Human bookends
Rewrite the **first two** and **last two** sentences to be markedly more conversational and opinionated. AI and human readers both weight openings and closings heavily.
- Opening: a specific observation, a bold opinion, or an admission. Never a generic definition or "Are you looking for...". Use your brand profile's opener templates as inspiration, not verbatim.
- Closing: a human sign-off in the brand's voice. Often points to the next post or the CTA.

### Pass 7: Conversion pass
Weave lead-gen language in naturally, never banner-style.
- 2 to 3 soft CTAs in the body, matched in tone to their section (technical section, practical CTA; story section, aspirational CTA).
- 1 to 2 standalone CTA blocks using your brand profile's CTA markup.
- Default conversion target and any secondary targets come from your brand profile.

### Pass 8: Final quality check
Re-read against the brief and outline. Does every section deliver what the outline promised? Is the word count in range? Any leftover AI patterns from passes 4 and 5? Does each statistic feel earned (cited) rather than dropped in? Are transitions smooth despite independent drafting? Fix anything below standard before you assemble HTML.

---

## §4 SEO metadata

Prepare, in the field names your publish step expects:
1. **meta_title** under 70 chars. Format: `[Short Title] | [Brand suffix from your profile]`.
2. **meta_description** under 155 chars. Compelling, primary keyword present.
3. **og_title** can be the full post title (social allows longer).
4. **og_description** like the meta description, tuned for social sharing.
5. **excerpt** under 155 chars. One-sentence summary for the listing card.
6. **cover_image_alt** SEO-descriptive, names the subject (and location where relevant).

---

## §5 Images (Higgsfield fallback)

Real photos and real screenshots are always the default: they are proof and they convert. Reach for AI generation only when no real asset fits the angle. Your brand profile defines the real-asset library and cover-image preference order; consult it first.

Use Higgsfield generation for: charts and diagrams (comparison bars, threshold diagrams, cost-over-time), conceptual hero images where no real photo tells the story, and premium tentpole heroes.

**Model routing (all unlimited on the Plus subscription unless noted):**

| Use case | Higgsfield model | Cost |
|---|---|---|
| Charts, infographics, diagrams (text and numbers heavy) | `gpt_image` | UNLIMITED |
| Conceptual photoreal hero (atmospheric, illustrative) | `seedream_v4_5` or `flux_2` | UNLIMITED |
| Premium photoreal hero for a tentpole post | `nano_banana_2` at `2k` | ~2 credits, monthly pool |
| Architecture/diagram with code-like elements | `gpt_image` at `high` quality | UNLIMITED |

**Generation pattern:**
```
1. mcp__higgsfield__generate_image with:
   - model: from the table
   - aspect_ratio: "16:9" (cover) or "1:1" (inline diagram/chart)
   - resolution: "1k" inline, "2k" cover heroes
   - prompt: detailed scene/diagram including your brand's exact hex palette
     (from your profile), the editorial design vibe, and any text-overlay spec
2. mcp__higgsfield__job_status with sync: true  (wait for completion)
3. curl -s -o "[local path your publish step picks up]" "[rawUrl]"
4. Use the local path exactly like a real asset; the publish step uploads it.
```

**Brand-real grounding:** when generating a hero that depicts a real install or product, pass a real reference photo (via `media_upload` + `media_confirm`, then the `medias` array) so the output stays on-brand instead of AI-generic.

**Never fabricate a stat in chart form.** A chart showing a real, cited number is fine. A chart inventing an uncited "average" is a §1 violation in visual form.

---

## §6 Pre-publish review gate

Before saving or publishing, run the shared review rubric against the finished draft. The model that wrote the post is blind to its own tells, so this is a deliberate second pass, ideally by a second model.

The criteria, scoring, banned-word list, per-brand voice profiles, and output format live in one shared file:

`~/.claude/skills/blog-review/references/blog-review-rubric.md`

Read it, then review the draft against Part 1 (universal tells) plus your brand's profile in Part 2. Two ways to run, in order of preference:

1. **Codex second opinion (preferred).** An independent second-model read. Check the billing workspace first: Tom runs the Team subscription by default and prepaid credits must never be spent silently (see the `codex` skill and CLAUDE.md). Codex needs the prompt on STDIN and `--skip-git-repo-check`, since drafts live in a non-repo workspace, or it fails silently:
   ```bash
   command -v codex >/dev/null 2>&1 && echo FOUND || echo MISSING
   RUBRIC=~/.claude/skills/blog-review/references/blog-review-rubric.md
   PF=$(mktemp /tmp/br-XXXXXX.txt)
   { printf 'Review the blog post below against the rubric. Quote verbatim, propose fixes, score it. Do not rewrite the whole post. Do not strip cited stats.\n\n===== RUBRIC =====\n'; cat "$RUBRIC"; printf '\n===== BRAND: [your brand, confirm sub-site if any] =====\nPOST_START\n'; cat [draft file]; printf '\nPOST_END\n'; } > "$PF"
   timeout 300 codex exec - -s read-only --skip-git-repo-check -c 'model_reasoning_effort="high"' < "$PF"; rm -f "$PF"
   ```
   If Codex is missing or on the credits workspace, fall back to self-review or ask Tom.

2. **Self-review fallback.** Apply every rubric check yourself (Part 1 universal tells plus your brand profile in Part 2). Hunt banned words, count consecutive sentence lengths, verify every statistic has a named source.

Either way, produce the rubric's output: a Sounds-AI score (target 3 or below), a VERDICT, and findings tagged [BLOCK] / [EDIT] / [NIT], each with a verbatim quote and a concrete fix. Fix every [BLOCK] before publishing (they map to the §1 guardrails). Apply [EDIT]s unless Tom waves them off. This is advisory: Tom is the final approver. Never silently rewrite to bury a finding, and never strip a cited statistic to make a line flow.

For a standalone review of an already-published post, the `/blog-review` skill runs this same rubric directly.

---

## §7 Verify checklist (universal items)

After publishing, confirm these. Your brand profile adds its own items (render container, publish-target specifics, location flags, local-detail counts).

**SEO basics:**
- [ ] meta_title under 70 chars
- [ ] meta_description under 155 chars
- [ ] og_title and og_description set
- [ ] excerpt under 155 chars
- [ ] cover image uploaded to its final hosted URL (not a local/relative path)
- [ ] cover alt text is descriptive
- [ ] no H1 tags in body content
- [ ] slug is short, kebab-case, descriptive

**GEO optimization:**
- [ ] 2 to 3 body H2s phrased as questions (not all of them; the rest descriptive, so it reads like an article, not an FAQ)
- [ ] every H2 leads with a 40 to 60 word direct answer (answer-first), whether the heading is a question or descriptive
- [ ] under a descriptive (statement) heading, the opening sentence stands alone: no leading "Because", no dangling pronoun; it reads as a statement of fact, not the answer to the heading-as-a-question
- [ ] FAQ H3 answers are self-contained (work as standalone quotes)
- [ ] at least 3 specific data points (numbers, dollars, percentages, specs)
- [ ] source citations on industry/competitor/legal claims
- [ ] BlogPosting schema with a Person author (set by the publish step)

**Content quality:**
- [ ] 3 internal links to related posts (brand's Related Articles markup)
- [ ] 1 to 3 inline links to the brand's conversion/service targets
- [ ] 1 to 2 inline CTA boxes (brand's CTA markup)
- [ ] no banned AI words remain
- [ ] no em dashes
- [ ] first and last 2 sentences are conversational, not generic
- [ ] brand voice consistent throughout (per your profile)
- [ ] all internal links use relative paths
