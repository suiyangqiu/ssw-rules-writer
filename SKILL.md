---
name: write-ssw-rule
description: Draft an SSW Rule in our voice and house style. Two modes - Mode A (default) edits `public/uploads/rules/<slug>/rule.mdx` on the current branch and pushes; Mode B drafts the rule and renders it to a styled HTML preview at `~/Downloads/ssw-rule-preview-<slug>.html` (for when there's no branch yet, or the user asks for a draft / preview / "render as HTML"). Trigger ONLY on the slash command `/write-ssw-rule`. The skill never creates the PR or the rule folder. In Mode B, the skill also handles cleanup when the user says they're done.
---

# Write SSW Rule (our voice)

This skill drafts an SSW Rule body in our voice. It runs in one of two modes depending on whether a branch + stub mdx already exist:

- **Mode A** (default) - edits the body of an existing `rule.mdx` on the current branch, commits, pushes.
- **Mode B** - drafts the rule and renders it to a local HTML preview file styled to match SSW Rules, for review without a branch. Cleans up the file on user request.

## Mode selection (do this FIRST)

Before starting the workflow, decide which mode to use:

**Choose Mode B (draft + HTML preview) if ANY of these apply:**
- The user's prompt explicitly asks for a "draft", "preview", "render as HTML", "for me to read", "for me to review", "no branch yet", or similar
- The current working directory is NOT a clone of `SSWConsulting/SSW.Rules.Content`
- The user references external resources (blog posts, docs, repos) as starting material rather than pointing at a scaffolded file
- Mode A's file-location step (below) finds zero rule.mdx files

**Choose Mode A (edit + push) if ALL of these apply:**
- The user is in a `SSWConsulting/SSW.Rules.Content` clone
- There is a target `rule.mdx` on the current branch (modified, untracked, or stub)
- The user did not explicitly ask for a preview

If Mode A's preconditions partially hold but the user asked for a draft, **prefer Mode B and confirm with the user**. Don't push to a real branch unless that's clearly what the user wants.

The Mode B cleanup flow (deleting the HTML preview when the user says "done") is described in its own section at the bottom of this file.

## House rules (override anything else)

1. **No em dashes (—) or en dashes (–) anywhere.** Use a regular hyphen `-` even when grammar would prefer a dash. This applies to prose, callouts, bullet leads, table cells, code comments, captions - everywhere.
2. **Reference docs, don't repeat them.** When citing existing SSW rules, official docs, or external guides, link out and summarise in one line. Only quote inline if the point is load-bearing for the reader's understanding (a critical command, a specific gotcha, a non-obvious default).
3. **Question-form headings.** Most `##` and `###` headings should be a question or "Why / When / How" framing, not a bare noun.
4. **End every rule with `***` separator then `### Learn more`** - 3-6 bulleted external/internal links, never a closing summary paragraph.
5. **`<endIntro />` is mandatory** after 1-3 short intro paragraphs that set up the problem.
6. **All JSX components are self-closing or use `body={<>...</>}` JSX fragments** (see COMPONENTS section below).

## Mode A workflow (edit + push)

### 1. Locate the target file

Run in parallel:

```bash
git rev-parse --show-toplevel          # confirm we're in a repo
git remote -v | head -3                # confirm we're in SSW.Rules.Content
git rev-parse --abbrev-ref HEAD        # current branch
git diff --name-only main...HEAD       # files changed on this branch vs main
git status --short                     # any uncommitted changes
```

The target is the `public/uploads/rules/<slug>/rule.mdx` that appears in the diff. Cases:

- **Exactly one rule.mdx**: that's the target.
- **Multiple rule.mdx files**: ask the user which one via AskUserQuestion.
- **None on this branch but one untracked**: that's the target.
- **None anywhere**: stop. Tell the user the stub doesn't exist yet and ask them to scaffold it first.

If the remote is not `SSWConsulting/SSW.Rules.Content`, stop and ask before proceeding.

### 2. Read the existing file

Read the full mdx file. Expect:
- Frontmatter is already populated by SSW tooling (title, uri, authors, categories, guid, created, etc). **Do not touch frontmatter** unless the user explicitly asks. The skill's job is the body only.
- Body may be empty, a stub ("TODO"), or a partial draft. Treat partial drafts as starting context, not as something to ignore.

### 3. Load the style guide

Read `STYLE_GUIDE.md` from the skill folder for the full pattern reference. It encodes structural patterns (intro shape, section sequence, JSX usage, prose tics). Use it as the source of truth for tone and structure decisions.

### 4. Ask clarifying questions

Use the AskUserQuestion tool with these four questions (single message, all at once):

1. **Audience** (single-select) - who is this rule written for?
   - Developers (AI-assisted dev, tooling, infra)
   - Project / Scrum (PMs, SMs, POs, sprint ceremonies)
   - Business / Sales (consultants, sales, events, client comms)
   - Mixed - tech and non-tech readers
2. **Angle** (single-select) - what is the rule doing?
   - Introducing a new tool / practice
   - Codifying an existing best practice
   - Comparing options / decision aid
   - Calling out a common mistake
3. **Length / depth** (single-select)
   - Short (~300 words, 2-3 sections)
   - Standard (~600 words, 3-4 sections)
   - Deep dive (~1000+ words, 4-6 sections with subsections)
4. **Structural elements to include** (multi-select) - which JSX/structural patterns should the draft use?
   - Paired good/bad greybox examples
   - Comparison table (when multiple tools/options exist)
   - YouTube embed
   - Inline image(s)
   - Tips / warning callouts
   - Code blocks
   - "Without X / With X" contrast paragraph

If the user picks "Comparison table" or "Inline images", ask one follow-up to gather the specifics (tools to compare; image paths). For YouTube, ask for the URL and a short title.

### 5. Consult tone siblings (often mandatory)

Fetch 1-2 existing rules to calibrate tone and to check for topic overlap.

**Mandatory topic-overlap check**: if the new rule's topic sits next to one we have already written, fetch THAT specific sibling and mirror its structural choices. Don't just "calibrate vibes" - copy the heading pattern, the section sequence, the callout types. Examples of overlap:

- New rule about `CLAUDE.md` / project briefs → fetch `write-agents-md`
- New rule about a parallel-execution AI workflow → fetch `git-worktrees`
- New rule about a sprint ceremony artifact → fetch `sprint-review-retro-email` or `sprint-forecast-email`
- New rule comparing AI tools / plan reviewers → fetch `review-ai-plans` or `when-to-use-skills-agents-subagents-mcps-plugins`
- New rule about an AI receptionist / call-handling tool → fetch `use-ai-receptionist`

**Tone-only calibration (no strong overlap)**: pick 1 from the same cluster:

- AI workflow: `git-worktrees`, `agentic-workflows`, `build-custom-agents`, `when-to-use-skills-agents-subagents-mcps-plugins`
- AI integration: `playwright-with-ai`, `ai-with-design-system`, `mcp-servers-for-context`
- Sprint ceremonies: `sprint-review-retro-email`, `sprint-forecast-email`
- Sales / business: `use-ai-receptionist`, `event-booth-success`, `cc-the-client-whenever-possible`

Fetch via:

```bash
gh api "repos/SSWConsulting/SSW.Rules.Content/contents/public/uploads/rules/<slug>/rule.mdx" \
  -H "Accept: application/vnd.github.raw"
```

Don't fetch more than 2 rules - context is precious.

### 6. Draft the body

Compose the body following STYLE_GUIDE.md. Structural skeleton (adapt to length):

```
<1-3 short intro paragraphs framing the problem, NO links inside>

<endIntro />

<optional YouTube embed near the top>

## Why <topic> matters   (or)   ## What is <topic>?

<2-4 sentences + bulleted list of value props with bold lead-ins>

## When should you use <topic>?

<scenarios, optionally a "Without X / With X" greybox pair>

## How do you use <topic>?

<implementation detail, may have ### subsections per tool/variant>
<code blocks if relevant>
<tips/warning boxEmbeds where useful>

## (Optional) Comparison table OR Implementation tips OR Things to remember

<optional final body section>

***

### Learn more

* [SSW: Related Rule Name](/related-rule-slug)
* [External Doc Title](https://example.com/url) - one-line context
* ...
```

Drafting rules (in priority order):

1. **Apply the house rules above before anything else.** Especially: no em/en dashes, no doc duplication, question-form headings, `<endIntro />`, `### Learn more` ending.
2. **Paragraph 1 must contain a CONCRETE failure mode.** A specific symptom, a real broken thing, a named cost. "Without X, every new session starts cold" is too abstract. "Without X, you spend the first 10 minutes of every session explaining the same three gotchas you explained yesterday" is concrete. No "When working on X..." setups - lead with the pain.
3. **Paragraph 2 names the fix and what it changes.** Not "in this rule we will explore". Just say what the thing is and what it gives you.
4. **`###` subsections may use statement form ONLY for proper-noun tool / product names** (`### Claude Code (Recommended)`, `### OpenAI Codex`). Action-step subsections (`### Generate the first draft`, `### Update it whenever X`) must be questions, or folded into flat prose under a single `##`.
5. **Bullet lists have bold lead-ins followed by ` - ` then explanation.** Example: `* **Parallel AI Agent sessions** - Running multiple agents on separate tasks simultaneously`. No trailing periods on bullets.
6. **Use "you / your" throughout.** Avoid "we / our" except for SSW-specific business context.
7. **Be direct on recommendations.** "Use X because Y" not "It is recommended that one might consider X". Hedge only when the corpus genuinely allows ambiguity.
8. **Mark recommended options with `(Recommended)`** in section headings or table cells, not in prose.
9. **Placeholder convention is `{{ UPPERCASE_NAME }}`** in templates. In JSX bodies, escape braces as `&#123;&#123; NAME &#125;&#125;`.
10. **Sentence rhythm: short.** 7-15 words is the sweet spot. Two short sentences beat one long one.
11. **Every video embed description must include a duration.** Format: `Video: <Title> (<N> min)` - optional ✅ / 🤖 prefix on title is fine.
12. **Don't add a closing recap paragraph.** The `### Learn more` list is the ending.

### 6.5 De-genericise pass (mandatory)

Before showing the draft to the user, read it back line by line against the fetched sibling rule. For every sentence and bullet, ask:

- **Could this sentence appear in any generic AI-written blog post?** If yes, either cut it or rewrite with a concrete detail.
- **Does this bullet name a specific outcome, tool, or cost?** Or is it a vague benefit like *"better developer experience"*, *"streamlined workflow"*, *"cheaper context window"*? Vague benefit bullets must be cut or replaced.
- **Does this paragraph have a sentence we wouldn't write?** Watch for: workshop-tidy phrasing, hedged claims, abstract framings, "competent but bloodless" prose. Our rules sound like a friend explaining at a whiteboard.
- **Does this section duplicate a sibling rule's structure when it should mirror it?** If the new rule is the close cousin of an existing one (e.g. `CLAUDE.md` ↔ `AGENTS.md`), copy the sibling's section sequence and callout choices instead of inventing fresh structure.

Run STYLE_GUIDE.md §10 (anti-patterns) and §11 (final checklist) as a sweep. Anything that matches is a flag. Rewrite the flagged content before showing the draft to the user.

### 7. Show the draft for approval

Print the full draft to the chat in a fenced ```` ```markdown ```` block. Above the draft, declare:

- **Sibling rule mirrored** (if any): name the rule and the 2 structural choices copied from it.
- **De-genericise pass summary**: 1-2 lines on what §6.5 caught and rewrote (or "no flags" if nothing fired).

Then ask: "Approve, revise, or cancel?" Do not write to the file or commit yet. If revisions are requested, iterate in chat until approved.

### 8. Write, commit, push

On approval:

1. Use `Edit` (preferred) or `Write` to replace the body of the mdx file. Leave the frontmatter untouched.
2. Stage just that file: `git add <path/to/rule.mdx>`.
3. Commit with a message: `Draft <rule title>` (no "Co-authored-by" footer unless the user asks).
4. Push to the current branch's upstream: `git push`. If no upstream is set, ask the user before running `git push -u origin <branch>` (per our confirm-before-push preference).

Stop after the push. Do not open / update the PR - that's already handled by SSW tooling.

## Mode B workflow (draft + HTML preview)

Mode B follows Mode A's structure with two substitutions: skip the file-location / read step, and render an HTML preview instead of committing.

### B1. Gather the rule identity

There's no scaffolded file to read frontmatter from. Ask the user (single AskUserQuestion call with a free-text fallback via "Other"):

- **Working title** - the question-form title (e.g. *"Do you keep a CLAUDE.md to brief your AI Agent?"*)
- **Slug** - kebab-case URI (e.g. `claude-md-files`). If the user doesn't supply one, propose one derived from the title and confirm.
- **Category** - the SSW rules category the rule belongs to (best-guess from the topic, can ask the user to confirm).

You're not writing frontmatter, but you need title / slug / category for the HTML preview's header and breadcrumb. Don't ask if the user already supplied them in their prompt.

### B2. Read any provided source materials

If the user gave you URLs, local files, or repos as starting points, fetch / read them in parallel with the clarifying questions in B3. Common sources:

- Local files: use `Read` directly on the path
- Public web URLs: `WebFetch` with a focused prompt
- GitHub repos: `WebFetch` on the repo URL, or `gh api` for specific files
- SSW People page: `WebFetch` (note: the rules listing is JS-rendered; fetch source repo instead)

Treat these as primary research, not as text to paste in. Per house rule #2, summarise + link, don't duplicate.

### B3. Clarifying questions, style guide, sibling rules, draft, de-genericise

Same as Mode A steps 3-6.5. The AskUserQuestion call, style guide load, sibling-rule fetch, drafting rules, and de-genericise pass are all unchanged.

### B7. Show the draft for approval (Mode B variant)

Print the draft to chat as a fenced ```markdown block, same as Mode A. Above the draft, include:

- **Sibling rule mirrored** declaration (same as Mode A)
- **De-genericise pass summary** (same as Mode A)
- **Source materials used** - one-line list of what you read in B2

Ask: "Approve and render to HTML, revise, or cancel?"

### B8. Render HTML preview and open

On approval:

1. Read `~/.claude/skills/write-ssw-rule/PREVIEW_TEMPLATE.html` (the SSW-styled scaffold).
2. Substitute the placeholders (see the template comments for the full list - title, slug, category, body HTML, learn-more HTML, etc).
3. Convert the markdown body to HTML using the MDX → HTML mapping below.
4. `Write` the rendered file to `~/Downloads/ssw-rule-preview-<slug>.html`.
5. **Open the file automatically** via Bash: `open ~/Downloads/ssw-rule-preview-<slug>.html`. Do not ask the user first - the open is part of the render step. The user will see the preview load in their default browser.
6. Tell the user the path in chat (one line) so they have it for reference.

Do not commit anything. Do not modify any rules-repo files. The preview is purely local.

### MDX → HTML conversion mapping (Mode B only)

When converting the draft body to HTML, translate as follows:

| MDX construct | HTML equivalent |
|---|---|
| `<endIntro />` | `<div class="end-intro">endIntro</div>` |
| `<boxEmbed style="info" body={<>...</>} figurePrefix="..." figure="..." />` | `<div class="box info"><p>...</p>` + (if figure not empty) `<span class="figure <prefix>">...</span>` + `</div>` |
| `<boxEmbed style="tips" ... />` | Same shape, `class="box tips"` |
| `<boxEmbed style="warning" ... />` | Same shape, `class="box warning"` |
| `<boxEmbed style="greybox" figurePrefix="bad" ... />` | `<div class="box greybox">` + body + `<span class="figure bad">...</span></div>` |
| `<boxEmbed style="greybox" figurePrefix="good" ... />` | Same shape, `<span class="figure good">` |
| `<youtubeEmbed url="..." description="..." />` | `<div class="box info"><p><strong>Video:</strong> <a href="<url>"><description></a></p></div>` |
| `<imageEmbed src="..." alt="..." figure="..." />` | `<figure><img src="<src>" alt="<alt>" /><figcaption>Figure: <figure></figcaption></figure>` |
| Markdown `**bold**` | `<strong>...</strong>` |
| Markdown `*italic*` | `<em>...</em>` |
| Inline `` `code` `` | `<code>...</code>` |
| Fenced ``` ```lang ... ``` ``` | `<pre><code>...</code></pre>` (escape HTML entities inside) |
| Markdown table | `<div class="table-wrap"><table>...</table></div>` |
| `[text](url)` | `<a href="<url>"><text></a>` |
| `***` separator before Learn more | `<hr class="divider">` |
| `### Learn more` + bullets | `<div class="learn-more"><h3>Learn more</h3><ul>...</ul></div>` |
| `## Heading` | `<h2>Heading</h2>` |
| `### Heading` (in body) | `<h3>Heading</h3>` |

For Markdown `->` arrows inside table cells or prose: render literally as `-&gt;` to preserve the regular hyphen + greater-than (don't let any renderer turn it into a Unicode arrow).

Inside `<pre><code>` blocks, HTML-escape `<`, `>`, `&` so they display as code rather than parse as tags.

## Cleanup (Mode B only)

The HTML preview is a working artifact, not a kept file. When the user signals they're done with it, delete it.

### Trigger phrases

Listen for: "done", "I'm done", "we're done", "clean up", "delete the preview", "delete the html", "trash it", "remove the file", "all good, clean up". When triggered:

1. Find the preview files: `ls ~/Downloads/ssw-rule-preview-*.html 2>/dev/null`
2. If exactly one file - confirm with the user once ("Delete `<path>`?") then `rm <path>`.
3. If multiple files - list them and ask which to delete (or "all").
4. If zero files - tell the user there's nothing to clean up.
5. After deleting, confirm: "Deleted `<path>`."

Never delete other files in `~/Downloads/` - only files matching `ssw-rule-preview-*.html`. Never delete without confirming the path first.

If the user later runs `/write-ssw-rule` again on a different topic, that creates a new preview file with a different slug - the old one is unrelated and stays untouched unless the user asks.

## JSX components reference

These are the components in use across the rules corpus. Use them, not custom HTML.

### `<endIntro />`
Self-closing. Marks the end of the intro section. Placed after 1-3 short intro paragraphs.

### `<boxEmbed style="..." figurePrefix="..." figure="..." body={<>...</>} />`
- `style`: one of `info` (neutral context / clarification), `tips` (optional pro advice), `warning` (gotcha / security / correctness), `greybox` (good/bad example block)
- `figurePrefix`: `none` | `good` | `bad` | `ok` - signals visual indicator
- `figure`: short caption sentence (empty string `""` when `figurePrefix="none"`)
- `body`: JSX fragment, may contain markdown (bold, links, lists, code spans)

`greybox` boxes are almost always paired (one `bad`, one `good`) for contrast.

### `<youtubeEmbed url="..." description="..." />`
Self-closing. Description format: `Video: <Optional Emoji> <Title> (<duration> min)`. Place near top (after `<endIntro />`) or within a section that needs visual support.

### `<imageEmbed alt="..." size="..." showBorder={true|false} figurePrefix="..." figure="..." src="..." />`
Self-closing. `size`: `small` | `medium` | `large`. `src` is `/uploads/rules/<slug>/<filename>`. `figure` is a one-sentence caption explaining what the image shows.

### `<emailEmbed from="" to="" cc="" bcc="" subject="" shouldDisplayBody={true} figurePrefix="good" figure="..." body={<>...</>} />`
For email templates. Inside `body`, escape `{` and `}` as `&#123;` and `&#125;` to keep placeholders like `{{ PRODUCT OWNER }}` from breaking JSX.

## What this skill does NOT do

**Mode A:**
- Does not create or modify the PR.
- Does not modify frontmatter (unless explicitly asked).
- Does not create the rule folder, file, or image assets.
- Does not commit changes to other files.
- Does not push without showing the draft for approval first.

**Mode B:**
- Does not create or modify anything in `SSWConsulting/SSW.Rules.Content`.
- Does not commit anything to git.
- Does not write outside `~/Downloads/ssw-rule-preview-<slug>.html`.
- Does not delete the preview without explicit user confirmation.
- Does not delete anything other than its own preview files in `~/Downloads/`.
