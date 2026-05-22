# /write-ssw-rule

A Claude Code skill that drafts an SSW Rule body in the SSW house style. It either edits a `rule.mdx` on your current branch in `SSWConsulting/SSW.Rules.Content` and pushes (Mode A), or renders a styled HTML preview to `~/Downloads/` so you can review a draft without a branch (Mode B).

## What it does

1. Detects whether you're in an `SSW.Rules.Content` clone with a target `rule.mdx`, or whether you want a local HTML draft
2. Asks four clarifying questions (audience, angle, length, structural elements to include) via a single picker
3. Optionally fetches 1-2 sibling rules from `SSW.Rules.Content` to calibrate tone and check for topic overlap
4. Drafts the body following `STYLE_GUIDE.md` (intro shape, question-form headings, `<endIntro />`, JSX components, paired greybox examples, `### Learn more` ending)
5. Runs a mandatory "de-genericise" pass to strip generic-AI tells (vague benefit bullets, throat-clearing openers, closing recap paragraphs, em/en dashes)
6. Shows the draft in chat for approval. On approval, either commits + pushes the mdx (Mode A) or writes an SSW-styled HTML preview to `~/Downloads/ssw-rule-preview-<slug>.html` and opens it (Mode B)
7. In Mode B, cleans up the preview file when you say "done" (with confirmation)

## Install

```bash
git clone https://github.com/suiyangqiu/ssw-rules-writer ~/.claude/skills/write-ssw-rule
```

Restart Claude Code (or open a fresh session). `/write-ssw-rule` will appear in completions.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- [`gh`](https://cli.github.com/) CLI, authenticated (`gh auth status`) - used to fetch sibling rules from `SSWConsulting/SSW.Rules.Content`
- Mode A only: a local clone of `SSWConsulting/SSW.Rules.Content` with push access and a scaffolded `public/uploads/rules/<slug>/rule.mdx`
- macOS recommended (Mode B uses `open` to launch the HTML preview in your default browser; on other platforms you can open the file manually)

## Modes

### Mode A - edit and push

Default when you're in a clone of `SSWConsulting/SSW.Rules.Content` with a `rule.mdx` on your current branch.

The skill reads the existing mdx, leaves the frontmatter alone, drafts the body, shows it for approval, then commits and pushes. It does NOT create or modify the PR - SSW tooling handles that.

### Mode B - draft and preview

Default when there's no branch yet, or when you explicitly ask for a "draft" / "preview" / "render as HTML". You can be in any directory.

The skill asks for the working title, slug, and category, drafts the body, then renders it to `~/Downloads/ssw-rule-preview-<slug>.html` using SSW-flavoured styling (red header bar, breadcrumb, callout boxes, paired greybox figures, `Learn more` block). The preview is local-only - nothing is committed or pushed.

When you signal you're done ("done", "clean up", "delete the preview"), the skill confirms the path once and removes the file.

## Usage

```
/write-ssw-rule                                          # auto-detects Mode A vs B
/write-ssw-rule draft a rule about <topic>               # forces Mode B
/write-ssw-rule render this as HTML for me to review     # forces Mode B
done                                                     # Mode B cleanup
```

The skill will ask follow-up questions (audience, angle, length, structural elements) via a single picker before drafting.

## Files

| File | What it is |
|---|---|
| `SKILL.md` | The skill definition: mode selection, workflow steps, JSX components reference, MDX → HTML mapping, cleanup logic |
| `STYLE_GUIDE.md` | Voice and structure rules distilled from the SSW Rules corpus: intro shape, headings, bullet lists, JSX choices, anti-patterns, final checklist |
| `PREVIEW_TEMPLATE.html` | The Mode B HTML scaffold. Substituted with the rendered body. Styled to mimic SSW Rules' visual identity |

## What the skill will NOT do

- Create or modify the PR (SSW tooling owns that)
- Modify mdx frontmatter (unless you explicitly ask)
- Create the rule folder or image assets
- Push without showing the draft for approval first
- Write outside `~/Downloads/ssw-rule-preview-<slug>.html` in Mode B
- Delete anything other than its own preview files in `~/Downloads/`, and never without confirming the path

## License

MIT.
