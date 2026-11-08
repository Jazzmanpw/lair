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
