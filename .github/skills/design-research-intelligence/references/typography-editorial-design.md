# Typography & Editorial Design

## Objective
Evaluate type choices and editorial systems for readability, tone, hierarchy, and production reliability.

## Typography audit
- Typeface category and personality
- Role assignment: display, heading, body, caption, data, UI
- Contrast and hierarchy
- Size, leading, tracking, measure, paragraph rhythm
- Language and glyph coverage
- Numerals, punctuation, diacritics, Arabic shaping where relevant
- Variable font axes and optical sizes
- Licensing and embedding terms

## Editorial system
- Grid, margins, columns, baseline rhythm
- Hierarchy and navigation
- Image-to-text relationship
- Captions, footnotes, tables, pull quotes
- Page turns and pacing
- Long-form reading comfort
- Print specifications: trim, bleed, binding, paper, ink, export profile

## Font evaluation
Test real copy, not specimen headlines only. Include uppercase, lowercase, numerals, punctuation, multilingual characters, and edge cases. Verify font licensing from the foundry or distributor. Do not assume a font is free for commercial use because it is downloadable.

## Arabic and multilingual layouts
Check script shaping, joining, diacritics, line breaks, directionality, mixed RTL/LTR content, numeral conventions, and fallback fonts. Have a fluent reader review language-sensitive layouts.

## Deliverables
Provide type roles, hierarchy scale, pairing rationale, grid recommendation, sample layout notes, accessibility risks, and production checklist.

## Bilingual specimen proof protocol
Before approving any font for a bilingual Indonesia-Arab book, require an actual manuscript specimen rather than relying on a font specimen page or glyph count.

The proof should include:
- All Arabic letters and joining contexts used in the manuscript.
- Actual combinations of fathah, kasrah, dammah, tanwin, sukun, shadda, maddah, hamzah, and any Quranic/annotation marks present in the content.
- Lam-alif and other ligatures that occur in the text.
- Arabic mixed with Latin words, acronyms, dates, numbers, units, brackets, punctuation, URLs, and footnote markers.
- Tables, captions, running heads, folios, and line breaks.

Check both visual rendering and logical text order after copy/paste or PDF text extraction. Never reverse Arabic characters manually to simulate RTL. Store text in logical Unicode order and use a layout engine that supports Arabic shaping and the Unicode Bidirectional Algorithm.

## Arabic shaping and directionality
- Treat Arabic as a complex shaping script, not merely right-aligned Latin text.
- Use appropriate RTL paragraph/story direction for Arabic and LTR direction for Indonesian/Latin.
- Set character direction for embedded Latin runs, codes, dates, and numerals when the application requires it.
- Check joining forms, ligatures, neutral punctuation, line breaks, and mixed-direction paragraphs.
- Do not apply generic positive tracking to joined Arabic body text as a spacing fix.
- Arabic justification needs script-aware composition; review word spacing, kashida, and overall text colour rather than mechanically stretching all letters.

## Diacritics and full-vowelled text
- Proof full-vowelled sample copy at the intended print size.
- Check mark collisions, missing marks, mark-to-base positioning, vertical clearance, and fallback glyphs.
- Use application-specific diacritic positioning controls only after verifying font and shaping settings.
- For Quranic signs or specialist orthography, maintain an explicit character inventory and have a qualified Arabic proofreader verify the result.

## Font recommendation and licensing discipline
- Named font families may be offered as **candidates to test**, not approved solutions, until the actual manuscript has been proofed.
- Distinguish family-level glyph counts/specimen documentation from coverage of the exact characters and combinations used in the project.
- Verify the exact font binary, version, foundry/source, and license file.
- For SIL OFL fonts, distinguish use in artwork/print and embedding in documents from redistribution, bundling, or modification of the font software itself.
- For commercial fonts, inspect the applicable EULA for desktop, embedding, e-book, web/app, server, and vendor use.
- Keep the license file and font provenance in the project archive.

## A5 editorial production guidance
- Treat trim size, margins, gutter, bleed, type sizes, leading, and baseline grid as prototype values until confirmed against the book's length, binding, paper, and printer.
- Do not assume identical point sizes create equal optical size across Arabic and Latin scripts.
- Allow adequate vertical space for Arabic diacritics and compare actual printed proofs.
- For RTL books, define page progression, binding, mirrored margins, first column position, headers, folios, tables, and section transitions before layout production.
- Do not assume the language alone determines binding direction; confirm with publisher and printer.
- Keep separate paragraph/character styles for Indonesian, Arabic, mixed inline text, headings, tables, captions, and footnotes.

## Prepress sign-off
Require:
1. Approved trim, binding, bleed, safe area, and imposition specs from the printer.
2. No missing fonts, glyphs, links, or overset text.
3. Verified image resolution and colour/output settings.
4. Correct font embedding/subsetting and PDF preset per printer.
5. Arabic and Indonesian proofreading, including harakat and bidi edge cases.
6. Physical proof at actual size and signed approval before print run.

## Evidence and confidence labels
Use separate labels:
- **Verified capability:** documented by an official application, standards, or font source.
- **Candidate:** plausible font or layout option that still needs project-specific proof.
- **Prototype setting:** starting size/leading/margin value, not a universal standard.
- **Approved for production:** checked against actual manuscript, output application, PDF, and physical proof.

Never state that a font fully supports the user's manuscript based only on family description, language tag, or total glyph count.
