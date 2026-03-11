# SemBr Formatter Specification

## Purpose

This document specifies a deterministic, idempotent algorithm
for automatically applying semantic line breaks to Markdown documents,
following the [SemBr specification](https://sembr.org/).

Two implementations that follow this specification must produce identical output
for identical input.
Applying the algorithm to already-formatted output must produce no changes.

## Definitions

**Break opportunity**: a position in the text where a line break may be inserted
without affecting rendered output.

**Unconditional break**: a break that is always inserted regardless of line length.

**Conditional break**: a break opportunity that is only taken
when the current line exceeds 80 characters.

**Current line length**: the number of characters since the last inserted break,
or since the start of the fragment if no break has been inserted yet.

**Word boundary**: a position immediately after a whitespace character.

**End of block**: the position of the last non-whitespace character
in a paragraph or list item.

## Scope

The algorithm applies to prose text in Markdown paragraphs and list items.
The following block-level elements are never modified:

- Fenced and indented code blocks
- Front matter (YAML, TOML, etc.)
- HTML blocks
- Headings

## Tokenization

Before applying any rules,
the text of each paragraph or list item is split into tokens.
The algorithm never inserts a break inside an **atomic token**:

- Inline code: `` `...` ``
- Hyperlinks: `[text](url)`, `[text][ref]`
- Autolinks: `<url>`
- HTML inline elements

Break opportunities may exist immediately before or after atomic tokens,
as specified in the rules below.

## Algorithm

The algorithm runs in three steps.

### Step 1: Normalize

Join all soft line breaks within a paragraph or list item into a single flat line.
Hard breaks (two or more consecutive newlines) are paragraph boundaries
and are preserved.

This step ensures idempotency:
a second run always starts from the same flat text as the first run.

### Step 2: Phase 1 — Unconditional Breaks

Scan the flat line left-to-right and insert all unconditional breaks.
This produces a set of fragments.

Unconditional breaks are inserted after:

- High-confidence sentence ends (see Rule 4)
- Semicolons (see Rule 5)

### Step 3: Phase 2 — Conditional Breaks

Conditional break opportunities are divided into two tiers:

- **Tier 1** (primary): em dashes, colons, commas, hyperlinks, inline markup
- **Tier 2** (fallback): low-confidence sentence ends

Tier 2 opportunities are only considered when no tier 1 opportunity is available.
This avoids inserting breaks at positions that might not be sentence ends.

No break opportunity of any tier is valid at position 0 (the very start of the
current line), as it would produce an empty line and make no progress.

For each fragment produced by Phase 1 that exceeds 80 characters,
apply the **greedy fill-to-80** algorithm:

1. Scan left-to-right, collecting tier 1 opportunities, tier 2 opportunities,
   and word boundaries as they are encountered.
   Discard any opportunity at position 0.
2. When the accumulated character count exceeds 80,
   select a break point using the following priority:
   - The last **tier 1** opportunity before position 80, if any; else
   - The last **tier 2** opportunity before position 80, if any; else
   - The last **word boundary** before position 80, if any; else
   - The first **tier 1 or tier 2** opportunity after position 80, if any; else
   - Leave the fragment as-is (see Rules 12 and 13).
3. Insert the break, reset the character count, and repeat from the new break point.

Each fragment is processed independently.
Decisions for one fragment do not affect others.

## Rules

### Rule 4: Sentence Ends

#### Detecting Terminal Punctuation

Terminal punctuation is `.`, `!`, or `?`,
or any consecutive sequence thereof (e.g. `?!`).
Three consecutive periods (`...`) are an ellipsis and are never terminal punctuation.

**Detection procedure:**

1. Locate a terminal punctuation character or sequence.
2. Scan forward past any immediately-following closing delimiters: `"`, `'`, `)`.
3. Classify as high confidence or low confidence (see below).
4. If high confidence and not at end of block:
   insert an unconditional break (Phase 1).
5. If low confidence:
   register as a **tier 2** conditional break opportunity (Phase 2).

Never insert a break after the last terminal punctuation in a block.

#### Confidence Classification

A sentence end is **low confidence** if any of the following apply:

| Condition | Example |
|---|---|
| Next non-space character is lowercase | `e.g. this` |
| Next non-space character is a digit | `Fig. 3` |
| Preceded by a single uppercase letter (initial) | `J. Smith` |
| Preceded by all-caps with internal periods (acronym) | `U.S. policy` |
| Three consecutive periods (ellipsis) | `...` |
| Digits on both sides with no whitespace (decimal) | `3.14` |
| Preceding word is in the abbreviation list | `Dr. Smith` |

If none of the above apply, the sentence end is **high confidence**.

#### Abbreviation List

To check whether a period's preceding word is an abbreviation:
take the text from the last whitespace to the period (exclusive),
strip any trailing periods from that text,
and compare case-insensitively against this list:

`Dr`, `Mr`, `Mrs`, `Ms`, `Prof`, `Sr`, `Jr`, `vs`,
`etc`, `e.g`, `i.e`, `et al`, `viz`, `cf`

This list should be expanded based on user-reported false positives.

### Rule 5: Independent Clauses

#### Semicolons

Always insert a break after `;`,
unless it is the last non-whitespace character in the block.
This is an **unconditional break** (Phase 1).

#### Em Dashes

A **tier 1** conditional break opportunity exists after:

- `—` (U+2014, em dash)
- `--` (double hyphen, treated as em dash)
- `–` (U+2013, en dash) with whitespace on both sides

`–` with no whitespace on either side is a range marker (e.g. `2010–2020`)
and is never a break opportunity.

#### Colons

A **tier 1** conditional break opportunity exists after `:`
unless digits appear immediately on both sides (time: `3:14`, ratio: `2:1`).

#### Commas

A **tier 1** conditional break opportunity exists after `,`
unless digits appear immediately on both sides (numbers: `1,000,000`).

### Rules 6, 7, 8: Dependent Clauses, Lists, List Items

**Rule 6** (dependent clauses):
handled by the comma rule above.

**Rule 7** (before lists):
Markdown block lists are already separated from preceding paragraphs
by blank lines, satisfying this rule structurally.
Inline enumerations introduced by a colon are handled by the colon rule.

**Rule 8** (list items):
the same algorithm is applied to list item text as to paragraph text.

### Rule 9: Hyphenated Words

This rule is automatically satisfied.
The algorithm only inserts breaks at defined break opportunities,
none of which occur inside hyphenated words.
Hyphens (`-`) are distinct from em dashes (`—`) and en dashes (`–`).

### Rule 10: Hyperlinks

**Tier 1** conditional break opportunities exist:

- Immediately before the opening `[` of a hyperlink
- Immediately after the closing `)` or `]` of a hyperlink

Neither opportunity is valid at the very start of the current line.

### Rule 11: Inline Markup

A **tier 1** conditional break opportunity exists immediately before
the opening marker of inline markup (`**`, `*`, `_`, `__`, `~~`, etc.),
unless the markup appears at the very start of the current line.

### Rules 12 and 13: Line Length

80 characters is the target maximum line length.
Lines containing hyperlinks, inline code, or other atomic tokens
that are themselves longer than 80 characters may exceed this limit
when no valid break opportunity exists before or after the token.
