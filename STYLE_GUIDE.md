# SSW Rule Style Guide (our voice)

Distilled from our authored rules in `SSWConsulting/SSW.Rules.Content`. Use this as the source of truth for tone, structure, and component choices when drafting. The SKILL.md house rules override anything here.

## 1. Voice and tone

**Direct, conversational, technical.** No throat-clearing, no marketing language, no academic hedging.

- Sentence rhythm: short. 7-15 words is the sweet spot. Punchy openers.
- Active voice. "Use worktrees" not "Worktrees should be used".
- "You / your" throughout. Reserve "we / our" for SSW-specific business framing (event-booth-success, cc-the-client).
- Recommendations are affirmative: "Use X because Y." Not "It is recommended that one might consider X."
- Warnings are blunt: "Do NOT...", "Never...". Capitalised NOT / NEVER is OK for emphasis.
- "Should" is rare, "must" is rarer, "you can" / "you'll want to" appear more often.
- Hedging only when the corpus genuinely allows ambiguity ("most valuable when...", "often...").

### Punctuation tics (CRITICAL)

- **No em dashes (—) or en dashes (–).** Anywhere. Replace with: regular hyphen `-`, parentheses, commas, or a semicolon. Even when grammar prefers a dash, use a hyphen.
- Bullet leads use ` - ` between the bold term and the explanation: `**Term** - explanation`.
- Bold for term emphasis (**custom agent**, **design system**), not for sentence stress.
- Ellipses sparingly, only for trailing thought.
- Code spans for filenames, flags, env vars: `.env`, `--worktree`, `PLAN.md`.

### The "Without X / With X" contrast (one of our tics)

When introducing a tool that fixes a workflow problem, frame it as a paired contrast:

> **Without worktrees** - Two Claude Code sessions share the same directory. Agent A is refactoring auth while Agent B is fixing a payment bug. Agent B's tests fail because A just renamed a shared utility mid-refactor.
>
> **With worktrees** - Each session gets its own isolated copy. Agent A refactors auth in `worktrees/auth-refactor/`, Agent B fixes payments in `worktrees/payment-fix/`. Both work independently and merge cleanly when done.

Almost always rendered as two paired `<boxEmbed style="greybox">` callouts with `figurePrefix="bad"` then `figurePrefix="good"`.

## 2. Frontmatter (do NOT modify, but understand)

The SSW tooling populates these. Reference only:

| Field | Notes |
|---|---|
| `type` | `rule` (newer rules) |
| `title` | Question form: `Do you ...?`. Emoji optional but common for sprint / email rules. |
| `uri` | kebab-case slug |
| `categories` | List of mdx paths under `categories/`. A rule may span multiple categories. |
| `authors` | Ordered list. First author = primary writer. |
| `related` | Other rule mdx paths. Helps cross-linking. |
| `guid` | UUID |
| `seoDescription` | 50-100 chars. Imperative voice: "Learn how to...", "Use...", "Discover...". |
| `sidebarVideo` | Optional shorts URL |
| `created`, `createdBy`, `lastUpdated`, `lastUpdatedBy` | Metadata, auto-managed |

## 3. Body skeleton

```
<intro paragraphs>             # 1-3 short paragraphs framing the problem; NO links yet
<endIntro />
<optional youtubeEmbed>        # short demo, near the top
## Why <topic> matters         # value framing, bulleted props
## When should you use ...?    # scenarios, paired greybox examples here
## How do you use ...?         # mechanics, often with ### subsections per tool
<optional comparison table>
<optional ## Implementation tips>
<optional ## Things to remember>
***
### Learn more
* [SSW: Related Rule](/slug)
* [External Doc](https://...) - one-liner
```

### Intro shape

- Paragraph 1: the pain. What goes wrong if you don't follow this rule.
- Paragraph 2 (optional): the thing this rule introduces, ideally with bite.
- Paragraph 3 (optional): why it's the right answer.
- **No external links in the intro.** Hook the reader first.
- 1-3 paragraphs total, then `<endIntro />`.

**Paragraph 2 examples - flat vs with bite:**

| Flat (avoid) | With bite (use) |
|---|---|
| *"`CLAUDE.md` is a markdown file Claude Code reads on startup. It tells the Agent your conventions."* | *"`CLAUDE.md` is the brief you'd give a new hire on day one - except this hire reads it every single time they open the repo."* |
| *"Git worktrees let you check out multiple branches at once in separate directories."* | *"Git worktrees solve this issue by giving each session its own isolated copy of the codebase, while sharing the same repository history."* (from `git-worktrees`) |
| *"Plan review helps catch issues before implementation."* | *"Reviewing the plan is what separates professional AI-assisted development from vibe coding."* (from `review-ai-plans`) |

Bite comes from: a concrete contrast, a sharper opinion, a memorable framing. Not adjectives.

### Section headings

- Almost always question or "Why / When / How" form.
- Question form examples: "What are Git worktrees?", "Why plan review matters", "When should you use Git worktrees?", "How do you use X with Y?"
- Statement form is acceptable for tooling subsections: `### Claude Code (Recommended)`, `### OpenAI Codex`, `### Manual setup (any tool)`.

### Bullet lists

- 2-5 bullets per list. Avoid walls of bullets.
- Bold lead-in then ` - ` then one-line explanation. No trailing period unless a full sentence.
- Example: `* **Parallel AI Agent sessions** - Running multiple AI Agents on separate tasks simultaneously`

### Ending

- Always `***` separator then `### Learn more`.
- 3-6 bullets: internal SSW rules first, then official docs, then blog posts / GitHub repos.
- Format: `* [Link text](URL) - optional one-sentence context`.
- **No closing recap paragraph.** The list is the ending.

## 4. JSX components: when to reach for which

### `<endIntro />`
Mandatory. After 1-3 intro paragraphs.

### `<boxEmbed style="info">` - context / clarification
Background or research callouts. Things the reader might not know that aren't part of the main narrative.

> **Fun fact:** Git worktrees has been around as a built-in feature of Git since 2015...

### `<boxEmbed style="tips">` - pro advice / optimisation
Optional shortcuts, non-mandatory enhancements.

> **Tip:** The summary should be focused on the Dones and any special highlights.

### `<boxEmbed style="warning">` - gotchas / security / correctness
Direct, terse. Often opens with `**Warning:**` or a bare `Do NOT ...`.

### `<boxEmbed style="greybox">` - good/bad examples
Almost always paired (`figurePrefix="bad"` then `figurePrefix="good"`). 3-8 lines of content. Bold lead-in optional. Used to contrast workflows, code, or outcomes.

### `<youtubeEmbed>`
Near the top (after `<endIntro />`) or inside a section that needs visual support.
- Description must include duration: `Video: <Title> (<N> min)`.
- Optional emoji prefix on title: ✅ for "Good Example", 🤖 for AI-generated, etc.

### `<imageEmbed>`
- `alt` is a real alt-text describing the image.
- `figure` is a one-sentence caption explaining what it shows AND why it matters in context. Not just a label.
- `size`: `large` for screenshots that need detail, `medium` for diagrams, `small` for icons.
- `showBorder={true}` for screenshots, `{false}` for product shots.
- `src`: `/uploads/rules/<slug>/<filename>` (matches the rule's folder).

### `<emailEmbed>`
For email templates only. Inside `body={<>...</>}`, escape braces: `&#123;&#123; PLACEHOLDER &#125;&#125;`. Less-than / greater-than become `&lt;` / `&gt;`.

### Tables
Plain markdown tables. Use a "Recommended" marker in the header for the preferred column. Use ✅ / ❌ / Partial / N/A for cell content where appropriate.

## 5. Linking conventions

- **Reference, don't repeat.** When linking to another SSW rule or external doc, summarise in one line and link out. Only quote inline if the quoted point is load-bearing for understanding.
- **Inline links inside prose** for cross-references to related rules: `See [Do you review your AI coding plans?](/review-ai-plans)`.
- **Bare URLs are never OK.** Always wrap in markdown link syntax with descriptive text.
- **No links in the intro.** Hook the reader first.
- **`### Learn more` bullets** use format: `* [Link text](URL) - optional one-sentence context`. The dash separator is a regular hyphen, NOT an en dash.
- **External rule references** use absolute paths starting with `/`: `(/review-ai-plans)` not `(https://www.ssw.com.au/rules/review-ai-plans)`.

## 6. Code blocks

- Languages: bash > markdown > yaml > js/ts > python (in that rough order of frequency).
- Length: 3-12 lines for snippets, 20-50 for templates. Rarely over 60.
- Inline comments explain WHY, not WHAT: `# Navigate and start your agent`.
- Placeholder convention: `{{ UPPERCASE_NAME }}` or `{{ Name With Spaces }}` in templates.

## 7. Topic-specific patterns

### AI workflow rules (git-worktrees, agentic-workflows, build-custom-agents)
- Heavy use of `### <Tool Name>` subsections under `## How do you...?`
- Recommended tool gets `(Recommended)` in heading
- Always end with `### Manual setup (any tool)` or equivalent for tool-agnostic fallback
- Comparison table when 3+ tools are discussed

### Sprint ceremony rules (sprint-review-retro-email, sprint-forecast-email)
- Heavy `<emailEmbed>` and `<imageEmbed>` use
- Tables for sprint backlog snapshots
- Sections numbered with `1\.`, `2\.` (escaped period) when ordering matters in the email template

### Sales / business rules (use-ai-receptionist, event-booth-success)
- More prose, fewer code blocks
- Often a `## Why adopt X?` section followed by `## Implementation tips` (numbered) and `## Things to remember` (bulleted)
- Greybox examples for good/bad practice (posture, booth setup, email tone)

### Decision aid / comparison rules (review-ai-plans, when-to-use-skills-agents-...)
- Mandatory comparison table near the end
- Each option gets a `### <Option Name>` subsection with: lead paragraph, "Key features" bulleted list, and a callout for limitations or caveats

## 8. Non-obvious tics worth copying

1. **Open with the pain.** First paragraph describes what breaks without this rule. No "In this rule we will..." preambles.
2. **Question-form headings throughout.** Not just the title.
3. **Bold lead-in on bullets.** `**Term** - explanation`.
4. **`(Recommended)` in headings** for the preferred tool / option.
5. **Code-spans for filenames and flags.** Always.
6. **No closing recap.** Last thing the reader sees is the `### Learn more` list.
7. **Captions explain context, not just identify.** "Figure: Plannotator's diff view shows exactly what changed between plan versions after an AI revision" not "Figure: Plannotator screenshot".
8. **Video descriptions include duration.** Format: `Video: <Title> (<N> min)`.
9. **Paired greybox examples** for before/after, good/bad. Never just a "good" without context.
10. **Placeholders are `{{ UPPERCASE }}`.** Not `[BRACKETS]` or `<ANGLE>`.
11. **Trailing rules block.** `***` then `### Learn more`. Both are mandatory.
12. **No em / en dashes.** Even when grammar wants one, use `-`.

## 9. Reference rules by cluster

If the topic needs tone calibration, fetch ONE of these (don't fetch more than one - context is precious):

```bash
gh api "repos/SSWConsulting/SSW.Rules.Content/contents/public/uploads/rules/<slug>/rule.mdx" \
  -H "Accept: application/vnd.github.raw"
```

- **AI workflow**: `git-worktrees`, `agentic-workflows`, `build-custom-agents`, `when-to-use-skills-agents-subagents-mcps-plugins`
- **AI integration**: `playwright-with-ai`, `ai-with-design-system`, `mcp-servers-for-context`
- **Sprint ceremonies**: `sprint-review-retro-email`, `sprint-forecast-email`, `what-happens-at-a-sprint-review-meeting`
- **Sales / business**: `use-ai-receptionist`, `event-booth-success`, `cc-the-client-whenever-possible`
- **Plan / review tooling**: `review-ai-plans`, `write-agents-md`

## 10. Anti-patterns - generic-AI tells to cut

The hardest part of writing in our voice is recognising when a draft slips into "competent but bloodless" prose that any LLM would produce. Sweep the draft for these patterns specifically, because they pass the structural checklist but fail the voice check.

### Specificity floor (mandatory bullet check)

Every bullet in a value-prop or feature list must name at least one of:

- A specific command, flag, or filename: `pnpm test`, `--worktree`, `PLAN.md`
- A real number, duration, or limit: `400 ms`, `12 files`, `30 minutes`
- A concrete failure mode or anti-pattern it prevents: "Stripe webhooks retry on 5xx", "Migrations need `--shadow` locally"
- A named tool, product, or proper noun: Plannotator, Claude Code, GitHub Copilot

If a bullet only contains adjectives or abstract benefits ("better", "faster", "cleaner", "improved"), **cut it.** Don't try to rescue it - the bullet adds no information the reader didn't already have.

### Vague benefit bullets

These sound technical but say nothing concrete. Cut them or rewrite with a specific outcome / cost / tool.

| Generic AI bullet | Why it's flagged | Our rewrite |
|---|---|---|
| **Cheaper context window** - A focused brief beats Claude grepping the repo | Abstract resource claim, no concrete number / scenario | Cut entirely OR replace with a real failure: *"Without a brief, Claude reads 12 files on every cold start just to find your test command"* |
| **Better developer experience** - Improves how engineers work | Pure marketing-speak | Cut. Show the experience improvement in a greybox example instead |
| **Streamlined workflow** - Reduces friction across the team | Says nothing | Cut or rewrite as a specific saved step |
| **Increased productivity** - Get more done | Filler | Cut |
| **Improved code quality** - Cleaner, more maintainable code | Abstract | Replace with a named anti-pattern this rule prevents |
| **Future-proof** - Built to last as your stack evolves | Marketing | Cut |
| **Best-in-class** - Industry-leading approach | Marketing | Cut |

### Throat-clearing openers

We never open a rule with framing prose. Cut these on sight.

- *"In this rule, we'll explore..."*
- *"When working on X, you often need to..."* (only OK if the next clause is a concrete failure)
- *"Modern software development requires..."*
- *"It's important to consider..."*
- *"There are several ways to..."*

### Closing recap paragraphs

The rule ends at the `### Learn more` bullet list. **Always.** Never write a closing paragraph like:

- *"In summary, X helps you Y..."*
- *"By following these practices, you'll..."*
- *"Adopting X is a quick win: you cut costs, protect team focus, and deliver instant value."* (this one has appeared in older corpus rules but we avoid it)

### Tidy parallel structure

Three bullets that all start with the same gerund (*"Improving X / Reducing Y / Enhancing Z"*) read like an LLM filled a template. Break the symmetry: vary sentence shape, lead with the most concrete bullet, drop the third one if it's filler.

### Workshop-clean voice

Our rules have *bite*. They use words like "nightmare", "breaking", "collide", "footgun", "slop". Compare:

- Generic AI: *"Without proper isolation, parallel sessions may experience conflicts."*
- Our voice: *"But sharing the same working directory would be a nightmare. File changes from one session will collide with the changes from others, creating merge conflicts, and breaking things."*

If a sentence reads tidy and explanatory, consider whether it has any real opinion or specificity. If not, rewrite with a concrete detail or cut.

### Imperative-statement `###` subsections

Action-step subsection headings like `### Generate the first draft with /init` or `### Update it whenever Claude gets it wrong` are NOT in the corpus. Our `###` subsections are either:

- A proper-noun tool: `### Claude Code (Recommended)`, `### OpenAI Codex`, `### Plannotator (Recommended)`
- A question: `### How do you use it with Y?`
- Or folded into flat prose under a single `##` heading

If you have three action-step `###` subsections, that's a sign you should collapse them into one `##` section with flowing prose.

### "Magical / seamless / effortless" adjectives

These almost always indicate marketing-speak. Cut and replace with a concrete mechanism: what does the thing actually do? What's the input / output?

## 11. Final draft checklist

Before showing the draft to the user, sweep through:

- [ ] No em dashes (—) or en dashes (–) anywhere in the body. Grep the draft for `—` and `–`.
- [ ] **Grep for named anti-pattern phrases**: `cheaper context`, `better developer experience`, `streamlined`, `future-proof`, `best-in-class`, `magical`, `seamless`, `effortless`, `industry-leading`. Any hit = rewrite or cut.
- [ ] **Every value-prop bullet passes the specificity floor** (§10): names a command, number, failure mode, or proper noun. No adjective-only bullets.
- [ ] `<endIntro />` is present after the intro.
- [ ] Intro has no external links.
- [ ] All `##` and most `###` headings are question or Why/When/How form. Imperative-statement `###` only allowed for proper-noun tool names.
- [ ] All bullet lists with explanations use `**Bold** - explanation`.
- [ ] `### Learn more` block exists, has 3-6 bullets, `***` separator above it.
- [ ] No closing recap paragraph after `### Learn more`.
- [ ] Code spans wrap filenames, flags, env vars.
- [ ] If a `<youtubeEmbed>` is included, the description has a `(N min)` suffix.
- [ ] If `<imageEmbed>` is used, captions explain context not just label.
- [ ] Tools / options compared in a table have a `(Recommended)` marker.
- [ ] No "we will discuss" or "in conclusion" filler.
- [ ] Placeholders use `{{ UPPERCASE }}`, escaped as `&#123;&#123; ... &#125;&#125;` if inside JSX.
- [ ] **Sibling mirroring declared**: if the topic is close to an existing rule, state in the chat handoff which sibling you mirrored and which 2 structural choices you copied from it.
