# Running Mode Pressures

These entries preserve needs and possible responses for future work. Compare the responses in context and record what the prototypes establish in [findings](./findings.md).

## Recover an icon's meaning during play

**Situation:** The GM is scanning a surface with many icons and occasionally forgets what one of them means.

**Pressure:** Make the exact action or control meaning quick to recover while keeping ordinary scanning quiet.

**Failure without support:** The GM has to guess, find a legend, or read around explanations that appeared while moving the pointer.

**Observed in:** A tooltip in the inquiry prototype covered part of a neighboring row. The developer raised concern about incidental hover across a dense surface.

**Candidate responses:**

- Show individual tooltips on ordinary hover after a deliberate delay.
- Offer a quickly reachable toggle or hotkey that enables individual explanations on hover or focus.
- Offer a lens that reveals all explanations together. Compare short labels and tooltip bubbles for that state.
- Provide a concise legend for reference and compare where it is easiest to reach.

**Tensions:** Delayed hover avoids a mode switch but may still appear during scanning. Opt-in hover keeps the default quiet but adds a step before looking up one icon. Revealing all explanations helps comparison but competes with the underlying content.

## Keep a check available as play moves on

**Situation:** The GM has read a check and expects to consult it again while working elsewhere in Running Mode.

**Pressure:** Preserve convenient access to the check as the immediate focus changes.

**Failure without support:** The GM repeatedly finds and reopens the check or loses its context while navigating.

**Candidate responses:**

- Keep pinned checks in a dedicated surface.
- Keep a check in a floating window.
- Let the GM detach a pinned item into its own floating panel when separate placement would help.

**Tensions:** A dedicated surface has a predictable location but takes persistent space. Floating panels can follow the GM's workspace needs but may obscure other content or multiply. Detaching introduces another placement and recovery decision. Compare these options with several pinned items in representative layouts.

## Recognize inquiry references among other reminders

**Situation:** The GM scans a mixed list of prepared discovery material and reminders that can demand attention.

**Pressure:** Make the role of an entry recognizable quickly while preserving useful inquiry-family distinctions.

**Failure without support:** The GM has to decode a larger icon vocabulary before judging which entries need attention.

**Candidate responses:** Compare a common inquiry glyph with a colored subtype badge against the current family icons in the mixed-list prototype. A reduced family glyph may fit inside the badge.

**Tensions:** A common glyph can clarify the entry's role. A small badge may weaken the family distinctions that helped in the inquiry-only study. Test the result at representative list density. See [F014](./findings.md#f014---family-specific-colors-make-inquiry-icons-easier-to-distinguish).

## Understand what a DC or stat implies

**Situation:** The GM wants to understand the basis of a check's DC or compare several creature stats to form an impression.

**Pressure:** Make the basis and practical meaning of values available when the GM needs that context.

**Failure without support:** The GM has to reconstruct what the value means from other references or make a judgment with only the number in view.

**Candidate responses:** Reveal the explanation through a further interaction on an individual DC. Compare that with a lens that shows explanations for several values at once.

**Tensions:** A local reveal serves a focused lookup but requires repeated actions for comparison. A lens makes comparison easier but adds information to the workspace. Keep conditions that change the immediate roll in the [check's mechanics block](./findings.md#f016---group-everything-that-affects-how-the-check-is-rolled).

## Surface runtime notes where they matter

**Situation:** A note records a fact that matters when a particular scene, creature, or adventure location is relevant.

**Pressure:** Bring the note back into view when its context is relevant.

**Failure without support:** A relevant note gets lost after moving between scenes, or local notes accumulate in view across unrelated scenes.

**Observed in:** The brazier aroma remained relevant across the lab after the ignition reminder was spent. Other results may matter only in one room. See [F021](./findings.md#f021---a-rolled-result-can-outlive-its-trigger-reminder).

**Candidate responses:** Link the note to the prep it concerns, such as one or more scenes, a creature, or an adventure location. Show the note when the linked prep is relevant to the current situation.

**Tensions:** Prep links keep the list focused but take effort to set and depend on how Running Mode determines relevance. A narrow link can hide the note in another situation where it matters. A broader link keeps it accessible but adds to what the GM scans.

## Make situational changes cheap during play

**Situation:** Something happens during play that is worth recording, but capturing it involves mechanical steps such as resolving a roll, looking up an outcome, or copying details from prep.

**Pressure:** Let the GM record what happened with as little bookkeeping as possible while keeping play moving.

**Failure without support:** The GM loses momentum by switching from play to prep, or puts off recording the event and risks forgetting it.

**Observed in:** The brazier result was easy to describe as "braziers lit, rolled 6" even though creating the corresponding note could involve several edits.

**Candidate responses:**

- Let the GM select an outcome from a prepared table and save its text as a runtime note.
- Let the GM give an agent a short instruction with the source and result. The agent looks up the matching outcome in prep and records it in a runtime note.

**Tensions:** A dedicated action can be predictable, but the machinery behind it needs authored consequences and a way to handle them. Authors have to anticipate what might happen, and unusual situations are expensive to support. An agent could do the mechanical work across more cases, but it could also infer a consequence the GM never intended. That can be easy to miss during play. For a simple event, a manual session note such as "red gem" may be enough to recall the choice and its consequence later.
