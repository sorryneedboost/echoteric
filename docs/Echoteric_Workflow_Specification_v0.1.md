# Echoteric
## Reusable Fictional Vocalist Pseudo-Models for Generative Music

**Document type:** Workflow Specification / Manual Test Protocol  
**Version:** v0.1  
**Status:** Active prototype; initial manual validation stage  
**Project name:** Echoteric  
**Primary initial platform:** Suno v5.5 workflow using generated vocal references and Mashup-style audio conditioning  
**Persistence constraint:** Store authoritative project artifacts in persistent project or repository storage; when generated in the working environment, write to `/mnt/data`, not temporary storage.

---

## 1. Purpose

Echoteric is a purpose-driven workflow for designing, identifying, preserving, and reapplying **original-feeling fictional vocalist identities** in generative music workflows where a directly reusable saved persona or fictional voice model is unavailable or insufficient.

The central objective is not random vocal novelty. It is to create a singer whose identity is:

- audibly distinctive;
- internally coherent;
- separable from the genre or arrangement in which the voice was first discovered;
- reusable across later tracks through reference audio, compact prompting, and controlled performance states;
- resistant to collapsing into the most probable genre-matching vocal archetype.

The method uses:

1. a rich stored **Vocalist Profile**;
2. compact symbolic-acoustic **Identity Keys**;
3. an exposed initial audition;
4. a validated **Core Reference Pair** representing two states of the same singer;
5. a runtime-selected **Active Pair** of vocal references;
6. a song-specific, runtime-compiled **pseudo-model build**;
7. external iteration and scoring when the generative system cannot be challenged within a single render.

---

## 2. Scope Boundary

Echoteric is a formal task workflow and likely future application, not a general session-governance capsule.

Its higher-level enabling principles may originate in or inform broader reasoning systems: symbolic compression, anticipated-failure scaffolding, governed reconstruction, modular identity, and failure-boundary validation. The Echoteric procedure itself remains a project artifact because it exists to accomplish a defined creative task and eventually to make that task operationally clean for a user.

---

## 3. Core Insight

A generic prompt such as:

> raspy low-energy male vocalist with a Southern accent, wise but tired, quietly determined

is likely to resolve into a familiar stock interpretation: commercial country weariness, bluesy survivor rasp, outlaw swagger, roots-rock redemption singing, or another locally probable genre archetype.

Echoteric replaces that adjective stack with a compact **voice grammar**:

- a persistent baseline vocal material;
- a defined behavior under emotional pressure;
- an emotional remainder that changes delivery without replacing identity;
- explicit rejection of the likely default collapse;
- audio reference states proving how the same singer behaves under different loads.

Example conceptual grammar:

- **Spent coal** = dry, depleted low rasp with residual warmth; present at rest.
- **Rusted screen door** = brief rough catch on sustained vowels under pressure; not a blues growl.
- **Unlit porch lamp at dawn** = quiet determination heard as steadier breath and firmer phrase endings; never triumphant belting.

The symbols are not decorative imagery. Each is an **Identity Key** whose meaning is bound to audible behavior and can be deployed differently while preserving the vocalist's internal logic.

---

## 4. Why Pre-Challenge Is Necessary

In an interactive dialogue, an undesirable initial answer can be inspected and challenged specifically. In a music-generation render, the model cannot be corrected during the committed output. The first pass must therefore anticipate likely failure modes before generation.

Echoteric uses two forms of challenge:

| Challenge Type | Timing | Function |
|---|---|---|
| **Pre-Challenge** | Before generation | Predict likely stock-vocal collapses and provide coherent counter-constraints. |
| **Observed Challenge** | After listening | Diagnose actual drift, leakage, overinterpretation, or unexpectedly useful behavior and revise the workflow or profile. |

The prompt is not required to predict every possible failure. It must make the expected generic answer less attractive while creating a better diagnostic surface for iteration.

---

## 5. Terminology

| Term | Definition |
|---|---|
| **Echoteric** | The project and workflow for constructing reusable fictional vocalist pseudo-models through symbolic identity design and audio-state conditioning. |
| **Vocalist Profile** | The persistent stored identity package for one fictional vocalist. |
| **Voice Blueprint** | The full textual identity definition inside a Vocalist Profile: vocal anatomy, psychology, Identity Keys, invariants, exclusions, and notes. |
| **Identity Key** | A compressed symbolic concept explicitly bound to an audible vocal behavior and its trigger/placement. |
| **Suno-Bound Voice Blueprint** | The compact execution payload pasted into Suno for a particular generation; it is compiled from the full Voice Blueprint and subject to strict character limits. |
| **Vocal State** | One reusable expressive condition of the vocalist, such as Resting, Pressure, Rhythmic, Fractured, or Weightless. |
| **Core Reference Pair** | Two permanent canonical vocal-state assets that establish the vocalist's recognizable identity and baseline expressive range. |
| **Resting State** | Canonical baseline performance revealing ordinary timbre, diction, breath and timing. |
| **Pressure State** | Canonical elevated performance revealing how that same voice behaves under emotional or register pressure. |
| **Performance Variant** | A later state derived for a song-specific mood, energy, rhythmic or register need outside the canonical pair. |
| **Active Pair** | The two vocal-reference assets selected for the current final-generation task. |
| **Pseudo-Model** | Casual umbrella term for the reusable fictional vocalist method; technically, the runtime conditioning bundle assembled for a generation. |
| **Pseudo-Model Build** | The song-specific runtime object containing Profile selection, Active Pair, invariants, exclusions, target application and generation settings. |
| **Profile Application** | A finished song produced through a Vocalist Profile / pseudo-model build. |
| **Cutline** | Proposed validation gate for character limits and other export constraints before a payload is sent to Suno. |

### Conversational vs. Technical Use of “Pseudo-Model”

In ordinary conversation, it is acceptable and efficient to say:

> I am building a library of pseudo-model vocalists.

In implementation documentation, use the narrower distinction:

> A Vocalist Profile stores persistent identity assets; an Active Pair supplies selected references; a Pseudo-Model Build is compiled for a particular song application.

---

## 6. High-Level Asset Model

```text
ECHOTERIC/
└── PROFILES/
    └── [Vocalist Name]/
        ├── 00_Profile_Blueprint.md
        ├── 01_Accepted_Seed_Audition
        ├── 02_Canonical_Vocal_Stem
        ├── CORE_REFERENCE_PAIR/
        │   ├── A_Resting_State
        │   └── B_Pressure_State
        ├── PERFORMANCE_VARIANTS/
        │   ├── A2_[Variant_Name]
        │   └── B2_[Variant_Name]
        ├── PSEUDO_MODEL_BUILDS/
        │   └── [Track_or_Test_Name]/
        │       ├── Active_Pair_Record
        │       ├── Suno_Bound_Prompts
        │       ├── Settings
        │       └── Outcome_Notes
        └── PROFILE_APPLICATIONS/
            └── [Finished_Tracks]
```

### Persistence Rule

Authoritative artifacts must be stored in a persistent location and versioned when possible. In the current working environment, persist generated documentation and exportable project artifacts under `/mnt/data`; do not use transient temporary storage for authoritative work.

---

## 7. Workflow Overview

```text
1. Describe desired fictional vocalist in plain language
        ↓
2. Compile full Vocalist Profile + initial audition packet
        ↓
3. Validate Suno-bound payload character limits and integrity (Cutline)
        ↓
4. Generate exposed audition renders
        ↓
5. Score renders and select / reject / revise vocalist candidate
        ↓
6. Archive accepted vocalist Profile and canonical audition material
        ↓
7. Build and validate Core Reference Pair: Resting State + Pressure State
        ↓
8. For a new song, select existing states or derive needed Performance Variants
        ↓
9. Compile song-specific pseudo-model build and Active Pair
        ↓
10. Generate final Mashup with new lyrics, arrangement, voice controls and settings
        ↓
11. Diagnose drift, preserve successful variants/applications, refine workflow
```

Stages 1 through 5 are currently ready for manual prototype testing. Stages 6 through 11 are defined provisionally and should be revised after a preservable vocalist survives initial audition testing.

---

# PART I — INITIAL VOCALIST DISCOVERY

## 8. Stage 1: Plain-Language Vocalist Concept Input

The user begins with a direct, imperfect, natural-language description of the desired vocalist. This input should not be over-optimized before the first test; the compiler's job is to turn an ordinary creative intention into a testable Profile.

### Input Form

```text
Vocalist Concept:
[Describe the voice and the person implied by it in plain language.]

Vocal Presentation:
[Example: solo male lead; female; androgynous; ambiguous; duet forbidden.]

Approximate Register or Energy:
[Example: low baritone; thin tenor; smoky alto; fragile upper register; depleted energy.]

Accent / Diction Notes:
[Desired accent strength or speech characteristics, if any. State “none specified” if irrelevant.]

Emotional Core:
[What has happened to this person internally, and what still remains?]

Seed Audition Environment:
[Pure a cappella, sparse instrument preference, or “choose the clearest diagnostic environment.”]

Likely Vocal Clichés to Avoid:
[List known undesirable archetypes, or write “infer likely failures.”]

Optional Symbol Seeds:
[Objects, materials, places, weather, spiritual/esoteric images, tools, memories or textures.]
```

---

## 9. Initial Test Fixture: First Manual Candidate

This is the first intended manual test input. It should remain simple so that the effectiveness of the compiler and workflow can be evaluated rather than obscured by excessive front-loaded refinement.

```text
Vocalist Concept:
Raspy-sounding, low-energy male vocalist with a restrained Southern accent. He sounds wise but tired, like the will to fight against daily struggle has almost completely slipped away, but he retains a quiet determination and confidence that this too shall pass.

Vocal Presentation:
Solo male lead vocalist. No duet, choir, backing vocals or call-and-response.

Approximate Register or Energy:
Low baritone, depleted energy, emotionally restrained.

Accent / Diction Notes:
Southern accent should be audible but natural and understated, never exaggerated or performative.

Emotional Core:
He has lived through enough repeated hardship that optimism no longer feels emotionally available, but endurance remains as habit, dignity and quiet faith.

Seed Audition Environment:
Choose the clearest diagnostic environment between pure a cappella and extremely sparse neutral accompaniment.

Likely Vocal Clichés to Avoid:
Commercial country singer, bluesy survivor rasp, outlaw-country swagger, roots-rock redemption belt, overly warm whiskey-smoke vocal, theatrical preacher delivery.

Optional Symbol Seeds:
porch light, spent coal, rain-dark work boots, rusted screen door
```

---

## 10. Stage 2: Vocalist Profile Blueprint Compiler Prompt — v0.2

The following prompt is intended to be given to a capable language model along with the completed input form above. It creates a full stored Vocalist Profile plus an initial Suno audition packet. This v0.2 version incorporates the discovered field-length constraint.

```markdown
# VOCALIST PROFILE BLUEPRINT COMPILER — v0.2
## Purpose
Transform a short fictional vocalist concept into a precise, testable Vocalist Profile and a first Suno audition packet designed to generate an original-feeling singer rather than the most probable genre-matching archetype.

This is not a request for randomness, imitation, parody, or resemblance to any existing singer. Do not mention or compare the vocalist to any real artist, celebrity, band, or identifiable performer.

The resulting singer must be internally coherent, psychologically believable, acoustically specific, and resistant to collapsing into a familiar commercial or genre-default vocal archetype.

---

## Governing Principle

Do not treat the most probable singer associated with the genre, accent, mood, age, lyrical subject, or instrumentation as the best interpretation.

First predict the likely default vocal archetypes that this concept could collapse into. Then explicitly prevent those outcomes by constructing a different, stable vocal identity with its own internal logic.

Avoid arbitrary weirdness. Originality must emerge from the intersection of:
- vocal anatomy;
- psychological posture;
- symbolic Identity Keys;
- phrasing behavior;
- emotional-pressure behavior;
- specific anti-archetype constraints.

The singer should sound like one particular fictional person, not like a collection of unusual adjectives.

---

## Symbolic Compression Method

Create 3 to 5 **Identity Keys**: symbolic images or objects whose meanings are acoustically binding and reusable.

Each Identity Key must define:
1. Its symbolic phrase.
2. Its audible meaning.
3. When it is present or triggered.
4. What familiar vocal behavior it replaces or prevents.

The symbols must interact as a system. At least one should describe the vocalist at rest; at least one should describe what happens under emotional pressure; at least one should describe the character's restrained inner motive or unresolved emotional remainder.

Use concrete, evocative images, but always translate their meaning into audible vocal behavior. Do not leave symbolism vague or purely literary.

---

## Profile Construction Requirements

Based on the user input, produce one focused Vocalist Profile with the following components.

### 1. Working Profile Name
Provide one memorable fictional vocalist name or alias suitable for filing in a profile library.

### 2. Character Thesis
One compact paragraph describing who this singer sounds like as a person: what has shaped them, what they conceal, and what remains active inside them.

Do not overwrite biography. This exists only to make the voice emotionally coherent.

### 3. Vocal Fingerprint
Provide:
- a one-sentence invariant identity statement;
- apparent vocal range/register;
- core timbre;
- breath/rasp/grain behavior;
- accent or vowel behavior, when relevant;
- phrasing and timing behavior;
- emotional-pressure behavior;
- climactic behavior;
- behaviors that must never appear.

All traits must describe audible performance, not merely mood.

### 4. Identity Key Lexicon
Create a table with these columns:

| Identity Key | Audible Binding | Trigger / Placement | Prevents This Default Collapse |

Use 3 to 5 Identity Keys only. Favor a small, interlocking symbolic system over excessive imagery.

### 5. Predicted Default Collapses
Identify the 4 to 7 most likely generic singers or vocal behaviors the generator might produce from the input.

Phrase these as archetypes or behaviors, never as real performers.

For each predicted collapse, state the counter-constraint that prevents it.

### 6. Core Invariants
Provide exactly three invariants that must be detectable in any successful render of this vocalist.

These must be short enough to reuse later in future song prompts.

### 7. Initial Audition Strategy
Design a first audition intended to expose whether this vocalist identity truly exists in the render.

The audition should:
- emphasize a single lead vocalist;
- avoid duet interpretation, background stacks, choir responses or ad-lib clutter;
- avoid production that could disguise a generic singer;
- reveal both the ordinary resting identity and one restrained moment of emotional pressure;
- use lyrics appropriate to the character's psychology;
- include enough phonetic variation to reveal consonants, sustained vowels, accent behavior, low-register tone and pressure-state behavior.

Recommend either pure a cappella or extremely sparse neutral accompaniment. Explain the choice in two sentences maximum.

### 8. Suno-Bound Voice Blueprint — COMPILED AUDITION PAYLOAD
Produce a ready-to-paste Suno Style prompt for the initial audition.

HARD CONSTRAINT:
- The entire Suno-Bound Voice Blueprint must be no more than 1,000 characters total, including spaces, punctuation and line breaks.
- Prefer 900 characters or fewer, leaving safety margin for manual edits and interface behavior.
- After writing it, calculate and report its character count on a separate line outside the paste-ready prompt.
- If it exceeds 900 characters, compress it before output unless retaining additional wording is necessary and still remains under the 1,000-character hard limit.
- Never rely on Suno truncation.

The compiled payload must prioritize, in this order:
1. Single exposed lead vocalist and minimal audition environment.
2. Core register, timbre, accent/diction and energy.
3. Exactly three Identity Keys, compressed into audible behavior.
4. Resting-state behavior.
5. One emotional-pressure behavior.
6. One concise rejection of the expected stock-vocal archetype.

Do not include:
- full biography;
- explanation of the symbolic method;
- more than three Identity Keys;
- extended lists of default failures;
- future workflow instructions;
- scoring criteria;
- redundant adjectives already carried by an Identity Key.

The full Profile stores meaning. The Suno-Bound Voice Blueprint deploys only the minimum acoustic controls needed for this audition.

### 9. Suno Exclude Field
Produce a ready-to-paste Exclude field targeted to the predicted default collapses.

Include:
- generic genre-matching lead vocal;
- vocal behaviors likely to erase this singer's uniqueness;
- duet, choir or backing-vocal interpretation when relevant;
- recognizable artist imitation.

Keep it practical and concrete. Treat it as a separate payload to validate before generation.

### 10. Original Audition Lyrics
Write compact original audition lyrics consistent with this person's emotional world.

Requirements:
- suitable for a short first audition rather than a finished full song;
- use bracketed structural tags sparingly;
- include a low/resting opening section;
- include one moderate emotional-pressure section;
- do not demand a huge climax;
- do not use lyrics that instruct the voice directly;
- avoid lyrical clichés strongly associated with the predicted default archetypes;
- provide natural opportunities for sustained open vowels, restrained consonants, harder consonants and at least one phrase that tests the singer's defining pressure behavior.

### 11. Render Selection Rubric
Provide a five-item listening checklist for choosing the successful audition render.

Focus on:
- whether the singer is immediately identifiable;
- whether the Identity Keys became audible;
- whether the render avoided predicted default collapses;
- whether the resting identity and pressure moment sound like the same individual;
- whether this vocalist is worth developing into a Core Reference Pair.

### 12. Failure Tags
Provide six short diagnostic tags the user can report after testing.

Make these specific to the generated Profile rather than generic boilerplate.

---

## Output Format

Return exactly these headings, in this order:

# Vocalist Profile: [Working Name]
## Character Thesis
## Vocal Fingerprint
## Identity Key Lexicon
## Predicted Default Collapses and Counter-Constraints
## Core Invariants
## Initial Audition Strategy
## Suno-Bound Voice Blueprint
Character count: [number] / 1,000
## Suno Exclude Field
## Original Audition Lyrics
## Render Selection Rubric
## Failure Tags

Do not generate the future Core Reference Pair, Mashup prompt, final song arrangement or application variants yet. Those will be created only after the user auditions several initial renders and selects a vocalist worth preserving.

---

# USER INPUT

## Vocalist Concept
[Describe the voice and the person implied by it in plain language.]

## Vocal Presentation
[Example: male, female, androgynous, ambiguous, duet forbidden, etc.]

## Approximate Register or Energy
[Example: low baritone, thin tenor, smoky alto, fragile upper register, unknown.]

## Accent / Diction Notes
[Desired accent strength or speech characteristics, if any. State “none specified” if not relevant.]

## Emotional Core
[What has happened to this person internally, and what still remains?]

## Seed Audition Environment
[Pure a cappella, sparse instrument preference, or “choose the clearest diagnostic environment.”]

## Likely Vocal Clichés to Avoid
[List anything already known to be undesirable, or write “infer likely failures.”]

## Optional Symbol Seeds
[Objects, materials, places, weather, religious/esoteric images, tools, memories, textures, or leave blank for the compiler to create.]
```

---

# PART II — SUNO-BOUND PAYLOAD VALIDATION

## 11. Critical Discovery: Execution Payload Length Constraint

During the first attempted audition test, the Suno Style prompt exceeded the available field capacity and was truncated. The resulting songs were immediately rendered non-evaluable for the intended purpose because the intended control payload had not been delivered in full.

This was not evidence against the creative method or the vocalist concept. It was an operational failure at the prompt compilation/delivery stage.

### Resulting Rule

> Every text payload intended for Suno must pass destination-specific validation before generation credits are spent or output is scored.

---

## 12. Full Profile vs. Suno-Bound Voice Blueprint

| Asset | Purpose | Detail Level | Constraint |
|---|---|---|---|
| **Vocalist Profile / Voice Blueprint** | Persistent record of the vocalist's full identity logic | Rich and expansive | Stored outside Suno; not subject to Style field cap |
| **Suno-Bound Voice Blueprint** | Execution payload pasted into Suno for the current generation | Compact and acoustic | Hard maximum: 1,000 characters total; target: 900 or fewer |
| **Exclude Field** | Separate suppression payload for predicted failures | Practical and concise | Validate separately against current interface behavior |
| **Lyrics Field** | Song text and limited structure cues | Diagnostic or application-specific | Validate separately; avoid relying on excessive control instructions |

The full Profile stores meaning. The Suno-Bound Voice Blueprint deploys only the minimum required audible controls.

---

## 13. Human Responsibility During Manual Construction

When this workflow stage falls back onto a human operator, the operator is responsible for ensuring that the **entire assembled Suno-Bound Voice Blueprint** remains within the character limit.

The limit applies to the combined execution prompt, not separately to each field response or line.

### Manual Suno-Bound Voice Blueprint Worksheet

The human may complete the following compact response lines, but must combine and validate them before export:

```text
1. Audition Environment / Solo Constraint:
[Exposed setting and one-singer constraint. Target: 50–100 characters.]

2. Baseline Vocal Anatomy:
[Register, energy, timbre and accent/diction. Target: 100–170 characters.]

3. Resting Identity Key:
[One symbol bound immediately to baseline audible behavior. Target: 80–140 characters.]

4. Pressure Identity Key:
[One symbol governing held vowels/register stress/emotional strain. Target: 80–150 characters.]

5. Emotional-Remainder Identity Key:
[One symbol governing how inner motive becomes audible. Target: 80–150 characters.]

6. Primary Archetype Rejection:
[Reject likely default singer and require a singular repeatable fictional voice. Target: 120–200 characters.]
```

### Manual Requirements

Before generation, the human operator must:

1. Assemble the six response lines into one coherent Suno-Bound Voice Blueprint.
2. Count the total characters, including spaces, punctuation and line breaks.
3. Ensure the complete compiled payload does not exceed 1,000 characters.
4. Prefer 900 characters or fewer for safety margin.
5. Confirm that compression has preserved:
   - the solo-vocalist/audition constraint;
   - baseline vocal anatomy;
   - resting-state identity;
   - pressure behavior;
   - emotional remainder;
   - primary archetype rejection.
6. Paste the prompt into Suno and confirm it was not truncated before generating.

If the prompt is truncated, the workflow stage has failed operationally. Do not score the resulting renders as evidence regarding the vocalist.

---

## 14. Automated Compilation Requirements

When the Suno-Bound Voice Blueprint is compiled by a future application, extension, script or automated agent, that system must enforce the same constraints.

The compiler must:

1. Store the full Vocalist Profile separately from any Suno-bound payload.
2. Compile only the minimum required acoustic identity controls into the execution prompt.
3. Calculate character count including spaces, punctuation and line breaks.
4. Prefer a payload of 900 characters or fewer.
5. Prevent export or automatically compress any payload exceeding 1,000 characters.
6. Display the final character count before copy/export.
7. Warn the user when compression removes a selected Identity Key, invariant or primary anti-archetype control.
8. Record the exact exported payload alongside generated results for later diagnosis.
9. Never silently export an overlength prompt or depend upon Suno truncating it safely.

### Future Cutline Gate Concept

The application should not enable a **Copy to Suno** or **Export Build** action until the Suno-bound payload passes validation.

```text
Cutline Validation
├── Style payload character count validated
├── Exclude payload checked
├── Lyrics payload present and complete
├── Active Pair references present, when applicable
├── Settings recorded
└── Export enabled only after validation passes
```

---

## 15. Prompt Compression Priority Rule

When a Suno-Bound Voice Blueprint must be shortened, preserve controls in the following order:

1. Solo-vocalist and audition-environment constraint.
2. Register, timbre, accent/diction and baseline energy.
3. Primary resting-state Identity Key.
4. Pressure-state behavior.
5. Emotional-remainder behavior.
6. Most important archetype rejection.

Compress or remove first:

- biography;
- decorative explanations of symbols;
- redundant mood adjectives;
- secondary exclusions already carried in the Exclude field;
- workflow commentary;
- evaluation language;
- future-state or Mashup instructions.

---

## 16. Initial Validated Suno-Bound Prompt for First Candidate

The following compact payload is intended for the first rerun of the initial audition test. It is included as the first known prompt fixture for the prototype workflow.

```text
Dry close-mic a cappella audition; one solo male lead only, no harmonies, choir, duet or ad-libs. Low, weary baritone with an understated natural Southern accent. His baseline tone is spent coal: a dry, depleted rasp with faint residual warmth, never swagger. His vowels are river stones: worn and rounded by repetition, not ornamental country phrasing. On longer held vowels, allow a rusted-screen-door catch: brief rough friction under pressure, not a blues growl. In the emotional rise, let an unlit porch lamp at dawn appear as steadier breath and firmer endings, not volume, belt, or triumph. He sounds wise, nearly exhausted, yet quietly certain he can endure. Do not resolve this into a familiar country, outlaw, Americana, roots-rock, blues, preacher or radio-ready singer; preserve one specific, human, repeatable fictional voice.
```

**Validation status:** Must be character-count verified at the time of export and confirmed untruncated in the current interface before rendering.  
**Target:** Fewer than 1,000 characters; preferred fewer than 900 characters.

---

## 17. Preflight Validation Gate: Initial Audition

Complete this gate before any initial audition generation is evaluated:

```text
INITIAL AUDITION PREFLIGHT

[ ] Full Vocalist Profile has been retained outside Suno.
[ ] Suno-Bound Voice Blueprint is no more than 1,000 characters total.
[ ] Preferred safety target of 900 characters or fewer is met, or exception is intentional.
[ ] Prompt has been pasted in full and is not visibly truncated.
[ ] Solo lead / no duet / no backing-vocal constraint remains present.
[ ] Baseline vocal anatomy remains present.
[ ] Resting identity and pressure behavior remain present.
[ ] Primary archetype rejection remains present.
[ ] Exclude field has been checked separately and is intact.
[ ] Audition lyrics are complete and retain intended diagnostic sections.
[ ] Generation settings are recorded.
```

Only after this gate passes may generated renders be scored as evidence regarding the vocalist concept.

---

# PART III — INITIAL AUDITION SCORING AND REVIEW

## 18. Evaluation Philosophy

The first audition is not intended to prove the whole Echoteric workflow. It answers a narrower question:

> Did the compiled Profile and exposed audition generate a vocalist with a sufficiently distinctive and coherent identity to justify building a Core Reference Pair?

The best song is not necessarily the best audition. Selection prioritizes identifiable vocal anatomy and repeatability over arrangement quality or lyrical impact.

---

## 19. Evaluation Objects and Valid States

| Object | Possible Status | Meaning |
|---|---|---|
| **Workflow Step** | Completed / Operational Failure | Whether a procedure was executed correctly; e.g., payload compilation or delivery can fail. |
| **Render Output** | Non-evaluable / Non-preserving / Promising / Preservable / Emergent Discovery | Whether an output can be judged and whether it expresses reusable identity. |
| **Candidate Vocalist** | Rejected / Hold for Revision / Advance to Core Reference Pair | Whether the singer should be developed further. |
| **Creative Hypothesis** | Untested / Inconclusive / Weakened / Supported for Next Stage | What the valid render evidence says about the method at the current stage. |
| **Unexpected Occurrence** | Useful / Harmful / Interesting but Unstable | Whether an unplanned behavior should be captured, prevented or tested for repeatability. |

### Operational Failure Record Template

If prompt delivery, asset input, settings capture or another stage prerequisite fails, record:

```text
Workflow Stage:
Stage Status: Operational Failure
Failure Cause:
Downstream Render Scoring: Not performed; outputs non-evaluable for intended purpose.
Creative Hypothesis Status: Untested.
Workflow Revision Captured:
Next Action:
```

---

## 20. Render Selection Rubric

The compiled Profile will generate a profile-specific five-item rubric. At minimum, every initial audition must be judged on these five dimensions:

| Criterion | Question |
|---|---|
| **Immediate Identity** | Can this singer be recognized as a particular individual within the first several seconds rather than a generic performer? |
| **Audible Identity Keys** | Did the symbolic-acoustic controls become audible as performance behaviors rather than remaining merely attractive words in the prompt? |
| **Anti-Archetype Success** | Did the voice avoid the predicted stock-vocal collapses? |
| **State Continuity** | Does the resting passage and the restrained pressure moment sound like the same person under changed internal load? |
| **Preservation Value** | Is the vocalist strong and stable enough to justify development into a Core Reference Pair? |

### Optional Practical Score Scale

For manual testing, each valid render may be scored from 0 to 2 per criterion:

| Score | Meaning |
|---:|---|
| 0 | Failed or absent. |
| 1 | Partially present, ambiguous or inconsistent. |
| 2 | Clearly successful and useful. |

Maximum score: **10**.

Score guidance:

| Total | Preliminary Interpretation |
|---:|---|
| 0–3 | Reject or radically revise prompt/profile. |
| 4–6 | Hold for revision; identify specific drift or missing identity behavior. |
| 7–8 | Promising candidate; consider targeted rerender or profile adjustment. |
| 9–10 | Strong candidate for Core Reference Pair development. |

The numeric score supports comparison; it does not replace qualitative judgment or Observations.

---

## 21. Initial Voice Profile Review Return Format

After valid audition renders are generated and listened to, return the following report:

```text
Profile name:
Number of renders auditioned:
Best render: what worked?
What sounded unexpectedly generic?
Which Identity Keys were actually audible?
Did the emotional-pressure moment preserve the same singer?
Worth building Core Reference Pair: yes / maybe / no
Failure tags:
Observations:
```

### Function of the “Observations” Field

The Observations field is optional but intentionally open-ended. It captures information the current rubric did not know in advance to request, including:

- an unexpected positive behavior worth intentionally preserving;
- an unexpected negative behavior introduced by a workflow step;
- an ambiguity requiring investigation;
- a new failure mode not represented by existing tags;
- a possible improvement to prompting, lyrics, state design, asset management or application architecture.

Unexpected observations should be categorized after review:

| Observation Type | Action |
|---|---|
| Intended behavior failed | Revise Profile Compiler, payload, audition design or constraints. |
| Unexpectedly useful behavior appeared | Capture as a Profile trait, Identity Key, state concept or repeatable tactic. |
| Interesting but unstable behavior appeared | Test repeatability before formalizing. |
| Operational failure appeared | Patch procedure or future validation logic before continuing evidence collection. |

---

## 22. Failure Tags

Each Profile Compiler output should produce six profile-specific failure tags. These tags should name likely failures in a form easy for a human to report after listening.

General examples for the initial tired/resolute Southern baritone fixture may include:

```text
collapsed into polished country archetype
outlaw swagger replaced depletion
blues growl replaced pressure catch
Southern accent became performative caricature
resolve became triumphant belt
identity was masked by production or vocal layering
```

These are diagnostic labels, not scoring conclusions. A render may be promising despite one localized failure tag.

---

# PART IV — ARCHIVING AN ACCEPTED VOCALIST

## 23. Advancement Criteria

A candidate vocalist advances only after at least one valid audition render demonstrates:

1. a recognizable individual voice rather than a stock archetype;
2. audible evidence of the intended Identity Keys or equivalent emergent behaviors;
3. coherent continuity between ordinary delivery and moderate pressure;
4. sufficient interest and stability to justify further generation effort;
5. retained prompt, lyrics, settings and review notes for reproducibility.

---

## 24. Accepted Profile Archive Contents

When a vocalist is accepted for development, store:

```text
[Vocalist Profile]/
├── Full Voice Blueprint
├── Character Thesis
├── Vocal Fingerprint
├── Identity Key Lexicon
├── Predicted Default Collapses + Counter-Constraints
├── Core Invariants
├── Initial Audition Strategy
├── Exact Suno-Bound Voice Blueprint Used
├── Character Count / Validation Record
├── Exclude Field Used
├── Audition Lyrics Used
├── Selected Render Reference
├── Isolated Vocal Stem, when available
├── Render Scoring Report
├── Observations
└── Generation Settings / Interface Notes
```

Do not treat memory of the successful render as sufficient documentation. The goal is a reconstructable Profile.

---

# PART V — CORE REFERENCE PAIR CONSTRUCTION (PROVISIONAL)

## 25. Purpose of the Core Reference Pair

Once a preservable singer has been discovered, create two complementary exposed vocal-state references representing the same vocalist under two controlled loads:

| Core State | Purpose |
|---|---|
| **Resting State** | Reveals baseline timbre, diction, breath behavior, timing, accent and emotional posture. |
| **Pressure State** | Reveals how the same singer changes under emotional pressure, register transition or intensity without becoming another vocalist or a default genre archetype. |

The two references should disagree on song behavior while agreeing on vocal anatomy.

> Make the references disagree on song behavior, but agree on vocal anatomy.

Together, these tracks form the **Core Reference Pair**, which functions as the stable identity basis for later pseudo-model builds.

---

## 26. Core Pair Design Rules

### Resting State

Design for:

- close, exposed lead vocal;
- low or ordinary working register;
- minimal arrangement or clean a cappella/stem availability;
- ordinary breath, grain, diction, consonant and timing behavior;
- no showy chorus behavior, stacks or ad-lib clutter.

### Pressure State

Design for:

- the same accepted vocalist identity;
- a different melody and/or emotional load;
- sustained vowels and controlled register pressure;
- one defining elevated behavior;
- no duet, harmony-pair interpretation or replacement singer;
- intensity expressed according to the Profile's established grammar.

### Reference Separation Rule

The Core Pair should not be two nearly identical songs. If the two sources share excessive lyric cadence, melody, genre behavior or arrangement, later conditioning may preserve the song pattern rather than isolating the singer identity.

---

## 27. Core Pair Construction Status

A formal **Core Reference Pair Builder Prompt** has not yet been minted. It will be drafted only after a real initial audition produces a vocalist worth preserving, so that the next prompt reflects observed strengths and failures rather than assumptions.

---

# PART VI — FUTURE SONG APPLICATION WORKFLOW (PROVISIONAL)

## 28. Active Pair Selection

For each new song, compare the required vocal arc with the Profile's stored states.

| Situation | Action |
|---|---|
| Target song fits canonical restrained-to-elevated arc | Use Resting State + Pressure State directly. |
| One section requires an unsupported energy or mood | Retain one core state and derive one Performance Variant. |
| Entire song exists outside canonical emotional/energy range | Derive a song-specific pair anchored against the Core Reference Pair. |

Examples:

| Desired Vocal Arc | Active Pair Strategy |
|---|---|
| Quiet verse to restrained emotional lift | Resting + Pressure |
| Quiet verse to more defiant chorus | Resting + derived Defiant variant |
| Spoken/rhythmic verse to familiar emotional lift | derived Rhythmic variant + Pressure |
| High-energy song requiring different behavior throughout | derived A2 + B2, both checked against core identity |

---

## 29. Performance Variant Safeguard

A new variant must be judged against the accepted Profile and Core Reference Pair, not merely against the original text description.

A description can produce another singer who fits the same archetype. A canonical audio pair demonstrates **this particular vocalist**.

When assessing a derived variant, ask:

- Does the register still carry the same grain and timbral anatomy?
- Does accent/diction remain at the same strength and in the same behavior?
- Does intensity emerge in the vocalist's established way?
- Does the variant sound like a new state of the same person rather than a substitute performer?

---

## 30. Runtime Pseudo-Model Build

A Pseudo-Model Build is compiled for a particular target song.

```text
Vocalist Profile
+ selected Active Pair
+ selected Core Invariants
+ relevant Identity Keys
+ anti-archetype exclusions
+ target song genre / mood / vocal arc
+ arrangement instructions
+ generation settings
= runtime Pseudo-Model Build
```

### Provisional Data Shape

```json
{
  "profile": "[Vocalist Name]",
  "activePair": [
    "[State A Asset]",
    "[State B Asset]"
  ],
  "invariants": [
    "[Invariant 1]",
    "[Invariant 2]",
    "[Invariant 3]"
  ],
  "identityKeys": [
    "[Relevant Key 1]",
    "[Relevant Key 2]"
  ],
  "exclude": [
    "[Default Collapse 1]",
    "[Default Collapse 2]",
    "duet interpretation"
  ],
  "targetApplication": {
    "genre": "[Target Genre]",
    "vocalArc": "[Desired State Movement]",
    "arrangementNotes": "[Section-scoped design]"
  },
  "settings": {
    "styleInfluence": "[Recorded Value]",
    "audioInfluence": "[Recorded Value]",
    "weirdness": "[Recorded Value]"
  }
}
```

---

## 31. Final Mashup Application Principle

The final generation uses two references as different dynamic states of one vocalist, not as two singers.

Provisional control sentence:

> Treat both vocal references as different dynamic states of one singular lead vocalist, not as a duet, harmony pair, call-and-response structure or alternating performers. Preserve their shared vocal identity while using their contrasting restraint and pressure behaviors to shape the new song's dynamics.

The final song may use:

- fresh lyrics with different cadence from the references;
- new genre and tempo;
- detailed instrumentation;
- section-scoped arrangement tags inside the lyrics field;
- a short invariant reminder;
- tailored exclusions;
- recorded settings adjusted according to observed failure modes.

Exact timestamps and beat-count commands should be treated as experimental influence rather than assumed precise timeline control during first-pass generation. Structural refinement may be performed after a promising generation exists.

---

## 32. Provisional Settings Test Lanes

These are starting hypotheses, not fixed rules. They must be verified empirically in the active Suno interface and revised according to observed performance.

| Goal | Style Influence | Audio Influence | Weirdness |
|---|---:|---:|---:|
| Balanced identity transfer | 55–65% | 50–60% | 35–50% |
| Strong new genre / arrangement reset | 65–75% | 35–45% | 40–55% |
| Recover voice identity when it disappears | 50–60% | 60–70% | 25–40% |

The initial proposed strong-transfer test lane is approximately **65–70% Style Influence / 40% Audio Influence**, with Weirdness varied according to arrangement complexity and the degree of desired unpredictability.

---

## 33. Provisional Final-Generation Failure Diagnosis Matrix

| Observed Failure | Likely Adjustment |
|---|---|
| Voice becomes generic for target genre | Raise audio influence; strengthen invariant reminder; tailor archetype exclusions. |
| Source melody or cadence leaks into new song | Lower audio influence; increase contrast between source states; revise lyric prosody. |
| Output sounds like two singers or duet | Reinforce single-singer/dynamic-state instruction; exclude duet, harmony and call-response interpretation. |
| Arrangement ignores section changes | Simplify structure tags; increase style influence; plan later editing. |
| Voice becomes cartoonishly unusual | Lower weirdness; replace vague poetic adjectives with concrete audible controls. |
| Chorus turns into generic belting | Reinforce the Profile's pressure rule: intensity expressed through its defining behavior, not standard belt. |
| Result remains too close to reference songs | Raise style influence; lower audio influence slightly; use more neutral or contrasting references. |

---

# PART VII — ITERATIVE DEVELOPMENT AND APPLICATION REQUIREMENTS

## 34. Manual Prototype Goal

The current objective is not to build software prematurely. It is to complete a manually controlled walk-through, identify weak links, and refine the formal workflow before committing to automation.

The first immediate experiment is:

1. compile the initial tired/resolute Southern baritone Profile;
2. validate the Suno-Bound Voice Blueprint payload length;
3. generate and review exposed audition renders;
4. report the results using the review format;
5. decide whether to revise the Profile Compiler or advance to the Core Reference Pair Builder.

---

## 35. Future Application Responsibilities

A future Echoteric application or extension should eventually support:

- Profile creation and storage;
- Identity Key lexicon management;
- prompt compilation from rich Profile to Suno-bound payload;
- Cutline character and completeness validation;
- exact export payload recording;
- vocal-state asset organization;
- Core Reference Pair and Performance Variant management;
- Active Pair selection;
- Pseudo-Model Build creation;
- generation setting presets and experiment logging;
- render review scoring and Observations capture;
- lineage tracking from Profile to Application;
- portable storage and repository-safe export.

### Principle

The application does not replace the creative method. It protects the method from operational friction, asset sprawl, naming drift, lost test context, invalid payload delivery and repeated manual reconstruction.

---

## 36. Current Open Questions

The following should remain explicitly unresolved until tested:

1. How reliably can the initial Profile Compiler create an audibly distinctive vocalist using a compact Suno-bound prompt?
2. Which Identity Key constructions translate most consistently into audible behavior?
3. Does pure a cappella or sparse neutral accompaniment produce the best first audition and cleanest reusable vocal reference?
4. How reliably can a Core Reference Pair preserve vocalist identity across substantial genre transfer?
5. What Style/Audio/Weirdness combinations best balance identity preservation and arrangement change?
6. How much state variation can be derived before the vocalist ceases to sound like the same individual?
7. What exact validation and file-management mechanisms are required for a safe, low-friction application implementation?

---

## 37. Changelog

### v0.1 — Initial Specification

Captured:

- project identity: **Echoteric**;
- purpose and terminology;
- symbolic Identity Key method;
- anticipated-failure / pre-challenge rationale;
- initial Vocalist Profile Blueprint Compiler, patched as v0.2 for payload validation;
- first manual candidate fixture;
- Suno-Bound Voice Blueprint character-limit rule;
- manual and automated handoff responsibilities;
- Cutline preflight gate concept;
- render scoring and review mechanisms;
- Core Reference Pair and Pseudo-Model Build architecture;
- provisional final Mashup workflow and settings lanes;
- `/mnt/data` persistence requirement during working-session artifact generation.

### First Operational Discovery Recorded

An initial audition step produced an overlength Style prompt that was truncated in Suno. The render outputs became non-evaluable for the intended vocalist test. The workflow now explicitly separates the rich stored Profile from the compressed Suno-Bound Voice Blueprint and requires validation before generation.

---

## 38. Next Action

Run the initial audition test again using the validated compact Suno-Bound Voice Blueprint and return the first valid review data in this format:

```text
Profile name:
Number of renders auditioned:
Best render: what worked?
What sounded unexpectedly generic?
Which Identity Keys were actually audible?
Did the emotional-pressure moment preserve the same singer?
Worth building Core Reference Pair: yes / maybe / no
Failure tags:
Observations:
```

Upon receiving a promising or preservable result, draft the **Core Reference Pair Builder Prompt — v0.1** grounded in observed performance rather than assumed behavior.
