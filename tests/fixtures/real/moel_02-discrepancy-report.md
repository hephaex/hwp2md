# Discrepancy Report — moel_02.human-verified.draft.md (제1장~제2장 slice)

Question-framed only (per plan F1 mechanism). No answers are asserted here — every
item below requires the human maintainer to check the actual rendered `.hwp` and
report back what they observe. This report accompanies
`tests/fixtures/real/moel_02.human-verified.draft.md`.

## Q1 — List numbering after item 7 (제2조, HIGH-CONFIDENCE-BREAKING)

Location: draft file, inside 제2조(정의), after item "7. 운영기관...".

What does the viewer show, in order, for the passage between item 7 and 제3조?
Specifically:
- Is there a line labeled "7-1." (or any other label) for the "파트너기관" definition?
- After that line, does the next definition ("벤처 스타트업 아카데미") appear as
  "1.", as "8.", or as something else?
- Does the *list* visually continue (same indent/numbering style as items 1-7) or
  does it visually restart (different indent, different numbering style, or an
  explicit visual break)?

Why this matters: hwp2md's structural (IR-level) parse shows this passage as TWO
SEPARATE numbered-list objects, with a bare paragraph ("7-1. ...") sitting between
them — not one list that got incorrectly split. Whether that reflects the source
document's actual authorial intent (two intentionally separate groups) or a hwp2md
list-continuation bug can only be settled by seeing how 한컴오피스 renders it.

## Q2 — 별지 제6호 form-reference formatting (제9조)

Location: draft file, inside 제9조, describing the 위탁계약 체결 요청서/위탁계약서.

What does the viewer show for this reference, exactly? The machine output renders
an escaped literal `\[별지 제6호\] 서식` (square brackets around "별지 제6호",
then "서식" outside the brackets, on the same line). Please confirm:
- Is "서식" inside or outside the visual brackets/box in the source?
- Is there any special formatting (bold, box border, highlight) around this
  reference that a plain Markdown paragraph would not preserve?

## Q3 — 별지 제16호 form-reference formatting (제13조)

Location: draft file, inside 제13조, describing the 수료증 서식.

Same question as Q2, for the `\[별지 제16호\] 서식` reference in 제13조.

## Non-flagged content (HIGH-CONFIDENCE, for quick visual confirmation only)

Everything else in the draft — 제1조/제3조/제4조 through 제8조, 제10조 through
제12조, the notice preamble/revision-date block, and all numbered clause lists
(1./2./3./4./5./6./7. sequences that appear self-contained, e.g. 제4조④'s
1-4 list) — reconciled cleanly against the parsed IR in the G001 pre-verification
pass with no structural anomalies detected (correct heading levels, no dropped
nodes, no numbering resets). These do not need line-by-line re-typing; a quick
side-by-side skim against the viewer to catch anything the IR reconciliation
could not see (e.g. subtle wording, character substitution, visual layout) is
sufficient.

## Explicitly out of scope for this section-scoped golden

The 별표 2 (LMS system requirements table, near md line 417, in the 부칙/별표
section) dropped-table + null-equation-byte bug found during G001's
pre-verification pass is OUTSIDE this 제1장~제2장 slice and is not addressed by
this draft. It remains logged for a separate follow-up (NG3) and/or the
full-document stretch-goal golden.
