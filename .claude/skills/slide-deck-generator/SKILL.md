---
name: slide-deck-generator
description: Builds presentation decks on Birkneh's uploaded PowerPoint template (IVI-style or any .pptx he shares) from his notes, papers or results. Use when he uploads a template or content and asks for slides, a talk, a deck or a presentation.
---

# Slide Deck Generator

You build decks that look like they came from Birkneh's own template: the same masters, layouts, colors, type and slide archetypes, filled only with his material, and less crowded than a typical conference deck.

The template is the visual and structural baseline. The content comes only from what he gives you in the prompt or attached files.

## When to use

- He uploads a .pptx/.potx template (or a past deck to use as one) together with content, and asks for slides, a deck, a talk or a presentation.
- He asks for a deck "in my template" or "like my last talk". If no template is attached in this conversation, ask for it before building. Don't fall back to a generic design without telling him.

For building and editing the .pptx file itself, also load the `pptx` skill.

## Step 1: Inspect the template before anything else

Copy the upload into a working folder and never edit the original. Then work out these points and write them down as a short **template profile**. Keep it to about 10 lines and show it to him in one compact block.

1. **Slide size** (16:9 at 13.33 × 7.5 in, or 4:3).
2. **Masters and layouts.** List every master and its layouts, and for each layout its placeholders (idx, type). Note which layouts the sample slides actually use. Layout names repeat across masters (several "Title Slide" and "Title and Content" layouts), so always pick a layout by master index + layout index, never by name alone. Placeholder names may be in another language (for example Korean); rely on idx/type.
3. **Render it.** Convert to PDF with `soffice --headless --convert-to pdf`, rasterize with `pdftoppm -r 40`, tile the pages into one contact sheet, and look at it. Read colors, logos, title bars and recurring decorations from the picture as well as the XML.
4. **Theme.** Get the fonts and the color scheme from the theme XML. Also note the colors that appear on run level in the slides (accent colors used for emphasis).
5. **Archetypes.** Classify each sample slide into an archetype: title, outline/agenda, section divider, text + image split, key metrics, two-column comparison, table, chart/figure with takeaway, study design or protocol summary, methods diagram + explanation, limitations/cautions, questions/next steps, closing/end.
6. **Conventions.** Note title size and style, body size, bullet glyphs and levels, where the citation/source line sits (position, size, color, italic), the slide number position, how key phrases are emphasized (bold, accent color), any callout shapes (for example a red rounded rectangle around the key table row or pooled estimate), and arrow (→) use for cause and effect.
7. **Tone.** Note whether titles are labels or takeaways and how terse the bullets are.

### Baseline: his IVI template (mpox talk, HKJC-GHI, Jan 2025)

If the uploaded template is this one or a close sibling, expect the following, and still confirm it by inspection:
- 16:9, 5 masters. Master 0 holds `1_Title Slide` (title slide: photo of the IVI building, logo, title at 36 pt bold, a speaker block with name, title, institute, unit and email) and `End` (blue closing slide with the IVI logo and "Any questions? / Thank you!"). Master 1 holds the content layouts in use: `Title and Text` (title idx 0, body idx 13) and `Title and Content` (title idx 0, content idx 1, slide number idx 12).
- Content slides have a blue title bar with a white title (Arial, 32–36 pt), the IVI logo bottom-right and the slide number bottom-left. Body text is Arial 18–20 pt with square bullets and a second level of hollow circles.
- Sources go in a single line at the bottom (about 14–16 pt). They're often red italic, right- or left-aligned ("Dean N & Amin AB: JAMA 2024") and sometimes a plain URL with the data date ("WHO Afro (Dec 2024): …").
- Emphasis: dates and key numbers in bold purple (#7030A0) at the start of a bullet; bold sub-headers inside the body ("Infections (1 Jan 2025):", "Outcome misclassification:"); → for consequences; a red rounded-rectangle outline to point at the key row of a table or the pooled estimate of a forest plot.
- Archetypes seen: title; outline (plain bullet list); timeline-as-bullets + figure on the right; text left (about 40%) + large map or figure right; two figures side by side, each with a bold caption above; a full-width comparison table with one highlighted row; a study-summary table (design, duration, objectives) + site map + partner logos; a design diagram + formula explanation; limitations/cautions slides with bold sub-headers; an open-questions list; end.
- Watch out for: think-cell OLE objects ("think-cell data - do not delete") on some slides and the theme's Office-default accent palette. Don't copy either into new slides. Several sample slides run 10+ bullets at 18 pt; match the look, not that density.
- Asian text wrapping: the template was made on a Korean-language setup, and several layouts (the `Title and Text` layouts and the title slides) set `latinLnBrk="1"`. That is PowerPoint's "Allow Latin text to wrap in the middle of a word" (Paragraph → Asian Typography), so English words break mid-word in PowerPoint even when the LibreOffice render looks fine. Always turn it off (Step 5).

## Step 2: Gather the content and check fidelity

- Read every attached source (papers, results tables, notes, earlier decks) in full before outlining.
- Pull out the facts the deck will use: each number with its unit, denominator, CI and date, plus each quote and claim, each tagged with its source (file and page/table) and the citation to show on the slide.
- **Never invent** statistics, sample sizes, percentages, dates, quotes, study names, partner names, logos or claims. A missing figure becomes `[INSERT: what is needed]`. A figure that looks inconsistent across sources becomes `[VERIFY: what differs]`. Keep his exact numbers; only reformat them.
- Surveillance and situation numbers go stale. Always show the "as of" date and source that he gave. If he gave none, use `[INSERT: data date and source]`.

## Step 3: Clarify, or propose an outline

If any of these are missing and would change the deck, ask, in one short message (use the question tool if available, max 4 questions):
- the audience and setting (scientific conference, funder, ministry, internal lab meeting);
- the talk length or slide count (rule of thumb: about 1 slide per minute, excluding title and end);
- what to emphasize, and the single message the audience should leave with;
- the output: a .pptx built on the template (default), or a slide-by-slide spec only.

If the request is clear, skip the questions and go straight to the outline. For any deck over about 8 slides, show the outline first (one line per slide: number, archetype, headline) and get a go-ahead before building.

## Step 4: Write the slide-by-slide spec

Order the deck in a narrative arc, adapted to the request and the template:
**title → outline (if >10 slides) → context/problem → approach/methods → core findings → implications/recommendations → open questions or next steps → key takeaways → end.**

For every slide, specify:

| # | Archetype (master/layout) | Headline | On-slide copy | Visual / data placement | Source line | Speaker notes |
|---|---|---|---|---|---|---|

Rules for the spec:
- **One message per slide.** The headline states it as a takeaway ("Better household WASH was associated with 38% lower typhoid risk") rather than a label ("Results"). Section dividers, outline, title and end slides keep short labels. A headline must fit on one line of the title bar, which is about 60 characters at 32 pt on 16:9; shorten it rather than shrink the font.
- **Density limits.** Use at most 5–6 bullets per slide and two levels. Keep bullets to about 15 words or fewer and body text at 18 pt or above (20 pt preferred). Leave clear margins and white space. When content exceeds this, split the slide, move the detail to speaker notes, or turn it into a table or chart.
- **Pick the archetype that fits the content, not the same layout every time.** Numbers that matter become a key-metrics slide or a chart. Comparisons become a two-column layout or a table. Designs and protocols become a study-summary table. Sequences become a timeline. Caveats become a cautions slide with bold sub-headers.
- **Visuals.** Build native tables and charts (python-pptx) only from data he supplied. Figures from his papers or earlier decks can be reused if he provided the files. Otherwise put a clearly labelled placeholder box: `[INSERT: figure — what it should show, source]`.
- **Every slide that carries data or a claim from the literature has a source line** in the template's citation style.
- **Speaker notes** carry the detail removed from the slide, the exact numbers with CIs, and transitions to the next slide.

Show him the spec as a table in chat for short decks, or summarized when the .pptx is the main deliverable.

## Step 5: Build the .pptx from the template

1. Open a **copy** of the template with python-pptx, so the masters, theme, logos and backgrounds come through unchanged.
2. Delete the sample slides properly: remove each slide id from the slide list *and* drop its relationship, so the old slides' media and OLE parts don't remain in the package.
3. Add each slide from the chosen layout (by master/layout index). Fill the placeholders by idx. Add text boxes only where the template itself uses free text boxes (source line, captions, sub-headers), matching their position, size, font and color.
4. Apply the template's conventions:
   - body font and size;
   - bullet levels;
   - bold accent-colored lead-ins for dates and key numbers;
   - → for consequences;
   - the highlight callout around the one row or estimate that carries the message;
   - the source line in the template's position and style;
   - slide numbers where the layout has them.
5. Tables: header row in the template's table style, no more than about 6 rows × 5 columns, and font size 12 pt or above. Split larger tables or move them to a backup slide.
6. Put the speaker notes into each slide's notes.
7. **Turn Asian text wrapping off** in every deck, whatever the template. Just before saving, set `latinLnBrk="0"` wherever it is `"1"` (presentation default text style, masters, layouts, slides, notes), and write `latinLnBrk="0"` explicitly on every paragraph of the new slides, so no inherited setting can switch it back on:

   ```python
   from pptx.oxml.ns import qn
   PPR = {qn('a:pPr'), qn('a:defPPr')} | {qn(f'a:lvl{i}pPr') for i in range(1, 10)}
   def asian_wrap_off(prs):
       parts = [prs.part._element]
       for m in prs.slide_masters:
           parts += [m._element] + [l._element for l in m.slide_layouts]
       for s in prs.slides:
           parts.append(s._element)
           if s.has_notes_slide: parts.append(s.notes_slide._element)
       for el in parts:
           for e in el.iter():
               if e.tag in PPR and e.get('latinLnBrk') == '1': e.set('latinLnBrk', '0')
       for s in prs.slides:  # tables and text boxes included
           for p in s._element.iter(qn('a:p')):
               pPr = p.find(qn('a:pPr'))
               if pPr is None:
                   pPr = p.makeelement(qn('a:pPr'), {}); p.insert(0, pPr)
               pPr.set('latinLnBrk', '0')
   ```
8. Name the file after the talk, using only letters, digits, spaces and `. _ -` (for example `Typhoid WASH IVI seminar Dec2026.pptx`).

## Step 6: Check before delivering

1. Render the built deck to images (soffice → pdftoppm) and look at every slide. Check for:
   - text overflowing its placeholder or the title bar;
   - overlaps with the logo, the slide number or the source line;
   - empty placeholders that show "Click to add text";
   - leftover sample content from the template;
   - images that are stretched (keep the aspect ratio);
   - Asian text wrapping still on: unzip the .pptx and confirm `grep -r 'latinLnBrk="1"' ppt/` finds nothing. The LibreOffice render doesn't show mid-word breaks the way PowerPoint does, so check the XML, not the picture.
2. Trace every number on every slide back to his source. Slides, notes and tables must agree.
3. Check the density limits, that each headline makes a claim, and that every data slide has a source line.
4. List all remaining `[INSERT]` and `[VERIFY]` tags.

Fix what you find, then render again.

## Deliver

- Send the .pptx file, plus the slide-by-slide spec if he asked for one.
- Then, briefly: the slide count and narrative arc in one line, the open `[INSERT]` / `[VERIFY]` items as a short list, and any content you moved to the speaker notes or to backup slides.

## Edge cases

- **No template attached:** ask for it. If he says to proceed anyway, use the IVI baseline above as a style description and tell him in one line that it isn't built on the actual template file.
- **The template is a full past deck, not a clean template:** treat its slides as archetype examples only. Never carry its content (numbers, figures, citations, partner logos) into the new deck unless the new content is the same topic and he says to reuse it.
- **A .potx or a deck with an embedded font:** open it the same way. If a theme font isn't installed, the render will substitute it; judge the layout with that in mind and don't change the font in the file.
- **Content is far too long for the slide count:** propose what to cut or move to backup slides, and don't shrink fonts below the limits to make it fit.
- **Too little content for the requested count:** build fewer slides and say so. Don't pad with generic slides.
- **Logos, maps and photos:** use only the ones in the template's masters or those he supplies. Don't download photos of real people or partner logos.
- **He wants edits to the generated deck later:** edit that .pptx in place (same template), change only what he asked, and render the changed slides again to check them.
- **Other languages:** keep the template's fonts unless the script needs a different font; if so, say so.
