# Visible Authorship Studio scaffold for Ariba Batool

Status: AI-assisted scaffold prepared 31 December 2026. Not completed personal work, not published as her own project, not submitted. No genuine visual series has been received yet, so there is nothing here to present as portfolio evidence.

## Problem
AI-assisted creative work often hides human decisions, which makes authorship claims hard to trust and hard to defend in scholarship portfolios. This scaffold makes provenance visible: exact prompt, tool, model if known, human edits, selection reason, rights and consent check, collaborators, and final link.

## Files
- `index.html`: accessible workflow card form with process strip, error reporting that names missing fields and moves focus to the first gap, live-region output, skip link, visible focus, 44px targets, reduced-motion support, single-column mobile layout.
- `authorship-logic.js`: separated logic. Required-field validation, completeness count, ordered process strip with pending gaps kept visible, authorship statement built only from recorded facts and refused when provenance is incomplete, Markdown card export with disclosure line.
- `test-authorship-logic.js`: Node assertions covering empty and whitespace records, complete record, completeness counting, pending process steps, statement refusal, and honest export.

## Disclosure boundary
Any portfolio use must state the starting scaffold was AI-assisted and list exactly what Ariba personally created, changed, selected, and tested afterwards, with dates. If a programme requires unaided original work, she must rebuild in her own process and follow that rule. Never record a model name, edit, date, or collaborator that is not true. Leave unknown fields blank.

## Personal tasks for Ariba
1. By 10 January 2027: choose one visual theme she genuinely cares about and write a one-page concept note in her own words, including why authorship visibility matters for that theme.
2. By 17 January 2027: create visual series one personally. Save exact prompts, tool, date, rejected versions, edits, and selection reasons as she works, not afterwards from memory.
3. By 24 January 2027: create visual series two and three the same way. Three series total, each with a completed workflow card and process strip.
4. By 28 January 2027: write the ethics note and authorship statement template in her own voice. Check every card against the actual files. Remove any claim she cannot evidence.
5. By 1 February 2027: DIGICREA selection. Exactly 3 to 5 genuine works across the whole portfolio, single PDF, stills plus public links, two-minute video material. This project is the DIGICREA lead candidate only if the series are genuinely hers.
6. February 2027: redesign the card interface in her own visual system, replace scaffold copy, and record what she changed and why.

## Evaluation plan, no results yet
- Metadata completeness: every submitted work has a complete required-field card. Target is a record check, not a quality claim.
- Link check: every public link opens in a private window without permission requests.
- Reader check: one consenting peer reads a card and states who did what. Record the real answer, including confusion, and fix the card wording.
- PDF check: exported portfolio PDF page count, file size, and image sharpness at full size.
No participant counts, findings, or quality results exist yet and none are claimed.

## Defence questions
- Which decisions in this series were yours, and where is the dated evidence?
- Show a rejected version. Why did you reject it?
- What did the tool contribute that you could not, and what did you contribute that the tool could not?
- How did you check rights and consent for every element?
- Where does disclosure help the viewer, and where could it mislead?
- What would you change if a programme required fully unaided work?
- What did you personally design in the interface versus the AI-assisted scaffold?

## Architecture

```mermaid
flowchart TD
  Prompt[Creator writes exact prompt] --> Generate[Tool generates options]
  Generate --> Edits[Human edits recorded]
  Edits --> Select[Selection reason recorded]
  Select --> Rights[Rights and consent check]
  Rights --> Card[Workflow card and process strip]
  Card --> Statement[Authorship statement from recorded facts only]
  Card --> Export[Markdown export for portfolio PDF]
```

## Scholarship fit
DIGICREA lead candidate, portfolio ready target 1 February 2027 for 17 February deadline. MOME supporting evidence. REPLAY low fit. General portfolio: strong responsible and human-centred AI evidence once genuine series exist.
