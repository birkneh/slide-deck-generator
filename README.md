# slide-deck-generator

A Claude skill that builds presentation decks on Birkneh Tadesse's own PowerPoint template, filled only with the material he provides.

1. **Inspect the template:** masters, layouts, fonts, colors, slide archetypes and house conventions (source lines, emphasis colors, callout boxes).
2. **Gather and check content:** every number traced to a source; gaps marked `[INSERT: …]`, inconsistencies `[VERIFY: …]`.
3. **Clarify or outline:** audience, length and key message if missing; outline first for longer decks.
4. **Slide-by-slide spec:** archetype, takeaway headline, on-slide copy, visual placement, source line, speaker notes.
5. **Build the .pptx** from a copy of the template, so logos, title bars and backgrounds stay intact, with Asian text wrapping turned off so English words never break mid-word.
6. **Check:** render every slide, fix overflow and density, re-trace the numbers.

It includes a baseline description of his IVI template (from the Jan 2025 mpox talk) and caps density at 5–6 bullets per slide with body text at 18 pt or above.

The skill is in [`.claude/skills/slide-deck-generator/`](.claude/skills/slide-deck-generator/SKILL.md).

## Install

- **Claude Code on the web:** start a session at claude.ai/code with this repository selected.
- **Claude Code (all projects):** copy `.claude/skills/slide-deck-generator` to `~/.claude/skills/`.
- **Claude Code (one project):** copy it to `.claude/skills/` in that project.
- **claude.ai:** zip the `slide-deck-generator` folder and upload it as a custom skill in your settings.

## Use

Upload your template (.pptx) and your content, then ask for a deck, or type `/slide-deck-generator`.
