---
name: tidey-blog-creator
description: Create science-grounded, mission-driven blog posts for the Tidey Ocean Foundation and publish them to tideyocean.org by updating the repo's data/blog-posts.json file. Use whenever Jeremy or FDD wants to write, draft, plan, or publish a blog post for Tidey Ocean: plastic pollution education, ocean health science, BanQu verification explainers, CSR partner angle posts, collector community stories, or any tideyocean.org content. Does NOT handle Front Door Digital, TruLight, or Wildlife Specialists blogs (those have their own skills).
---

# Tidey Ocean Foundation Blog Creator

Write plastic-pollution education and mission-driven posts for the Tidey Ocean Foundation, then publish them by prepending an entry to `data/blog-posts.json` in the `~/code/tidey-ocean/` repo, where they render at `https://tideyocean.org/blog/[slug]`.

**This skill is the Tidey brand profile. The writing system is shared.** Read `~/.claude/skills/blog-engine/writing-engine.md` and follow it for the universal work (guardrails §1, research §2, the 8-pass system §3, SEO metadata §4, images §5, the review gate §6, the verify checklist §7). This file supplies the Tidey-specific pieces: the voice, the anti-NGO-platitude rules, the plain-paragraph body constraint, the image library, and the JSON publish flow. Wherever the engine says "per your brand profile," the answer is here. Wherever it says "see your SKILL.md," that step lives here.

**Note on Part 2 of the review rubric:** The shared rubric (`~/.claude/skills/blog-review/references/blog-review-rubric.md`) does not yet have a Tidey section in Part 2. For the Codex review step (engine §6), apply Part 1 universal tells plus the voice and fabrication criteria in this file as your Part 2 Tidey profile.

---

## Tidey brand profile

- **Voice:** A marine scientist who also runs operations. Mission-driven, science-grounded, accessible. Specific about the work, never preachy, allergic to NGO platitudes. First-person plural ("we") when speaking as the foundation; third-person when reporting on collectors and partners. Uses real numbers, real names, real places.
- **Voice examples to match the tone:**
  - "Last month our crews in Champerico pulled 12,400 pounds of plastic off three river mouths in 11 workdays. Not a campaign, not a one-off. That's the rhythm now."
  - "Plastic doesn't 'end up' in the ocean. People throw it, rivers carry it, tides finish the job. Interception happens upstream or it doesn't happen."
  - "Every pound is logged on BanQu the day it's collected. Location, weight, named collector. Donors and partners can audit the chain of custody, which is the point."
- **What the voice should never sound like:** a UN press release, generic environmental marketing, vague "raising awareness" language, guilt-tripping, or the phrase "working toward a more sustainable future." These are the sounds of organizations that do not have the receipts. Tidey does.
- **Audience:** Mid-funnel ocean conservation donors and CSR-curious business partners. They have heard "plastic in the ocean" a hundred times. They need specifics: verification, accountability, traceable impact. They are skeptical of feel-good stories without numbers, and they respond to proof.
- **Pain points to address:** donor fatigue from vague NGO marketing, skepticism about whether donations actually produce measurable outcomes, the desire to back work that hires real people rather than launching another hashtag campaign.
- **Reading level:** 8th grade. Define any scientific or technical term inline the first time it appears.
- **Citability floor:** at least 3 specific, quotable data points per post. Numbers, percentages, dollar amounts, weight figures, peer-reviewed findings with journal name and year.

### Differentiators to weave in where natural

- Every pound of plastic is verified on the BanQu blockchain. The foundation ships the receipt, not just the story.
- Tidey hires and pays collectors fair wages in Guatemala. This is a job, not a volunteer program.
- 501(c)(3) nonprofit, EIN 99-3714911, founded 2023.
- Coastal river-mouth interception (upstream of the ocean) is more efficient per dollar than open-sea cleanup. The river is the last checkpoint before the ocean; the ocean is where efficiency collapses.

### Fabrication rule (this is the most important constraint in the skill)

The foundation has real operations: real collection sites, real named collectors, real weight figures. NEVER invent operational data, collector names, location names, pound counts, workday numbers, or recycled totals. Anchor every operational claim to one of:

- (a) Figures from the Tidey Impact page at `https://tideyocean.org/impact`
- (b) Peer-reviewed research: cite journal name, year, and lead author or institution
- (c) Agency or organization data: UNEP, World Bank, EPA, cited by full name

If specific Tidey operational data is not available for a piece, write about the science and the problem context without inventing mission data. A well-cited science post with zero fabrication is better than a fabricated operations anecdote.

### Brand constants for the engine

- **meta_title suffix (engine §4):** `| Tidey Ocean Foundation`
- **Author field options:** the individual author's full name if a specific person wrote it; `"Tidey Ocean Foundation"` for editorial-team pieces; or `null` (the template omits the byline entirely).
- **Default CTA target:** `/donate`. Secondary targets: `/impact`, `/business-partners`, `/cleanup`.
- **Brand palette for Higgsfield (engine §5):** ocean `#1A5F7A` (primary deep blue), surf `#22A6B3` (teal accent), coral `#E76F51` (CTA accent), mist `#F4F8FA` (section background). Photography-editorial style. Deep ocean and river-cleanup tones. No infographic chrome, no stock-photo activists holding signs.

---

## Critical constraint: plain-paragraph body format

The blog post renderer at `app/blog/[slug]/page.tsx` splits `body` on double newlines (`\n\n`) and wraps each block in a `<p>` tag. This has hard consequences for how you write:

- **No HTML tags in the body.** They will render as raw text on the page.
- **No H2 or H3 headings in the body.** The renderer does not support them. The post title is the only heading.
- **No inline images in the body.** Only the cover image renders; the body renderer does not display images.
- **No markdown headings or bold.** `##`, `###`, and `**bold**` are not rendered. Do not use them.
- **No CTA blocks or related-articles blocks.** The template auto-renders a "Read it. Now do it." donate section and a three-post related block at the bottom of every post. Do not add them to the body.

**Structure through prose, not headings.** Organize content as flowing topic paragraphs. Each "section" is a cluster of 2 to 4 related paragraphs, opened by an anchor sentence that states the section's point directly. This is the GEO answer-first pattern from engine §1 adapted to plain prose: every topic cluster leads with its answer, then expands. The logical sequence of topics does the work that headings would do in a structured article.

**Paragraph rhythm:** each paragraph is 3 to 5 sentences. Paragraphs are separated by a blank line (two newlines in the JSON string, represented as `\\n\\n`). Vary paragraph length to avoid robotic uniformity.

---

## Step 1: Identify the topic

Pull the next unwritten post from `~/Documents/Front Door Digital - Claude/references/tidey-blog-content-plan.md`. If that file does not exist, propose a topic from these categories:

- **Plastic science and health:** microplastics research, ocean ecosystem impacts, toxicology, new peer-reviewed findings
- **Interception operations:** how river-mouth collection works, why upstream beats open-sea, Guatemala operations, sorting and logistics
- **Verification and accountability:** BanQu blockchain receipts, what certified weight actually means, how donors can audit the chain of custody
- **Economics and jobs:** collector wages, circular economy for sorted plastic, cost per pound recovered
- **Corporate and CSR:** why businesses partner with ocean cleanup nonprofits, ESG angles, how to evaluate impact claims

Confirm the slug and the topic category before writing.

## Step 2: Check existing posts

Read `~/code/tidey-ocean/data/blog-posts.json`. Scan existing slugs and titles to avoid duplicate angles and to identify 2 to 3 posts that could receive internal-citation mentions in the new body (these are distinct from the auto-rendered related posts the template shows at the bottom).

## Step 3: Research

Run engine §2. For Tidey, the **context research (2b)** is:

- **The science:** find recent peer-reviewed papers on the topic (journal name, year, key finding and statistic). Plastic pollution research moves fast; prioritize studies from 2020 or later unless an older paper is the definitive source on a foundational claim.
- **Real search language:** `site:reddit.com [topic]` and Google People Also Ask for the target keyword. The questions real people ask are better GEO anchors than expert framing.
- **Competitor content:** top 3 to 5 results for the target keyword. Identify the gap: what do they cover badly, what do they miss, what do they get right that Tidey can surpass with specificity.
- **Tidey operations data:** where the post references collection figures or impact, check `https://tideyocean.org/impact` for the current numbers. Do not invent them.

Save the brief to `~/Documents/Front Door Digital - Claude/outputs/blog-drafts/tidey/[slug]-brief.md`.

## Step 4: Write

Run engine §3 (8-pass system), adapted for the plain-paragraph format:

**Pass 2 outline:** Map 5 to 7 topic clusters (the prose equivalent of sections). For each, define: the topic, the data point that anchors it, and the opening anchor sentence that states the point directly (GEO answer-first). Do NOT write heading text; these clusters produce paragraphs, not H2 sections. Plan a final FAQ cluster of 3 to 4 Q+A paragraphs.

**Pass 3 drafting:** Write each topic cluster independently as 2 to 4 paragraphs, returning to each with fresh eyes. Each cluster opens with its anchor sentence.

**FAQ cluster format:** The last content cluster before the body ends is a set of 3 to 4 "Q+A paragraphs." Each paragraph opens with a direct question ("What does verified collection actually look like?" or "How much of recovered plastic actually gets recycled?") then immediately answers it in the same paragraph. Each FAQ paragraph must be self-contained so an AI engine can lift it as a standalone quote. These are the highest-value GEO targets in the post.

**Target word count:** 1,600 to 2,000 words.

Then run engine §4 (SEO metadata, suffix `| Tidey Ocean Foundation`).

## Step 5: Assemble the JSON entry

Build the post object to prepend to `data/blog-posts.json` (newest-first order):

```json
{
  "slug": "kebab-case-slug-under-60-chars",
  "title": "Full Post Title",
  "description": "One-sentence summary under 155 chars. Primary keyword present.",
  "body": "Opening paragraph here.\n\nSecond paragraph here.\n\nThird paragraph here.\n\n[... remaining topic clusters ...]\n\nFAQ paragraph opening with a direct question followed by the answer in the same paragraph.",
  "publishedDate": "YYYY-MM-DD",
  "coverImage": "/images/operations/cleanup-wide-1.jpg",
  "author": "Tidey Ocean Foundation"
}
```

**Body assembly rules:**

- Each paragraph is a plain text block. No HTML, no markdown.
- Paragraphs are separated by `\n\n` in the string (a blank line between them).
- No CTA blocks, no related-articles section, no heading text. The template renders these automatically.
- Verify every paragraph reads as natural prose when wrapped in a `<p>` tag with no surrounding structure.

**Cover image:** choose the most relevant image from the library. Pass `null` if none fits; the template automatically picks a fallback cover based on the slug. Always prefer a real mission photo over a generated one.

| Topic type | Suggested cover |
|---|---|
| Science / health / data | `/images/operations/cleanup-wide-1.jpg` or `cleanup-wide-2.jpg` |
| River-mouth / interception process | `/images/operations/cleanup-action-1.jpg` through `cleanup-action-3.jpg` |
| Community / Guatemala operations | `/images/operations/community-1.jpg` or `community-2.jpg` |
| Sorting / logistics / accountability | `/images/operations/sorting.jpg` |
| Collector stories / jobs / wages | `/images/collectors/collector-1.jpg` through `collector-6.jpg` or `marleni.jpg` or `silverio.jpg` |
| Mangroves / ecosystem / coastal | `/images/home/mangroves.jpg` |
| Wide-view overview | `/images/operations/wide-shot.jpg` or `barrita-beach.jpg` |

## Step 6: Images

The body renderer does not support inline images; only the cover renders. Select a cover from the table above. Run engine §5 only if you need to generate a cover (Higgsfield with palette ocean `#1A5F7A`, surf `#22A6B3`, coral `#E76F51`). Save any generated image to `~/code/tidey-ocean/public/images/blog/[slug]-cover.jpg` and set `coverImage` to `/images/blog/[slug]-cover.jpg`.

## Step 7: Pre-publish review

Run engine §6 with brand = Tidey Ocean Foundation. Part 2 of the rubric does not yet have a Tidey section; apply these criteria instead:

- No NGO platitude language ("awareness," "sustainable future," "tackling the crisis," "making a difference," "change-maker").
- Every operational figure (pounds, workdays, locations) is cited to the Tidey impact dashboard or a stated source. Fabricated operations data is a [BLOCK].
- Every scientific or statistical claim has a named source (journal + year, or agency + name).
- Voice reads like the examples in this skill file, not a press release.
- No em dashes anywhere.
- No banned words (see brand profile above plus the universal list in engine §1).

Fix every [BLOCK] before publishing.

## Step 8: Publish (JSON commit + Codex-gated push)

Publishing is a code change in a git repo, so the **Codex review gate is REQUIRED** (per CLAUDE.md). Do not bypass it.

1. Read `~/code/tidey-ocean/data/blog-posts.json`.
2. Prepend the new post object to the beginning of the JSON array (newest posts appear first).
3. Write the updated array back to `data/blog-posts.json`.
4. Run `cd ~/code/tidey-ocean && npm run build` to confirm the site compiles and the new post renders without errors.
5. Check the post at `http://localhost:3000/blog/[slug]` with `npm run dev`. Confirm the title, description, cover, and body render correctly. Verify in view-source that the `articleSchema` and `breadcrumbSchema` JSON-LD are present.
6. Prepare the Codex review bundle from the FDD workspace: `scripts/codex-review.sh bundle ~/code/tidey-ocean`. Run Codex review, present the findings and any risks to Tom (or Jeremy), and wait for explicit approval. Never `--no-verify`, never force-push, never hand-edit the stamp.
7. After approval: commit and push.
   ```bash
   cd ~/code/tidey-ocean
   git add data/blog-posts.json
   git commit -m "blog: add [post title]"
   git push origin main
   ```

## Step 9: Verify

Run engine §7, plus Tidey-specific:

- [ ] body is plain text only: no HTML tags, no markdown headings or bold, no list markers
- [ ] no CTA blocks or related-articles section in the body (template auto-renders both)
- [ ] no fabricated operations figures (pounds, workdays, locations)
- [ ] every scientific or statistical claim has a named source
- [ ] no NGO platitude language or "awareness" framing
- [ ] cover image path starts with `/images/` or is null
- [ ] `publishedDate` is in YYYY-MM-DD format
- [ ] post is prepended (not appended) to `data/blog-posts.json`
- [ ] post renders at `http://localhost:3000/blog/[slug]` on a local build with title, cover, and body correct
- [ ] ArticlePosting and BreadcrumbList JSON-LD present in view-source
- [ ] Codex gate passed and Tom or Jeremy approved before push

Report back: title and slug, word count, metadata lengths, cover image selected, number of citations used, brief location, and the live URL after the push lands on Vercel.
