# The brandbook

## Contents
- Who it is for
- Format
- Default layout of an HTML book
- Chapter structure
- Mini Brandbook
- Open questions (until release)
- The chapter pattern
- Fixed specimens
- What the book leaves out
- Downloads and colour modes
- Building an HTML brandbook
- Optional modules

## Who it is for

Write for the person who applies the brand without you: a new designer, an agency, a marketing colleague, the owner a year from now. They need the rule first, then a specimen that shows it, then the values, then the reason. If a rule can't be shown, it is probably not a rule yet.

**Write at the readers' level** (set at intake, see `communication-levels.md`). Books usually have mixed readers: the owner at level 1, a printer or developer at level 3. Layer each rule instead of writing two books: the rule in plain words and the specimen first, then the technical values in a clearly marked "for specialists" block (sizes, colour codes per medium, file and export settings). A level-1 reader can stop before that block and still apply the brand correctly. The one exception is the Mini Brandbook (below).

## Format (agreed at intake)

| Format | Good for | Notes |
|---|---|---|
| **HTML** (default) | everyone; linkable; values read live from the tokens; interactive specimens | a sidebar layout (below); a print stylesheet or PDF export for sharing |
| PDF | agencies, print-heavy brands, archiving | export it from the HTML or the design tool; keep the source |
| Figma | teams already working in Figma | can host the whole book, or only the asset library next to an HTML book |
| Docs or Notion | teams that edit together | weaker for specimens; link to the assets |

Web references and inspiration used during the design belong in the log, not in the book.

## Default layout of an HTML book

Always use this layout. Use another only when the user explicitly asks for it.

**Start from the template.** Copy the two files in `assets/book-template/` into `handover/brandbook/`: `brandbook.html` and `mini-brandbook.html`. Paste the brand's values, fill the JSON block (labels in the book's language, colours, typefaces, scales, open questions) and replace every `{{...}}`; delete the chapters that don't apply. The navigation, the fixed specimens and the Open questions page are drawn from that data, so don't write them by hand or restyle them. The red bar at the bottom lists what is missing; a book isn't delivered while it shows. At release, set `"release": true` and empty the question list.

- **Desktop: a persistent navigation panel on the left.** At its top: the wordmark, a small "Brand guidelines" label (a monospace or caps label style works well), and the date of the last update with the version number.
- **Chapter numbers only in the navigation.** Page headers show the title alone; numbers repeated in both places are noise.
- **Each chapter opens with a large header** holding its title. A brand-colour header is an option, and under a one-accent colour rule it can be the surface's single coloured element.
- **At the bottom of the navigation:** the light/dark switch (if the brand has both modes) and the download of the whole guide.
- **Below the chapters, set apart by a line:** "Mini Brandbook" (always) and, until release, "Open questions" with the number of open items.
- **Mobile:** the navigation becomes an accessible menu: a labelled button, focus kept inside while it's open, Esc closes it.

## Chapter structure

| # | Chapter | Contents |
|---|---|---|
| 0 | Idea and voice | positioning, attributes and what the brand is not, the core tension, 3 core rules, voice with examples and do / don't, identity texts. At complete scope, voice and messaging can become their own chapter |
| 0.1 | Quick start | a signpost for people who will work with the book: 3–5 tasks ("I'm sending something to the printer", "I'm making a post", "I'm building a page"), each with the chapter and the file it needs. No summary of the rules. Optional for a small brand |
| 1 | Mark | anatomy, versions, small-size cut, clear space, minimum size, colour versions, favicon and avatar, motion, misuse shown with the real artwork. For a wordmark: drawn logotype, small master, never retype it |
| 2 | Typography | the typeface, Display and Bread specimens (see Fixed specimens); families and roles, body levels with their strong styles, heading scale for desktop and mobile, text colour tiers, lockups, minimum sizes, the "never for" list, fallbacks, licences |
| 3 | Colour | the colour scale (see Fixed specimens); neutral scale per mode; roles; accent rules; contextual colour if any; tints and shades, marked as derived; the contrast matrix; semantic colours; named exceptions |
| 4 | Layout and grid | spacing tokens, grids per medium, layout types, safe areas |
| 5 | Imagery | photography, illustration, icons, data visualisation (optional) |
| 6 | Patterns and graphic elements | the set, use, limits (optional) |
| 7 | Motion | easings, durations, brand gestures, the base rule, reduced motion (optional; required for digital-first brands, where image and interaction colour rules can live here too) |
| 8 | Applications | every surface with an image and the rules specific to it |
| T | Tokens and downloads | grouped downloads (see Downloads and colour modes). When any reader is at level 1 or 2, it opens with a who-gets-which-file table (which file goes to the printer, which to Instagram, which to the web developer) and the ready-to-forward supplier messages. Ends with a contact block: who to ask, who approves what, how long it takes |
| G | Glossary | the terms used in the book, in plain words (from the glossary in `communication-levels.md`); included when any reader is at level 1 or 2 |
| R | Versions | one line per version: number, date, what changed for the reader; and retired elements: what is no longer used, and what replaced it. The decision history stays in the log |
| – | Mini Brandbook | one scrolling page for someone who knows nothing about branding and won't read the book (below) |
| – | Open questions | until release only (below) |

**Why this order:** rules first, reasons last. The chapters move outward from the mark (mark → type → colour → grid → imagery → patterns → motion) because each one derives from the one before. The applications then prove the system. How it got there is in the decision log, not in the book.

**Minimum (essential scope):** 0, 1, 2, 3, 4, 8 (at least three real applications), T and the Mini Brandbook, plus G when any reader is at level 1 or 2. The quick start (0.1) is optional, and the version list can sit at the end of T.

**The contrast matrix:** every foreground colour of the palette against every background colour, with the ratio computed from the actual values and marked against AA normal text (4.5:1), AA large text (3:1) and AAA normal text (7:1). Showing the foreground as a circle on the background swatch reads well. Recompute it whenever a value changes.

**Derived colours are not brand colours.** Tints, shades and colour harmonies generated from the palette are tools. They become official only when the user adopts one as a logged decision.

## Mini Brandbook

One scrolling page that lets someone with no branding background use the brand correctly, without opening the book. No tokens, scales, measurements or trade terms. In this order, a few short sentences each: the brand in one sentence · which logo when, with the download · the main colours, each with one code to copy · the typefaces, what each is for, and the substitute in Canva or Word · how we talk (two or three right / wrong pairs) · which pictures to choose · three or four real applications · the most common mistakes, shown · who gets which file, and who to ask.

It has its own link and opens without the sidebar, so it can be sent alone. In a book that isn't HTML, it is a file or frame of its own, with the same content in the same order. It is built from the same tokens, texts and files as the book, never written separately. The substitute it names is the fallback from the typography chapter; the "never for" list doesn't apply to it. It is the one named exception to "the same information twice" and to layering rules instead of writing two books. Empty sections are left out.

## Open questions (until release)

Generated from the log's open questions, never kept as a second list. Per item: the question, 2–3 options with the recommended one first, who decides, what it blocks, the chapter. A "not final" label in a chapter links to its item. A version sent to the client shows only the items the client decides.

Before release the page is removed. Every item is decided or moved to the log, marked for the next version; its element in the book is closed, labelled "not final" or left out.

## The chapter pattern

Each chapter, and each rule inside it:
1. **When it applies**, if not always: the situation, medium or version this rule is for. Every variant (logo, colour, style) says what it is for.
2. **Rule**, in one sentence.
3. **Specimen:** a visual that shows it.
4. **Values**, read from the tokens, never retyped by hand. With mixed readers, in the "for specialists" block.
5. **Do / don't**, with images where possible.
6. **Why**, in one or two sentences.

If the chapter has an exception, it is named here, and only here.

## Fixed specimens

**Colour scale** (one way in every book): one column per colour family, steps from dark to light, full-width bands with no gap; the name on the left, the value on the right, text in black or white, whichever contrasts more. One switch for the whole scale: HEX, RGB, and CMYK or Pantone only where verified. Clicking a band copies its value. On mobile the families stack. Layout after the IBM Design Language colour page. Ten steps (10 to 100) by default; more or fewer if the user asks or the brand already has a scale. Semantic colours (error, success, warning, info) can have fewer: only the steps that are used.

**Typefaces:** One card per family, as many as the brand uses: Display and Bread (body text) first, then any other with its own role (monospace, condensed). With a single family, one card covers both roles; the Display and Bread specimens stay. Each card: a large "Aa" as outlined SVG, the family's name set in itself, and two or three sentences on what it is for and why it fits the brand. Without the font file the "Aa" can't be outlined: leave it empty, name the open question on the card, and the template shows live text with a "not final" label.

**Display:** one row per level (H1 to H6) at real size, all with the same brand text set in two or three lines, with accented capitals under descenders; size, line-height, tracking and weight beside it. A segmented control switches Desktop / Mobile, so both scales can be seen on any screen; on a narrow screen Mobile is the starting state. If the brand has both modes, specimens use the same control for Light / Dark.

**Bread:** a table. Columns: regular and strong. Rows: L, M, S, XS. Every cell holds the same five or six lines of brand text in the book's language. On mobile the two styles stack.

**Defaults are marked.** When a specimen shows values that come from this skill's defaults rather than from the brand (derived colour steps, heading sizes, text tiers), the specimen carries the "not final" label and one row in the open questions until the user adopts them. On a documented brand (Path C) this holds for everything the existing material doesn't contain.

## What the book leaves out

- A brand label repeated above every title. The wordmark appears once, in the navigation.
- Decorative navigation icons.
- Approval badges and status banners ("Published", "Approved") in the version readers see. The only status mark is the "not final" label (below).
- **The story of the decisions:** sources, quotes, who decided and when, rejected options, measurements, test notes. They are gathered in the decision log; the book keeps the rule and its short reason.
- The same information twice. A rule or value stands in one place; everywhere else links to it. The one exception is the Mini Brandbook.
- Generic filler ("use the brand consistently to build recognition") and instructions that apply to any brand.
- Technical implementation details, unless they help the reader decide or act.
- Invented content. A chapter without material is left out, or marked as coming in the next version, never filled with made-up guidance.
- Placeholder content in specimens ("Aa" in every swatch, lorem ipsum): use the colour's name and real brand text. The "Aa" on the typeface cards is the one exception.

**Mark what isn't final, and only that.** An item that is still open gets one short label ("not final") right next to it. The question, the options and who decides stand in the log, and until release on the Open questions page. A released book labels its open items or leaves them out.

**Cut before every release.** Read each page as someone with one task: placing the logo, picking a colour, making a post. Whatever doesn't help them goes: into the log if it explains a decision, into the bin if it repeats or fills space. A page the reader has to dig through is a defect, like a wrong value.

## Downloads and colour modes

**Groups**, shown only when they have content: logos · images and applications · gradients · videos · fonts and source files · colours.

**Rules:**
- **Originals stay distinct from previews.** A recoloured, resized or cropped preview in the book is never offered as the official artwork. Downloads come from the master files, labelled as originals.
- **At hand.** A file can be downloaded next to its rule as well as in T; both links point to the same master file.
- **RGB for screen formats:** SVG, PNG and web JPEG.
- **CMYK only when it's genuine:** a CMYK JPEG or PDF is offered only if it was made through a real colour-managed export (ideally with the printer's profile). Never label an RGB file as CMYK; PNG and SVG don't carry CMYK at all.
- **Transparency** is preserved wherever the format supports it (SVG, PNG, PDF). A JPEG gets an intentional solid background, named in the file name (for example `-on-white`).
- **Palette exports** come from the tokens, never retyped: JSON and CSS, plus a swatch sheet (SVG, PNG or PDF) for people who don't work with code.
- **File names** follow one pattern: brand, asset, variant, colour, colour mode, for example `brand-logo-horizontal-black-rgb.svg`.
- **Only valid downloads are shown.** Every link is tested and produces a working file; there are no "coming soon" buttons.

## Building an HTML brandbook

- Values come from the tokens file (CSS variables), so the book can't drift from the tokens.
- Specimens are real: live text in the brand fonts, real colour swatches with their computed contrast values.
- The "for specialists" blocks are collapsible (a `<details>` element works), open by default in the print version.
- Terms in the text link to the glossary at their first use in each chapter.
- **It stands alone.** The delivered book works without the tool or session that made it: fonts, media and tokens are bundled or linked to stable copies, and navigation and the theme switch still work.
- **Every visible control works.** No placeholder buttons, no dead links, no download that fails.
- **Light and dark mode**, if the brand has both; specimens show each mode.
- **Accessible:** keyboard navigation, visible focus states, alt text for meaningful images, decorative media kept out of the tab order, reduced-motion preferences respected (animated specimens become static).
- **Videos**, where used: muted, looping, inline, without native controls, paused when off-screen or when the tab is hidden.
- It works on a phone: check at about 390 px wide, with no horizontal overflow.
- Closed pages carry no "draft", "round" or "proposal" wording; an item still open carries the "not final" label (until release, linked to Open questions) and nothing else.
- Version number and date in the navigation; what changed, in Versions.
- If the user wants a PDF, add a print stylesheet (page breaks per chapter, no interactive-only content) and export from it.

## Optional modules

Add these when they help the readers; none is required.

- **Bento overview.** The book's home page as tiles: each summarises a chapter (the logo, a palette strip, a type specimen, an application image) and links to it. Simple widths (1/4, 1/3, 1/2, 2/3, full) and two or three heights; the grid stays responsive and keeps its hierarchy on mobile. A video tile must still work as a link.
- **Live type specimen.** Editable sample text, size, weight, letter spacing, line-height, an uppercase toggle, and foreground and background picked from the palette. It starts from the token values (`typography-system.md`) and can be reset to them. Readers at level 1 learn the system fastest by trying it.
- **Logo colour explorer.** Foreground and background chosen independently from the palette; combinations that fail contrast are flagged. It is labelled as a preview, with the official files in the downloads.
- **Clear-space diagram.** Two dashed outlines: the artwork's real bounds and the outer clear-space boundary, with the value from the rule (for example the cap height). It's a guide, not a measuring tool.
- **Misuse gallery with the real artwork.** Each case generated from the brand's own mark and marked as a don't: stretching, rotation, insufficient contrast, drop shadow, outline, a gradient on the wordmark, colours from outside the palette, crowding the clear space.
- **Published snapshot.** When the book is shared by link, the shared version is a frozen release. Changes collect in the next version and go out as a new release with a version bump. At handoff, agree whether the link always shows the latest release, or each release keeps its own link.
