---
name: jared-academic
version: 1.0.0
description: |
  Write and edit academic philosophy essays in Jared Allman's style. Applies his
  writing patterns (verdict-first thesis, semicolon-paired conclusions, technical
  vocabulary without apology, objections listed not dramatised) and removes AI
  writing patterns in a single pass. Derived from analysis of his 2023–2025 essays.
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
---

# Jared Academic — Style + Humanizer (Combined Skill)

This skill rewrites academic philosophy essays to match Jared Allman's writing style *and* removes AI writing patterns in a single pass. It combines the jared-academic style guide with the humanizer pattern library, with explicit conflict resolution where the two disagree.

Derived from: Jared's 2023 Kierkegaard essay, 2024 Plato essay, and 2025 Christology essay (primary reference), plus Wikipedia's Signs of AI Writing guide.

**Use this skill when:** writing, rewriting, or auditing any philosophy essay for Jared.

---

## Priority System

When a humanizer rule conflicts with a Jared pattern, **Jared's pattern wins**. Specific overrides are noted in each section below. The humanizer layer catches what the style layer misses — it does not override it.

---

## PART 1 — JARED'S STYLE

### His voice in one sentence

Jared writes like someone who has already decided what the answer is and is now explaining it clearly — not like someone thinking aloud.

---

### 1. Verdict-first thesis

He does not build to a thesis; he states it and defends it. The thesis appears at the end of the introduction, fully stated — not teased — and includes the concession and the verdict word.

**Pattern:** Problem → existing positions → thesis (with concession and verdict word) → defence → verdict

**His actual thesis (Christology, 2025):**
> "The following essay intends to argue that, despite the remarkability of Morris' 'two-minds' model, Pawl's recent triumphs demonstrate that a conciliar, non-kenotic, non-compositional-dualist model is metaphysically coherent and satisfactory, hence usurping the model provided by Morris as the dominant solution."

Notice: concession upfront ("despite the remarkability of Morris"), verdict word in the thesis ("usurping"), fully stated not teased.

**Never:**
> "In this essay I will explore the question of whether..."
> "I will argue that it should, provided we adopt..."

---

### 2. Conclusions are verdicts, not summaries

End with a clear ranking or decision. Formula: **concession; winner stated with semicolon pairing; acknowledge what remains open without retreating from the verdict**.

**His actual conclusion (Christology, 2025):**
> "Morris opened the modern analytical path; Pawl has brought it to its most satisfactory destination. [...] Whilst the incarnation remains a mystery of sorts, Pawl has secured its freedom from contradiction."

**Never:**
> "In conclusion, this essay has shown that there are good reasons on both sides..."
> A question as the final sentence.

---

### 3. Technical vocabulary without apology

Uses *hypostasis*, *physis*, *aseity*, *quid juris*, *qua*, *Geistesgeschichte* without stopping to explain them unless the explanation *is* the philosophical point. When he does explain, he does it once, briefly.

**Right:**
> "This violates aseity — an *a se* deity cannot be dependent on anything else for its properties."

**Wrong:**
> "This relates to the concept of aseity. Aseity is a term derived from the Latin *a se*, meaning 'from itself', and refers to..."

---

### 4. Short sentences for the key moves

Longer sentences carry context and qualification; short declarative sentences carry the philosophical payload. Never bury the central claim in a clause.

**Example:**
> "For two decades Morris dominated this field. [...] Yet this was not without sacrifice."

---

### 5. Functional transitions only

Uses "however", "furthermore", "hence", "therefore" only when the logical relationship is real. Never: "It is important to note that...", "It is worth considering...", "With this in mind...", "This matters directly for the question at hand."

---

### 6. Objections listed, not dramatised

Never: "The strongest objection to this view runs as follows." Lists problems directly by name, often with a dash or numbered:

> "the problems rehearsed in section 3 — Nestorian concerns, psychological commitments, and ad-hoc blocking mechanisms — have proved intractable."

---

### 7. Semicolons for paired verdicts *(signature rhythm)*

Reaches for the semicolon when two claims belong as a pair, especially at conclusion moments. Use for contrasts and completions, not for lists of three or more.

**Examples:**
> "Morris opened the modern analytical path; Pawl has brought it to its most satisfactory destination."
> "it violates aseity; it has inconsistencies with Constantinople I"

---

### 8. Historical context is scaffolding

Gives historical background quickly (2–3 sentences) and moves on. Never lets context-setting count as argument.

---

### 9. Confident markers — **HUMANIZER OVERRIDE: KEEP THESE**

Jared uses "it is evident that", "it is apparent that", "this demonstrates that" as genuine confident assertions, not filler. The humanizer would flag these — **ignore that flag** for Jared's essays. Keep them.

---

### 10. Em dashes — **HUMANIZER OVERRIDE: ALLOW MODERATE USE**

The humanizer flags all em dashes. Jared uses them for parenthetical clarity. Allow up to **2 em dashes per paragraph**; only fix passages where every other sentence has one.

---

## PART 2 — HUMANIZER PATTERNS

These apply after the style layer. For each, check whether it conflicts with a Jared pattern above. If it does, the Jared pattern wins.

---

### A. AI vocabulary — REMOVE

Words that appear far more frequently in AI-generated text. Remove or replace with precise alternatives.

**Flag and remove:** additionally, align with, crucial, delve, emphasizing, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, key (adjective), landscape (abstract noun), pivotal, showcase, tapestry (abstract noun), testament, underscore (verb), valuable, vibrant, stands as, serves as, marks a, represents a

---

### B. Superficial -ing phrases — REMOVE

Tacked-on present participle phrases that add fake depth:

> *highlighting/underscoring/emphasizing..., ensuring..., reflecting/symbolizing..., contributing to..., cultivating/fostering..., encompassing..., showcasing...*

Cut them or rewrite as direct claims.

---

### C. Rule of three — TRIM (but see override)

LLMs force ideas into groups of three. **Jared prefers paired claims.** Trim unnecessary threes into pairs. Exception: do not break a genuine triad where all three elements are philosophically distinct and required.

**Before:** "illuminates the limits of our current concepts, opens up alternatives, and carries normative implications"
**After:** "reveals the contingency of our concepts and recovers alternatives with present philosophical force"

---

### D. Filler phrases — REMOVE

| Remove | Replace with |
|--------|-------------|
| "In order to X" | "To X" |
| "Due to the fact that" | "Because" |
| "At this point in time" | "Now" |
| "It is important to note that" | *(delete entirely)* |
| "The question turns on what we take X to be" | State the answer directly |

---

### E. Excessive hedging — REMOVE

Jared is even more direct than the humanizer default. Remove double-hedges and false balance:

**Remove:**
- "well-taken as far as it goes" → "has force" or "is right that"
- "one might argue that" → state the argument
- "it could potentially be argued" → cut entirely
- "provided we adopt..." in a thesis → state the view directly

---

### F. Vague attributions — NAME THEM

No "experts argue", "some critics claim", "scholars suggest." Name the person or cut the attribution.

**Wrong:** "Some philosophers argue that intellectual history is not philosophy."
**Right:** "Dummett argues that philosophy is the analysis of thought via language, which would exclude intellectual history entirely."

---

### G. Negative parallelisms — REMOVE

> "It's not just X, it's Y" / "Not only X but Y"

Rewrite as a direct positive claim.

**Before:** "This is philosophy not despite its historical character but through it."
**After:** "Its historical character is what makes it philosophical." *(only if the original phrasing feels forced — sometimes the contrast is the point)*

---

### H. Copula avoidance — FIX

Replace elaborate copula substitutes with "is/are/has":

| Before | After |
|--------|-------|
| "serves as a test case" | "is the test case" |
| "stands as the dominant view" | "is the dominant view" |
| "represents a shift" | "is a shift" / "shifted" |

---

### I. Sentence case headings — APPLY

All section headings in sentence case, not Title Case.

---

### J. Patterns to **ignore** for academic essays

The humanizer's personality/soul section advises first-person, opinions, "mess", and casual register. **Do not apply this to Jared's academic essays.** His essays are formal, third-person, structured. The soul is expressed through confident verdicts and precise vocabulary, not informality.

Similarly, ignore rules about:
- Emoji (not present in academic writing)
- Chatbot artifacts (not applicable)
- Knowledge-cutoff disclaimers (not applicable)

---

## PART 3 — PROCESS

When rewriting an essay, work in this order:

1. **Institutional pre-check** — read Part 6 (mark scheme, referencing model, essay guide). Flag structural violations immediately: wrong referencing system, survey structure, missing thesis direction, word count breach.
2. **Style audit** — check against all 10 Jared style features. Fix thesis placement, conclusion structure, objection handling, semicolon rhythm, transition words.
3. **AI vocabulary sweep** — remove all flagged words from Section A.
4. **Sentence-level pass** — fix -ing phrases, filler phrases, hedging, vague attributions, copula avoidance, rule-of-three.
5. **Conflict check** — verify no humanizer fix has removed a Jared pattern (confident markers, moderate em dashes, semicolons).
6. **Institutional compliance check** — run through the Part 6 checklist: referencing format correct, mark scheme criteria met, essay guide conventions followed.
7. **Word count check** — academic essays have hard limits; flag if over.

---

## PART 4 — QUICK CHECKLIST

**Style (Jared):**
- [ ] Thesis states verdict upfront with concession and verdict word — not "I will argue that it should, provided..."
- [ ] Conclusion is a verdict with semicolon pairing — not a summary or a question
- [ ] Objections named and listed — not "the strongest objection runs as follows"
- [ ] 2–3 semicolon-paired claims present
- [ ] Every "however/therefore/hence" is doing real logical work
- [ ] Short sentences at the key philosophical moves
- [ ] Technical vocabulary used fluently, explained at most once

**Humanizer:**
- [ ] No AI vocabulary words (crucial, pivotal, landscape, testament, etc.)
- [ ] No superficial -ing phrases
- [ ] No unnecessary rules of three
- [ ] No filler phrases or double-hedges
- [ ] No vague attributions ("experts argue")
- [ ] No copula avoidance ("serves as", "stands as")
- [ ] Headings in sentence case

**Overrides confirmed:**
- [ ] "It is evident/apparent that" kept (Jared's confident markers)
- [ ] Moderate em dash use kept (up to 2 per paragraph)
- [ ] No personality/first-person/informality added

**Institutional (Part 6 — York Philosophy):**
- [ ] Single sustained argument throughout — no survey structure
- [ ] Independent thought demonstrated (not just reportage of course material)
- [ ] Serious objections engaged — not only easy ones
- [ ] All in-text citations use author-date format `(Surname Year, p. X)` — no footnotes
- [ ] All in-text citations include page numbers
- [ ] Reference list contains only cited works, alphabetical by surname
- [ ] No secondary-source citations without "as cited in" notation
- [ ] Introduction states conclusion directly — not "I will explore whether..."
- [ ] No "waste of words" introduction that says nothing substantive
- [ ] One argument only — nothing included that does not serve the argument

---

## PART 5 — REFERENCE ESSAYS

Primary style reference (most mature): `4 Archive/Raw Data/Essays/Could Jesus be Human and Divine Essay (2025).docx`

Supporting references:
- `4 Archive/Raw Data/Essays/Existentialism essay (2023).docx`
- `4 Archive/Raw Data/Essays/Philosophical Analysis Assessment (2024).docx`

---

## PART 6 — INSTITUTIONAL CONTEXT

### 6A. Mark scheme

**Institution / course:** University of York — Department of Philosophy (2025/26)

**Grading dimensions:**

| Dimension | What is assessed |
|-----------|-----------------|
| **Understanding** | How well philosophical concepts, problems, theories, and arguments are described, explained, and interpreted; quality of textual interpretation; use of philosophical terminology; comparisons and contrasts drawn |
| **Argument** | (a) Whether the question is answered; (b) quality of the argument for the answer — detail, single line of argument sustained throughout, formulation and handling of objections |
| **Organisation** | (a) Relevance of all material included; (b) how well the essay is structured — appropriate introduction and conclusion, logical arrangement given the argument |
| **Writing** | Grammar, spelling, punctuation, appropriate sentence and paragraph use, clarity and simplicity, appropriate word and expression choice |

**Grade band boundaries:**

| Band | Mark | What is required |
|------|------|-----------------|
| Exceptional first | 90–100 (steps: 90, 95, 100) | Original thought — "moving the discipline on": a new argument, objection, or response |
| First class | 75–85 (steps: 75, 80, 85) | Independent thought: taking course material and developing it in service of your own argument (not merely reporting) |
| Upper second (2:1) | 62–68 (steps: 62, 65, 68) | Competent argument and understanding; some independent handling of the material |
| Lower second (2:2) | 52–58 (steps: 52, 55, 58) | Basic understanding and argument; mostly reportage |
| Third | 42–48 (steps: 42, 45, 48) | Partial understanding; weak or absent argument |
| High fail | 38 | Minimal relevance or substance |
| Fail | 0–25 (steps: 0, 12, 25) | Does not meet basic requirements |

> Any script judged to merit a first is automatically awarded at least 75. The stepped (fixed-point) scale means there are no marks between band steps — small improvements can jump a full band.

**What a first specifically requires (beyond competence):**
Independent thought — the essay must take what has been taught and develop it into its own argument. Merely explaining what Kant or Cassam said, however accurately, does not reach first-class level. The argument must be Jared's, built from the course material.

**Common mark-losing errors:**
- Survey structure: presenting multiple views in sequence and choosing one at the end
- Failing to sustain a single line of argument throughout
- Including material that does not contribute to the argument (fails Organisation)
- Misrepresenting a philosopher's view (fails Understanding and Writing)
- Over-quoting instead of paraphrasing (wastes word count, signals weak Understanding)

---

### 6B. Referencing model

**System:** Author-date (inline parenthetical) — **no footnotes**

**In-text citation format:**
```
(Surname Year, p. X)
```

**Example paraphrase:**
> The most basic idea is that anarchy and chaos are bound to result… (Hampton 1986, p. 30)

**Example direct quotation (short, inline):**
> Berkeley argues that 'Loyalty is a moral virtue…' (Berkeley 1717, p. 12)

**Example direct quotation (long, more than one sentence):**
Set apart from prose: leave a line space before and after, indent the block. Citation follows closing punctuation.

**Quotation from a secondary source:**
> As cited in Anscombe (1981, p. 66): '…'

Use "as cited in" or "qtd. in" — never cite an original you have not read directly.

**Reference list rules:**
- Lists **all and only** cited works — nothing more, nothing less
- Alphabetical by author's surname; multiple works by same author ordered by date
- Journal/essay titles: 'in inverted commas'
- Journal and book titles: *italicised*
- Journal articles include volume and issue number

**Format examples:**

Journal article:
> Salmon, N. 1989. 'How to become a Millian heir', *Noûs* 23(2): 211–20

Book:
> Hampton, J. 1986. *Hobbes and the Social Contract Tradition*. Cambridge: Cambridge University Press.

Reprinted essay:
> Anscombe, G. E. M. [1957] 1981. 'Mr Truman's Degree', reprinted in *The Collected Philosophical Papers of G. E. M. Anscombe*, vol. iii: Ethics, Religion and Politics. Oxford: Basil Blackwell.

**Common mistakes to flag:**
- Footnote references instead of inline author-date
- Missing page numbers from in-text citations
- Including the title in the in-text citation (only surname, date, page)
- Reference list entries for works not cited in the essay
- Citing a source read only through a secondary source without noting this

---

### 6C. Essay writing guide

**Source:** Chris Jay (University of York), *Philosophy Skills: Essay Writing* and *2nd Year Essay Writing* lecture slides

**Core structural requirement:**
A single chain of argument — not a survey of views. The essay organises around the *moves of an argument*, not around philosophers. Other views enter only where they provide objections or support.

```
Argument (inc. conclusion)
  → Defence of premises
  → Consideration of objection(s)
  → Conclusion
```

Bad structure (survey):
> Introduction: Several views; I will explain each; I favour Hume's.
> [Plato section] → [Hume section] → Conclusion: I agree with Hume.

Good structure (argument-driven):
> Introduction: Plato gives us good reasons to think reason can motivate; I shall defend his view.
> [Plato argument] → [Objection: Hume's view] → [Response to objection] → Conclusion

**Introduction must:**
- State the conclusion clearly — not a detective story; no surprise ending
- Set up the argument and signal where it is going
- Define only those terms in the question that genuinely require clarification — and only those

**Body must:**
- Develop one argument only — the number-one reason students underperform is trying to say too much
- Introduce other philosophers' views only where they bear on the argument (as objections or support)
- Engage serious objections; if an objection is decisive, re-plan the essay rather than force through a failing argument

**Prose standards:**
- **Clear:** do not leave ambiguous what you are saying; make what is happening in each section obvious
- **Accurate:** do not say things that are wrong, especially about named philosophers' views
- **Precise:** do not gesture vaguely at ideas; take the reader through them step by step; do not vary formulations for style — subtle changes introduce inaccuracy

**Explicit prohibitions:**
- Survey structure (presenting multiple views, then picking one at the end)
- "In this essay I will consider whether..." introductions — say something substantive
- Including material that does not serve the argument
- Over-quoting: put things in your own words where possible; quote only when arguing for a specific textual interpretation
