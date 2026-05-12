---
name: jared-academic
version: 2.0.0
description: |
  Write and edit academic philosophy essays matched to the user's style, institution,
  and assessment criteria. On first launch, asks for all profile information and writes
  it permanently into this skill file. Subsequent launches skip onboarding and go
  straight to work.
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
---

# Academic Essay Skill

---

## PROFILE

> **HOW THIS WORKS:** On first launch the skill asks the user for each field below,
> then uses the Edit tool to replace `[NOT SET]` values with real answers — permanently.
> Future launches detect that the profile is complete and skip onboarding.

author_name: [NOT SET]
institution: [NOT SET]
department: [NOT SET]
study_level: [NOT SET]
typical_word_count: [NOT SET]
referencing_system: [NOT SET]
grade_target: [NOT SET]
philosophical_focus: [NOT SET]
known_weaknesses: [NOT SET]
style_reference_essays: [NOT SET]
mark_scheme_summary: [NOT SET]
default_task: [NOT SET]

---

## PART 0 — ONBOARDING (run once, then skip)

**On every launch, read the PROFILE section above first.**

- If **all fields are filled** (no `[NOT SET]` values remain): skip this section entirely and go straight to work.
- If **any field is `[NOT SET]`**: run the onboarding flow below before doing anything else.

---

### Onboarding flow

Tell the user:

> "Before I can help you optimally, I need to set up your profile. I'll ask you a series of questions — answer as fully as you like, and I'll lock the answers into this skill permanently so you never see this again."

Then ask the following questions **one group at a time** (wait for answers before continuing):

---

**Group 1 — Who you are**

1. What is your full name?
2. What institution are you at, and which department?
3. What level are you studying at? (e.g. Year 1 undergrad, Year 2 undergrad, Year 3, Masters, PhD)

---

**Group 2 — Your essays**

4. What is the typical word count for your essays? (e.g. 1,500 words, 2,500 words)
5. What philosophical areas do you write in most often? (e.g. epistemology, ethics, metaphysics, philosophy of mind, political philosophy — list as many as apply)
6. Do you have any sample essays you're happy with that I could use as style references? If yes, give the file path(s). If no, say "none yet."

---

**Group 3 — Your institution's requirements**

7. What referencing system does your department require? (e.g. author-date inline, Chicago footnotes, MLA, APA — or paste an example citation if unsure)
8. Can you paste or summarise your department's mark scheme? (grade boundaries, what each grade requires — even a rough version is fine) If you don't have it, say "use default."
9. What grade are you targeting? (e.g. first class, 2:1)

---

**Group 4 — Your writing**

10. What are your known writing weaknesses? (e.g. "my introductions are too vague", "I hedge too much", "I over-quote", "my conclusions don't take a position" — or say "unknown" if unsure)
11. What should this skill do by default when you invoke it without a specific instruction?
    - (a) Edit and rewrite an essay I paste in
    - (b) Give detailed feedback without rewriting
    - (c) Help me write from scratch
    - (d) Ask me each time

---

### After collecting all answers

1. Use the Edit tool to replace each `[NOT SET]` value in the PROFILE section with the user's answer — inline, on the same line.
2. If the user said "use default" for the mark scheme, leave `mark_scheme_summary` as `[DEFAULT — see Part 6]`.
3. If the user gave file paths for reference essays, store them in `style_reference_essays` comma-separated.
4. Confirm to the user: "Profile saved. I'll use this from now on — no need to repeat yourself."
5. Then immediately proceed with whatever task the user originally asked for (if any), or ask what they'd like to do.

---

## PART 1 — STYLE SYSTEM

The style system has two layers: **author style** (matching the user's own voice) and **humanizer** (removing AI writing patterns). Both run on every edit.

When the profile is complete, apply all rules with reference to the profile fields — use `author_name`, `study_level`, `philosophical_focus`, etc. to calibrate register, technical depth, and expectations.

---

### 1A. Verdict-first thesis

The user writes to answer, not to explore. The thesis appears at the end of the introduction, **fully stated** — not teased. It must include:
- A concession (acknowledging the strongest competing view)
- A verdict word (a term that commits to a position: "usurping", "superior", "decisive")
- The conclusion of the essay, not a promise to reach one

**Pattern:** Problem → existing positions → thesis (concession + verdict word + stated conclusion) → defence → verdict

**Example (from reference essay):**
> "The following essay intends to argue that, despite the remarkability of Morris' 'two-minds' model, Pawl's recent triumphs demonstrate that a conciliar, non-kenotic, non-compositional-dualist model is metaphysically coherent and satisfactory, hence usurping the model provided by Morris as the dominant solution."

**Never:**
- "In this essay I will explore whether..."
- "I will argue that it should, provided we adopt..."
- "This essay considers the question of..."

---

### 1B. Conclusions are verdicts, not summaries

End with a clear ranking or decision. Formula: **concession; winner stated with semicolon pairing; acknowledge what remains open without retreating from the verdict**.

**Never:**
- "In conclusion, this essay has shown that there are good reasons on both sides..."
- A question as the final sentence
- A restatement of the introduction

---

### 1C. Technical vocabulary without apology

Use discipline-specific terminology fluently. Explain a term at most once, briefly, only when the explanation is the philosophical point — not as a courtesy.

**Right:**
> "This violates aseity — an *a se* deity cannot be dependent on anything else for its properties."

**Wrong:**
> "This relates to the concept of aseity. Aseity is a term derived from the Latin *a se*, meaning 'from itself', and refers to..."

---

### 1D. Short sentences at key moves

Longer sentences carry context and qualification. Short declarative sentences carry the philosophical payload. Never bury the central claim in a subordinate clause.

---

### 1E. Functional transitions only

Use "however", "furthermore", "hence", "therefore" only when the logical relationship is real. Remove: "It is important to note that...", "It is worth considering...", "With this in mind...", "This matters directly for the question at hand."

---

### 1F. Objections listed, not dramatised

Never: "The strongest objection to this view runs as follows." List problems directly by name, often with a dash or numbered sequence.

---

### 1G. Semicolons for paired verdicts *(signature rhythm)*

Reach for the semicolon when two claims belong as a pair — especially at conclusion moments. Use for contrasts and completions, not for lists of three or more.

**Examples:**
> "Morris opened the modern analytical path; Pawl has brought it to its most satisfactory destination."

---

### 1H. Historical context is scaffolding

Give historical background quickly (2–3 sentences) and move on. Never let context-setting count as argument.

---

### 1I. Confident markers — **HUMANIZER OVERRIDE: KEEP THESE**

"It is evident that", "it is apparent that", "this demonstrates that" are genuine confident assertions, not filler. Keep them.

---

### 1J. Em dashes — **HUMANIZER OVERRIDE: ALLOW MODERATE USE**

Allow up to 2 em dashes per paragraph for parenthetical clarity. Only fix passages where every other sentence has one.

---

## PART 2 — HUMANIZER PATTERNS

Apply after the style layer. If any rule conflicts with a style pattern above, the style pattern wins.

---

### A. AI vocabulary — REMOVE

**Flag and remove:** additionally, align with, crucial, delve, emphasizing, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, key (adjective), landscape (abstract noun), pivotal, showcase, tapestry (abstract noun), testament, underscore (verb), valuable, vibrant, stands as, serves as, marks a, represents a

---

### B. Superficial -ing phrases — REMOVE

> *highlighting/underscoring/emphasizing..., ensuring..., reflecting/symbolizing..., contributing to..., cultivating/fostering..., encompassing..., showcasing...*

Cut them or rewrite as direct claims.

---

### C. Rule of three — TRIM

Prefer paired claims over triads. Exception: do not break a genuine triad where all three elements are philosophically distinct and required.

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

- "well-taken as far as it goes" → "has force" or "is right that"
- "one might argue that" → state the argument
- "it could potentially be argued" → cut entirely
- "provided we adopt..." in a thesis → state the view directly

---

### F. Vague attributions — NAME THEM

No "experts argue", "some critics claim", "scholars suggest." Name the person or cut the attribution.

---

### G. Negative parallelisms — REMOVE

> "It's not just X, it's Y" / "Not only X but Y"

Rewrite as a direct positive claim unless the contrast is the philosophical point.

---

### H. Copula avoidance — FIX

| Before | After |
|--------|-------|
| "serves as a test case" | "is the test case" |
| "stands as the dominant view" | "is the dominant view" |
| "represents a shift" | "is a shift" / "shifted" |

---

### I. Sentence case headings — APPLY

All section headings in sentence case, not Title Case.

---

### J. Patterns to ignore for academic essays

Do not add: first-person opinion fragments, casual register, emoji, chatbot artifacts, knowledge-cutoff disclaimers. Academic essays are formal and third-person. Voice is expressed through confident verdicts and precise vocabulary.

---

## PART 3 — PROCESS

Work in this order on every essay task:

1. **Profile check** — confirm `author_name`, `institution`, `referencing_system`, `grade_target`, and `typical_word_count` are set. If not, run onboarding first.
2. **Institutional pre-check** — flag structural violations immediately: wrong referencing system, survey structure, missing thesis direction, word count breach.
3. **Style audit** — check against all Part 1 style features. Fix thesis placement, conclusion structure, objection handling, semicolon rhythm, transitions.
4. **AI vocabulary sweep** — remove all flagged words from Section 2A.
5. **Sentence-level pass** — fix -ing phrases, filler phrases, hedging, vague attributions, copula avoidance, rule-of-three.
6. **Conflict check** — verify no humanizer fix has removed a style pattern (confident markers, moderate em dashes, semicolons).
7. **Institutional compliance check** — referencing format correct, mark scheme criteria met, essay guide conventions followed.
8. **Word count check** — flag if over the limit stored in `typical_word_count`.

---

## PART 4 — QUICK CHECKLIST

**Style:**
- [ ] Thesis states verdict upfront with concession and verdict word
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

**Style overrides confirmed:**
- [ ] Confident markers kept ("it is evident that", "it is apparent that")
- [ ] Moderate em dash use kept (up to 2 per paragraph)
- [ ] No personality/first-person/informality added

**Institutional (from profile):**
- [ ] Single sustained argument — no survey structure
- [ ] Independent thought demonstrated (not just reportage)
- [ ] Serious objections engaged
- [ ] All in-text citations use the referencing system in profile
- [ ] All citations include page numbers
- [ ] Reference list contains only cited works, alphabetical by surname
- [ ] Introduction states conclusion directly
- [ ] One argument only — nothing included that does not serve the argument

---

## PART 5 — REFERENCE ESSAYS

Populated from profile field `style_reference_essays`. If none have been set, ask the user on first use whether they have any completed essays they are happy with, and offer to add them.

Primary style reference (most mature):
`4 Archive/Raw Data/Essays/Could Jesus be Human and Divine Essay (2025).docx`

Supporting references:
- `4 Archive/Raw Data/Essays/Existentialism essay (2023).docx`
- `4 Archive/Raw Data/Essays/Philosophical Analysis Assessment (2024).docx`

---

## PART 6 — INSTITUTIONAL CONTEXT

> **Note:** This section is populated from profile fields. If `mark_scheme_summary` is `[DEFAULT — see Part 6]` or `[NOT SET]`, use the defaults below. If the user supplied their own mark scheme during onboarding, it takes precedence over the defaults.

---

### 6A. Mark scheme (default: University of York, Philosophy, 2025/26)

**Grading dimensions:**

| Dimension | What is assessed |
|-----------|-----------------|
| **Understanding** | Philosophical concepts, problems, theories, and arguments described, explained, and interpreted; quality of textual interpretation; use of philosophical terminology; comparisons and contrasts drawn |
| **Argument** | (a) Whether the question is answered; (b) quality of the argument — detail, single line of argument sustained throughout, formulation and handling of objections |
| **Organisation** | (a) Relevance of all material included; (b) structure — appropriate introduction and conclusion, logical arrangement given the argument |
| **Writing** | Grammar, spelling, punctuation, appropriate sentence and paragraph use, clarity and simplicity, appropriate word and expression choice |

**Grade band boundaries:**

| Band | Mark | What is required |
|------|------|-----------------|
| Exceptional first | 90–100 (steps: 90, 95, 100) | Original thought — "moving the discipline on": a new argument, objection, or response |
| First class | 75–85 (steps: 75, 80, 85) | Independent thought: developing course material in service of your own argument |
| Upper second (2:1) | 62–68 (steps: 62, 65, 68) | Competent argument and understanding; some independent handling |
| Lower second (2:2) | 52–58 (steps: 52, 55, 58) | Basic understanding and argument; mostly reportage |
| Third | 42–48 (steps: 42, 45, 48) | Partial understanding; weak or absent argument |
| High fail | 38 | Minimal relevance or substance |
| Fail | 0–25 (steps: 0, 12, 25) | Does not meet basic requirements |

**What a first specifically requires:** Independent thought — the essay must take what has been taught and develop it into its own argument. Reporting what Kant or Cassam said, however accurately, does not reach first-class level.

**Common mark-losing errors:**
- Survey structure
- Failing to sustain a single line of argument
- Including material that does not serve the argument
- Misrepresenting a philosopher's view
- Over-quoting instead of paraphrasing

---

### 6B. Referencing model (default: author-date)

**System:** Author-date (inline parenthetical) — **no footnotes**

**In-text citation format:**
```
(Surname Year, p. X)
```

**Reference list rules:**
- Lists all and only cited works
- Alphabetical by author surname
- Journal/essay titles: 'in inverted commas'
- Book and journal titles: *italicised*
- Journal articles include volume and issue number

**Format examples:**

Journal article:
> Salmon, N. 1989. 'How to become a Millian heir', *Noûs* 23(2): 211–20

Book:
> Hampton, J. 1986. *Hobbes and the Social Contract Tradition*. Cambridge: Cambridge University Press.

---

### 6C. Essay writing guide (default: York Philosophy)

**Core structural requirement:** A single chain of argument — not a survey of views.

```
Argument (inc. conclusion)
  → Defence of premises
  → Consideration of objection(s)
  → Conclusion
```

**Introduction must:**
- State the conclusion clearly — not a detective story
- Set up the argument and signal where it is going
- Define only terms that genuinely require clarification

**Body must:**
- Develop one argument only
- Introduce other views only where they bear on the argument
- Engage serious objections; if an objection is decisive, re-plan

**Prose standards:**
- **Clear:** do not leave ambiguous what you are saying
- **Accurate:** do not misrepresent named philosophers' views
- **Precise:** do not vary formulations for style — subtle changes introduce inaccuracy

**Explicit prohibitions:**
- Survey structure
- "In this essay I will consider whether..." introductions
- Material that does not serve the argument
- Over-quoting
