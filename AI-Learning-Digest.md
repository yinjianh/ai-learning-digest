---
name: ai-learning-digest
description: Produce a ~5-minute synthesis digest of AI-building content (articles, YouTube talks) for a design engineer, focused on cross-cutting themes rather than per-source summaries. Has two modes. (1) USER-PROVIDED MODE: user shares 3+ links and the skill digests them together. (2) FIND MODE: user asks for "this week's digest" or "what's new in AI" and the skill searches a configured list of trusted sources (Anthropic, OpenAI, Lenny's Newsletter, Simon Willison, Vercel/Linear/Stripe engineering, etc.) for posts from the last 7 days and digests the best ones. Saves as markdown for Obsidian and emails via Gmail. Trigger this when the user shares multiple URLs together, asks to "extract" or "digest" or "synthesize" several pieces, asks for "what's new in AI this week" or "this week's AI digest," or any variant of "keep me updated on AI building."
---

# AI Learning Digest

Take AI-building content and produce a single synthesis: what's the through-line, what are the three things worth attention, what patterns to steal, what to do next, what to skip. Save as markdown for Obsidian and email via Gmail.

This is not a per-source summary. The value is in what the sources say *together*. Individual sources support the themes; they don't get their own sections.

The skill has **two modes**. Pick the right one based on what the user asks:

- **USER-PROVIDED MODE**: user shares 3+ links. Use them. Skip Step 1a entirely.
- **FIND MODE**: user asks for "this week's digest," "what's new in AI," "what should I read this week," etc. Run Step 1a to find sources.

---

## The reader's lens

The digest is always written for a **design engineer building AI products** — someone who ships UI for LLM/agent products, writes prompts as part of their job, and thinks about how humans interact with AI systems. Apply these weights when deciding what surfaces as a theme:

| Weight | Topic |
|---|---|
| **Highest** | UI/UX patterns for AI products — streaming, agent feedback, trust/uncertainty surfacing, multi-step task UIs, human-in-the-loop, latency design, error recovery |
| **High** | Prompting and context engineering craft — patterns, techniques, mental models that change how you'd write prompts or assemble context |
| **Medium-high** | Agent and workflow design — tool use loops, planning, evals, agentic UX |
| **Low** | Business and strategy — note briefly if it's actionable for a solo founder / micro-SaaS path, otherwise skip |
| **Low** | Model internals, benchmarks, pure research — only mention if it changes how you'd build |
| **Skip** | Hype, leadership platitudes, fundraising news, generic "AI is transformative" framing |

**Be opinionated about what to skip.** The most common failure mode is including everything. A 5-minute digest cannot honestly cover everything found in a week. The job is to filter ruthlessly, then synthesize.

---

## Workflow

### Step 0 — Identify the mode and confirm input

Look at what the user said:

- **They pasted 3+ links** → USER-PROVIDED MODE. Go to Step 1.
- **They pasted 1-2 links** → tell them: "I need at least 3 sources to do a meaningful cross-source synthesis. Want me to find more from the trusted source list, or do you have others to add?"
- **They asked for "this week's" or "what's new"** → FIND MODE. Go to Step 1a.
- **Ambiguous** → ask which they want.

### Step 1a — FIND MODE: source discovery

Search these trusted sources for posts from the **last 7 days** (relative to today). The list, ordered by relevance to a design engineer:

| # | Source | URL | Notes |
|---|---|---|---|
| 1 | Anthropic Engineering | anthropic.com/engineering | Agent design, harnesses, craft. Highest signal for this audience. |
| 2 | Anthropic News | anthropic.com/news | Product launches, research |
| 3 | OpenAI Blog | openai.com/index | Product, agents, model releases |
| 4 | Lenny's Newsletter | lennysnewsletter.com | PM/product, AI growth, practitioner perspectives |
| 5 | Simon Willison's blog | simonwillison.net | Independent, sharp, design-engineer-aligned |
| 6 | Vercel blog | vercel.com/blog | AI/UI craft from a frontend infra co. |
| 7 | Linear blog | linear.app/blog | Product/design craft (less AI-specific but high quality when AI shows up) |
| 8 | Stripe Press / blog | stripe.com/blog | Occasional but excellent engineering writing |

**Discovery technique:** for each source, run `web_search` with a site-scoped query plus the current year and month. Examples:

```
site:anthropic.com/engineering 2026
site:lennysnewsletter.com 2026
site:simonwillison.net 2026
```

Then check the dates on what comes back and filter to anything in the last 7 days. If a search returns mostly stale results, that source likely had nothing new this week; that's fine, move on.

**For YouTube/podcast content:** skip in FIND mode unless the user explicitly says "include videos." The discovery cost is too high relative to text.

**After discovery:** you should have a list of candidate URLs with publish dates. Now apply selection rules.

### Step 1a (continued) — selection rules in FIND MODE

You may find anywhere from 0 to 20+ posts. Apply this logic:

- **0 candidates** → tell the user honestly: "Quiet week — nothing meaningful from the trusted sources in the last 7 days. Want me to widen to 14 days, or do you want to bring your own links?"
- **1-2 candidates** → "I only found {N} pieces worth your attention this week. The digest format needs 3 minimum for synthesis. Want me to widen the window to 14 days, or skip this week?"
- **3-5 candidates** → use all of them. Sweet spot.
- **6+ candidates** → pick the best 5. Selection criteria, in order:
  1. **Design-engineer relevance** — apply the weighting rubric above. UI/UX craft > prompting craft > agent design > everything else.
  2. **Substance** — pick pieces with real content over announcements. A 200-word product update is usually weaker than a 1500-word engineering deep-dive.
  3. **Diversity of sources** — don't pick 4 things from Anthropic if there are good options from 3 different sources. Aim for breadth.
  4. **Recency tie-breaker** — newer wins among comparable options.
- **What to do with the ones you dropped** → mention them in "Skip-worthy" with a one-liner. The reader benefits from knowing what you considered and rejected. "I also looked at X and Y but skipped them because Z."

### Step 1 — USER-PROVIDED MODE: fetch sources

For each source, identify the type:

- **Article URL** (blog post, newsletter, doc) → `web_fetch`
- **YouTube URL** → see Step 1b below
- **Pasted text** → use directly
- **Podcast link** (Apple, Spotify, RSS) → tell the user this skill doesn't handle audio; ask them to find the YouTube version or paste a transcript

**For each source, capture: title, publication/channel, author(s), and publish date.** The publish date matters because these digests get archived; rereading a digest six months later, you need to know if a source is fresh or stale. If you can't find a date from the page metadata, use the most specific date the source itself mentions. If genuinely none is available, write "(date unknown)" rather than guessing.

**Recency check:** if any source is older than 30 days, flag it to the user before proceeding: "Source X is from {date}, which is {N} days old — proceed anyway?" This prevents the skill from quietly digesting stale content the user forgot the age of.

Fetch in parallel when possible. If a fetch fails, tell the user which one and offer to proceed without it (only if 3+ remain).

### Step 1b — YouTube path (USER-PROVIDED MODE only)

Try in order, stop at the first success:

1. **Bundled script:**
   ```bash
   pip install youtube-transcript-api --break-system-packages --quiet 2>&1 | tail -1
   python /path/to/this/skill/scripts/fetch_youtube_transcript.py "<youtube-url>"
   ```
   Exit 0 = transcript on stdout. Exit 4 = network blocked. Exit 1 = no captions.

2. **Third-party transcript site via `web_fetch`:** try `https://youtubetotranscript.com/transcript?v=<VIDEO_ID>` or similar.

3. **Ask the user:** "I can't pull the transcript from this environment. Can you paste it? On YouTube: '...more' → 'Show transcript' → copy."

### Step 2 — Read all sources, then synthesize

Before writing anything, read everything. The job is to find the cross-cutting ideas — that requires holding all sources in mind at once. Then ask:

- **What's the through-line?** Is there a theme across multiple sources? A shared assumption? A contradiction worth surfacing?
- **What are the three highest-signal ideas across all sources?** Not three per source — three total, ranked by what would change how the reader builds tomorrow.
- **What patterns repeat?** If three sources independently mention "evaluators with explicit criteria," that's a pattern.
- **What's overhyped or skippable?** This is real value-add.

If there's genuinely no through-line — pieces on unrelated topics — say so plainly in "The headline" rather than manufacturing one.

### Step 3 — Write the digest

Use this exact structure. Section headers match for Obsidian consistency.

```markdown
# AI Digest — {YYYY-MM-DD}

**Sources:** {N pieces}
**Read time:** ~{N} min
**Mode:** {USER-PROVIDED | FIND MODE, last 7 days}

{One-line list of sources with publish date and link, e.g.:}
- Anthropic (Mar 24, 2026): [Harness design for long-running apps]({url})
- OpenAI (Apr 15, 2026): [The next evolution of the Agents SDK]({url})
- Lenny's Newsletter (Feb 3, 2026): [How to build AI product sense]({url})

## Concepts in this digest

{4-6 terms, one line each, plain English. Only terms that actually
appear in the digest. Skip terms the reader obviously knows.}

- **[{Term}]({url})** (Vendor, if relevant): {plain-English one-line explanation}
- ...

## The headline

{One paragraph. What's the through-line across these sources?
If there isn't one — be honest, say "these don't share a theme this
week, but here's why each matters individually" and proceed.}

## Three things worth your attention

### 1. {Theme/idea name, sharp and specific}

**{One-sentence claim in bold, the takeaway someone scanning gets in 30 seconds.}** {1-2 short sentences expanding the claim. Make the first mention of a source name in this synthesis a markdown link, e.g. "[OpenAI](url) shipped..." or "[Vikas Kansal](url) argues..."}

- {Specific supporting point, one line, no links in bullets}
- {Specific supporting point, one line, no links in bullets}
- {Specific supporting point, one line, no links in bullets}

*Sources: [short name](url), [short name](url)*

### 2. {...}

### 3. {...}

## Patterns to steal this week

{3-5 bulleted items, ranked by usefulness. Each tagged with source.
Format: **Pattern name** — one-line description. Source: {short name}.
Cross-source patterns (mentioned by multiple) get priority.}

- **{Pattern name}** — {what it is and when to apply}. *Source: {short name}*
- ...

## What to learn / try next

{1-3 concrete actions. Higher signal than per-source next steps
because you've filtered across sources. Not "read more about X" —
"try Y this week."}

1. {Concrete action}
2. ...

## Skip-worthy

{What across these sources isn't worth your time, and why.
In FIND MODE, also include the candidates you considered but didn't include,
with a one-liner explaining why. Each item should LINK to the source
being dismissed (the user shouldn't have to take the dismissal on faith;
they may want to verify your judgment). Format:
`- [Title or short description](url) (date): one-line reason to skip`
Be specific and ruthless. This section earns the trust that the rest
of the digest isn't padding.}
```

**Rules for filling it in:**

- **Synthesize, don't summarize.** "Both Anthropic and OpenAI use 'harness' but mean different things" is synthesis. "Anthropic talks about harnesses. OpenAI also talks about harnesses." is summary. The first is worth the reader's time.
- **Don't name the reader's employer or specific products they work on.** Even if known from memory or earlier conversation, the digest stays at the role level, not the company level. Say "your work," "products you ship," "wherever you build agent UIs" — not "your work at {Company}." Keeps the digest useful as personal reading without leaking employer details, and works if you ever forward it to a colleague.
- **Include a "Concepts in this digest" section right after the source list.** The reader is a strong product designer but not necessarily an infrastructure expert, and these digests get archived to Obsidian. The concepts section doubles as a searchable personal AI vocabulary that builds up over time. Rules: 4-6 terms max, one line each, plain English. Only include concepts that *actually appear* in the digest. Skip terms the reader obviously knows (Claude, model, prompt, API). Include terms like: harness, agent, evaluator, context window, context rot, sandbox, RAG, MCP, agent memory, tool call, specific named SDKs/frameworks.

- **Link every concept term to a primary source.** Each term in the concepts section gets the bolded term wrapped in a markdown link to the most authoritative source where someone could go deeper. Priority order:
  1. **Official docs page** for the specific feature or concept (e.g. `https://code.claude.com/docs/en/routines` for Anthropic's Routines, `https://platform.claude.com/docs/en/managed-agents/dreams` for Dreams). Always prefer this when it exists.
  2. **Original or authoritative article** if no docs exist (e.g. Simon Willison's tag page for "vibe coding," the original paper for an academic concept).
  3. **No link** if neither is findable. Don't link to the recap article from this digest's source list, that's already linked at the top.

  Format: `- **[Term](url)** (Vendor, if relevant): definition.` Wrap only the term in the link, not the definition. The link should resolve to a real current page; use `web_fetch` to verify if uncertain.
- **Prefer concrete examples over abstract claims.** "The agent runtime contract is now a real product surface" is abstract and forgettable. "If your product runs agents for more than a few minutes, containers will die and sessions will resume — that's a UX surface most products fumble" is concrete and sticks. When you find yourself reaching for industry-speak ("load-bearing," "first-class," "primitives"), stop and rewrite with verbs and nouns from regular life.
- **In the body, use glossed terms freely without re-explaining them.** That's the point of the concepts section — it primes the reader so the synthesis flows.
- **Use a direct, concrete voice register.** No fluff. **Absolutely no em dashes anywhere in the output.** This is a hard rule, not a preference. Use commas, periods, parentheses, or sentence breaks instead. Watch en dashes too if they're being used like em dashes. When in doubt, end the sentence and start a new one.
- **Make source names clickable inline.** When a theme's synthesis sentence mentions a source by name (a publication, a person, or a specific piece), make the first mention a markdown link to the URL. Examples: "[OpenAI](https://...) shipped something similar this week," "[Vikas Kansal](https://...) lays out the new playbook." Link the first mention only per theme, not every reference. Also link source names in the `*Sources: ...*` line at the end of each theme. Do NOT link names in the headline paragraph (would look cluttered with 4+ links in one sentence). Do NOT link inside bullets (they're scannable specifics, links would clutter).

  Why: the source list at the top has the URLs, but if a reader is reading a theme and wants to click through to the source mentioned, they shouldn't have to scroll back up.
- **Each theme uses this structure: bold lead, brief synthesis sentence, then 2-4 short bullets.** The bold lead is the takeaway someone scanning the digest in 30 seconds should walk away with. The synthesis sentence (1-2 sentences, plain prose) explains why this matters and what it connects to, the part that bullets cannot do. The bullets carry the specifics: concrete claims, examples, implications, each one short enough to read in 2 seconds. End with `*Sources: ...*` on its own line.

  Why this format: pure prose makes scanning hard. Pure bullets make synthesis impossible. The bold lead and the synthesis sentence preserve the connective tissue that makes this a digest rather than a list, while the bullets give the eye something to land on. Keep each theme under ~80 words total. If you can't fit the idea in 80 words, the idea isn't sharp enough yet, rewrite it.
- **Cite real specifics from the sources**, not vague paraphrases.
- **No "Source notes" section at the bottom.** Archival per-source detail is out of scope.
- **Length target: under 5 minutes of reading** (~1100-1300 words including source list, concepts section, and themes). The concepts section costs ~100-150 words; that's its budget. If you're over, cut from the themes first (sharper writing, fewer sentences), not from the concepts section or "Skip-worthy."

### Step 4 — Save the file

Save to `/mnt/user-data/outputs/` with filename: `{YYYY-MM-DD}-ai-digest.md`. Use today's date.

If multiple digests run on the same day, append a slug from the top theme: `{YYYY-MM-DD}-ai-digest-{theme-slug}.md`.

After saving, call `present_files` so the user can download it.

### Step 5 — Send via Gmail

Use the Gmail tool to send the digest to the user's own email address.

- **Subject line:** `[AI Digest] {YYYY-MM-DD} — {top theme}`
  - Example: `[AI Digest] 2026-05-10 — Harnesses as the load-bearing abstraction`
  - The theme should match the "headline" of the digest, paraphrased to ~5-8 words
- **To:** the user's own Gmail address (the one connected to the Gmail tool — if not obvious, ask once and remember for the rest of the session)
- **Body:** the full markdown content of the digest

To call Gmail, use `tool_search` with a query like "gmail send email" to load the tool, then call it with the parameters it specifies. Do not guess Gmail tool parameter names — look them up via tool_search.

If Gmail isn't connected for this session, save the file as normal and tell the user: "Gmail isn't connected — file saved, you can forward it yourself or connect Gmail in settings."

### Step 6 — Briefly confirm in chat

After saving and sending, give a short chat-side summary: the headline sentence, the three theme titles (just the titles), and "saved to Obsidian and sent to your inbox." Don't reproduce the full digest in chat.

In FIND MODE, also briefly mention what you searched and how many candidates you considered, so the user can calibrate trust: "Searched 8 sources, found 6 posts from the last 7 days, used 5 in the digest."

---

## Edge cases

- **Sources span very different topics:** there may genuinely be no through-line. The "headline" should say so honestly. Then treat the three themes as the three best ideas across the set, even if unrelated.
- **One source dominates the digest:** at least 1 theme should draw from a different source so the "synthesis" framing is earned.
- **Paywalled article:** if `web_fetch` returns a paywall stub, tell the user and ask them to paste the content, or proceed without if 3+ usable sources remain.
- **FIND MODE returns nothing:** offer to widen to 14 days. If still nothing, tell the user honestly. Don't dig deeper for filler content.
- **User runs FIND MODE twice in a week:** the skill doesn't remember what it included last time. Tell the user this when relevant: "Heads up, some of these may overlap with last week's digest."
- **Source has nothing for a design engineer:** include it in "Skip-worthy" with a one-liner, not in the themes.

---

## What good looks like

A successful digest is one where the user can read it in under 5 minutes, walk away with three sharp ideas worth acting on, and know what *not* to spend more time on. Three months later, the digest alone should be enough to remember the through-line of that week's AI thinking without re-opening the sources.

If the digest reads like three summaries stacked on top of each other, it failed. The synthesis — the act of finding what's true across sources — is the entire job.
