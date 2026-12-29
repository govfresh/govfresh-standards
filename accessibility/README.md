# Accessibility

Baseline: WCAG 2.2 Level AA, the same target `marin-digital-standards` and `marin-ui` hold Marin's products to. On top of that, the sites meet every Level AAA success criterion they can with code and automated checks. Each site says what it meets in its own accessibility statement at `/accessibility-statement/`.

Conformance is partial: automated checks pass at AAA, but no site has been tested by hand with a screen reader or on a phone. `southern-unionists` is archived and was not part of the AAA work; it had an automated AA audit and keyboard checks.

Relationship:

1. W3C WCAG 2.2 (external, authoritative)
2. This document: the baseline, and which AAA criteria each site meets
3. `govfresh-ui`: implementation (focus states, semantic markup, form errors, etc.) and the checks
4. The sites

Do not restate WCAG here. Reference the specific success criteria that matter when a real decision needs one.

## How it's checked

- Each site runs ramp-check with `policy: "wcag-aaa"` on one page of each kind, light and dark, phone and desktop. A, AA and AAA findings all block, except reading level (3.1.5), which warns because old posts keep their words.
- Known false alarms go in the site's `a11y-baseline.json`, tied to one page and one screen setup, and expire after 180 days. Today: "focus partly hidden" (2.4.12) on a link that wraps onto a second line inside a sentence. ramp-check samples points in the link's whole box, which land on the words beside it; every line of the link is visible.
- `govfresh-ui` checks every component with axe at A, AA and AAA, and checks theme contrast at 7:1.
- Every built page gets the content lint (link text, reading level, abbreviations, glossary words, headings) and the structure check (landmarks, headings, icons, transcripts, frames, forms).
- How each criterion was reached: `govfresh-ui/plans/wcag-aaa.md`.

## Level AAA by site

Met, Not yet, or N/A (does not apply).

| Criterion | govfresh.github.io | lukefretwell.github.io | schemaGov |
|---|---|---|---|
| 1.2.6 Sign Language (Prerecorded) | Not yet | N/A | N/A |
| 1.2.7 Extended Audio Description (Prerecorded) | Not yet | N/A | N/A |
| 1.2.8 Media Alternative (Prerecorded) | Met | N/A | N/A |
| 1.2.9 Audio-only (Live) | N/A | N/A | N/A |
| 1.3.6 Identify Purpose | Met | Met | Met |
| 1.4.6 Contrast (Enhanced) | Met | Met | Met |
| 1.4.7 Low or No Background Audio | Not yet | N/A | N/A |
| 1.4.8 Visual Presentation | Met | Met | Met |
| 1.4.9 Images of Text (No Exception) | Not yet | Met | Met |
| 2.1.3 Keyboard (No Exception) | Met | Met | Met |
| 2.2.3 No Timing | Met | Met | Met |
| 2.2.4 Interruptions | Met | Met | Met |
| 2.2.5 Re-authenticating | N/A | N/A | N/A |
| 2.2.6 Timeouts | N/A | N/A | N/A |
| 2.3.2 Three Flashes | Met | Met | Met |
| 2.3.3 Animation from Interactions | Met | Met | Met |
| 2.4.8 Location | Met | Met | Met |
| 2.4.9 Link Purpose (Link Only) | Not yet | Met | Met |
| 2.4.10 Section Headings | Not yet | Not yet | Met |
| 2.4.12 Focus Not Obscured (Enhanced) | Met | Met | Met |
| 2.4.13 Focus Appearance | Met | Met | Met |
| 2.5.5 Target Size (Enhanced) | Met | Met | Met |
| 2.5.6 Concurrent Input Mechanisms | Met | Met | Met |
| 3.1.3 Unusual Words | Not yet | Not yet | Met |
| 3.1.4 Abbreviations | Not yet | Not yet | Met |
| 3.1.5 Reading Level | Not yet | Not yet | Not yet |
| 3.1.6 Pronunciation | N/A | N/A | N/A |
| 3.2.5 Change on Request | Met | Met | Met |
| 3.3.5 Help | Met | Met | Met |
| 3.3.6 Error Prevention (All) | N/A | N/A | N/A |
| 3.3.9 Accessible Authentication (Enhanced) | N/A | N/A | N/A |
| **Totals (met / not yet / N/A)** | **16 / 9 / 6** | **17 / 4 / 10** | **20 / 1 / 10** |

## Why not yet

- **Old content keeps its words.** Old posts, thoughts, briefs, papers, research and book pages are not rewritten, so their warnings stay. On govfresh.github.io that covers 1.4.9 (screenshots with text), 2.4.9 (one link name for two places, web addresses as link text), 2.4.10, 3.1.3, 3.1.4 and 3.1.5. On lukefretwell.github.io it covers one 2025 note (3.1.3, 3.1.4).
- **1.2.6, 1.2.7:** sign language and extended audio description need video production. Every GovFresh video has a transcript.
- **1.4.7:** podcast episodes have not been checked for background sound.
- **2.4.10 on lukefretwell.github.io:** the about page and the bio page run more than 300 words with no heading.
- **3.1.5:** lukefretwell.github.io's "What they say" page quotes people in their own words (grade 10). schemaGov's site index is a list of page names, which scores at grade 11.

## Why N/A

- No site has live audio (1.2.9), sign-in or sessions (2.2.5, 2.2.6, 3.3.9), or forms that send information (3.3.6). Search changes nothing, and outside forms are linked, not embedded.
- No words need help to pronounce (3.1.6).
- lukefretwell.github.io and schemaGov have no video or audio (1.2.6 to 1.2.8, 1.4.7).
