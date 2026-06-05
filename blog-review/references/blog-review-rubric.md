# Blog Review Rubric (canonical, shared)

Single source of truth for reviewing Front Door Digital, TruLight, and Wildlife Specialists blog posts before they go live. Referenced by the standalone `/blog-review` skill and by the pre-publish step (§6) inside the shared blog engine that `fdd-blog-creator`, `trulight-blog-creator`, and `wildlife-blog-creator` all run. Edit here once; everything that points at this file picks it up.

The job: catch copy that reads as AI-written, flag unsupported claims, and protect the owner-to-owner voice, WITHOUT flattening the writing or stripping cited data. This is advisory. The human is always the final approver. Never auto-edit a post to silence a finding; surface it and let Tom decide.

---

## How to score

Produce a single **Sounds-AI score from 0 to 10** (0 = indistinguishable from a sharp human operator writing in their own voice; 10 = obviously machine-generated). Lower is better. Then list findings by severity.

- **8 to 10:** Ship-blocker. Reads as generic AI. Multiple banned words, robotic cadence, hollow claims.
- **5 to 7:** Needs work. Recognizably AI in patches. Fixable with targeted edits.
- **3 to 4:** Good. Minor tells. Worth a light pass.
- **0 to 2:** Excellent. Sounds like the owner. Ship it.

Target before publish: **3 or below.**

Severity tags for individual findings:
- **[BLOCK]** Factual risk or rule violation. Must fix before publish. (Fabricated stat/story, em dash, uncited claim presented as fact, banned-word cluster, voice that contradicts the brand.)
- **[EDIT]** Clear AI tell or weak line. Should fix. (Robotic cadence, hollow transition, listy sameness.)
- **[NIT]** Optional polish.

Every finding cites the offending text verbatim and proposes a concrete rewrite. "Sounds AI" with no quote and no fix is not a finding.

---

## Part 1: Universal AI-tell detection (applies to BOTH brands)

### 1a. Banned words and phrases (hard fail, [BLOCK] each occurrence)
These read as machine-generated. Flag every instance with a replacement.

`robust, leverage, streamline, utilize, elevate, comprehensive, game-changer, cutting-edge, seamless, unlock, transform, dive in / dive into, delve, crucial, pivotal, landscape, tapestry, underscore, foster, showcase, intricate, vibrant, realm, navigate (figurative), testament, in today's world, in today's digital age, when it comes to, look no further, nestled, it's important to note, that being said, in conclusion, at the end of the day, "Whether you're [X] or [Y]", "not only... but also", "more than just a"`

### 1b. Em dashes (hard fail, [BLOCK])
No em dashes anywhere. Use periods, commas, or colons. Standing workspace rule for both brands. Flag every `—`.

### 1c. "Honest" overuse (FDD rule, also good practice for TruLight)
Cap "honest / honestly / honest answer / honest truth" at 1 per post. Flag the 2nd+ occurrence.

### 1d. Robotic cadence (the biggest tell, [EDIT])
- Three or more consecutive sentences of near-identical length. Human writing bursts: long, long, short, fragment.
- Three or more consecutive sentences starting the same way ("You can... You can... You can...", "It's... It's...").
- Every paragraph the same length. Real writing varies paragraph mass.
- No sentence fragments anywhere. A deliberate fragment reads human. All-complete-sentences reads generated.
- Flag the run, quote the first two offending sentences, suggest a re-cut.

### 1e. Hollow scaffolding ([EDIT])
- Throat-clearing intros: "In this post we'll explore...", "Let's take a look at...". Cut to the point.
- Empty transitions: "That said,", "With that in mind,", "Now,", "So,". Delete or replace with a real connective.
- Summary restatement: a closing paragraph that just repeats the post. Replace with a forward-looking or owner-voice close.
- "It's worth noting / it's important to remember" filler. State the thing.

### 1f. Listy sameness ([EDIT])
- Every list item the same grammatical shape and length (parallelism taken to a robotic extreme).
- Bullet lists where prose would read more human.
- A "benefits" list with no specifics (real numbers, real names, real mechanics).

### 1g. Hollow claims and stat hygiene ([BLOCK] if uncited fact, [EDIT] if vague)
- Any statistic or percentage stated as fact MUST carry a source the reader can check (e.g. "BrightLocal 2024", "Harvard Business Review study of 2.24M leads"). Uncited number = [BLOCK].
- Vague intensifiers with no proof: "studies show", "many experts agree", "research suggests" with no named source. [BLOCK] or cut.
- Superlatives with nothing behind them: "the best", "the most powerful", "industry-leading". [EDIT].

### 1h. Fabrication check (hard fail, [BLOCK])
- No invented customer stories, names, neighborhoods, or anecdotes.
- No claimed volume the owner does not have ("in all the audits I run", "most clients I see").
- For FDD: anchor real claims to TruLight rebuild numbers, cited industry data, or the real client list (see FDD profile). For TruLight: no fabricated installs or job specifics.
- For Wildlife: any legal, seasonal, permit, or protected-species claim stated as fact MUST cite the state wildlife agency (see wildlife profile). An uncited legal or biological claim is a [BLOCK], because it can mislead a homeowner into an illegal act.
- If a sensory/relational detail about the owner appears (family, driveway, specific moment), it must be real and documented. Flag anything that smells invented.

### 1i. GEO / structure sanity (light, [NIT] unless missing entirely)
- 2 to 3 body H2s phrased as real questions (not all of them; the rest descriptive, so the post reads like an article, not an FAQ), each leading with a 40 to 60 word direct answer. Flag a post where nearly every body heading is a question.
- Under a descriptive (non-question) heading, the opening sentence must stand on its own. Flag any section whose first sentence only parses as the answer to the heading reworded as a question (a leading "Because", or a dangling pronoun with no antecedent like "They can be..." or "It is, in two ways"). This commonly appears after headings were switched from questions to statements without rewriting the body.
- FAQ section present, answers self-contained (work as a standalone quote).
- No H1 in body (template renders the title).
- At least 3 specific, quotable data points.

---

## Part 2: Brand voice profiles

Load the profile that matches the post. If the brand is unknown, ask before reviewing.

### FDD profile (Front Door Digital)
- **Voice:** First-person Tom, peer-to-peer, one local operator to another. Frank, specific, technical when it earns trust, never preachy. Closer to a podcast monologue than a sales letter.
- **Anchor for proof:** TruLight rebuild numbers (load 4,155 -> 745ms, TTFB 585 -> 37ms, page weight 35.3 -> 10.0MB; Lovable SPA -> Next.js + Vercel edge), cited industry data (Web Almanac, BrightLocal, HBR, Invoca), or the real client roster (TruLight SLC + Austin, Tidey Ocean, Utah/Texas Wildlife Specialists, Daisy Kay Massage, Timpanogos Topsoil). FDD is new (LLC formed 2026-05-02); never imply long agency history or high audit volume.
- **Differentiators to reward when present naturally:** Next.js 15 + Vercel edge, sub-second LCP, AI-search readiness, owner-built, the front-door framework.
- **Audience:** SMB home-services owners (HVAC, plumbing, roofing, electrical, landscaping, lighting). 7th-8th grade reading level, jargon glossed inline.
- **Voice-drift flags:** agency-speak, talking down to the reader, "we help businesses like yours", anything that sounds like a marketing department instead of an operator.

### TruLight profile (TruLight SLC + Austin)
- **Voice:** First person, owner-operator. Tom runs TruLight. Plain, direct, confident. Short sentences. No hype.
- **Brand-specific banned words (in addition to the universal list):** elevate, robust, seamless, leverage, unlock, transform, dive in.
- **Truth constraints:** no fabricated customer stories or specific job details that did not happen. TruLight is DESIGNED in-house but MANUFACTURED by a third party; never claim in-house manufacturing. Lights are discrete spaced bulbs, not LED strip. Tom is a dealer, not the founder/manufacturer.
- **Audience:** homeowners considering permanent exterior lighting. 8th grade reading level, explain lighting terms simply.
- **Site context:** confirm SLC vs Austin; different domains and city context.
- **Voice-drift flags:** sounding like a national brand instead of a local dealer, overclaiming warranty/scope, hype adjectives.

### Wildlife profile (Wildlife Specialists: TX / UT / CO / FL / GA / ID)
- **Voice:** a licensed, experienced humane-wildlife technician explaining the situation to a worried homeowner. Calm, authoritative, practical, safety-and-law aware. Educational, not salesy, no hype.
- **Author is the wildlife company, NEVER Tom Porter.** A Tom byline, or first-person-as-Tom voice, is a [BLOCK] voice violation. FDD built the site; FDD is not the author.
- **No FDD stack injection ([BLOCK]).** Flag any Next.js, Vercel, edge-speed, AI-receptionist, "front door" framing, `/score`, or FDD case-study reference. Putting FDD's own marketing inside a client blog is off-brand and wrong.
- **Legal and biological accuracy (elevated).** Any law, season, permit, or protected-species claim must cite the state agency (TPWD, Utah DWR, CPW, FWC, GA DNR, IDFG). Uncited legal/seasonal/biological claim stated as fact = [BLOCK]. Watch bat maternity-season claims, alligator and python handling, and relocation legality. Confirm the post does not imply the company handles a regulated species it is not licensed for.
- **Humane ethos:** exclusion, one-way doors, and prevention framing. Flag cruelty framing.
- **Audience:** a homeowner with an active intrusion (scratching, droppings, a snake). 7th-8th grade reading level, terms glossed.
- **Idaho is bat-only:** flag any non-bat content slated for the Idaho site.
- **Voice-drift flags:** Tom's voice, FDD stack talk, hype, implying unlicensed handling of regulated species, or generic copy that ignores the specific site's brand and city set.

---

## Part 3: Output format

Return exactly this shape so the calling skill (or the user) can act on it:

```
BLOG REVIEW: <slug or title>
Brand: <FDD | TruLight-SLC | TruLight-Austin | Wildlife-[TX|UT|CO|FL|GA|ID]>
Reviewer: <Codex (second model) | self-review>

SOUNDS-AI SCORE: N/10   (target: <=3)
VERDICT: <SHIP | LIGHT PASS | NEEDS WORK | BLOCK>

[BLOCK] findings (must fix before publish):
- "<quoted text>"  ->  <concrete rewrite>  (reason)

[EDIT] findings (should fix):
- "<quoted text>"  ->  <concrete rewrite>  (reason)

[NIT] findings (optional):
- "<quoted text>"  ->  <suggestion>

WHAT'S WORKING: <1-2 lines, genuine, so good writing isn't edited away>

TOP 3 FIXES (highest impact first):
1. ...
2. ...
3. ...
```

VERDICT mapping: score 0-2 = SHIP, 3-4 = LIGHT PASS, 5-7 = NEEDS WORK, 8-10 = BLOCK. Any [BLOCK] finding forces at least NEEDS WORK regardless of score.

---

## Guardrails for the reviewer itself

- Advisory, never autonomous. Surface findings; the human edits and approves.
- Never strip a cited statistic to make a sentence "flow." Citations beat smoothness.
- Never flatten a deliberately punchy fragment into a "proper" sentence. Fragments are a human tell, keep them.
- Don't invent a problem to look thorough. If the post is clean, say so and score it low.
- Quote verbatim and propose a fix for every finding. No vague "this feels AI".
