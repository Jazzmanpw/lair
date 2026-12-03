# Environmental Reminder Prototype

The [Paper study](https://app.paper.design/file/01M6RARYCG80FF2JV7F3BWHQ1K/p-2-0) compares how the GM recognizes environmental reminders and what should stay visible as a scene changes. Its fixtures come from the [Salty Scars lab](../../../../../docs/salty-scars-lab-room-map.md) and Pathfinder GM Core.

## Boards

| Board                                  | Exercises                                                                                              |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 01 - What the reminder leads with      | Condition-first and name-first rows for the kennel door trap and the three-headed dog's aura.          |
| 02 - Trap and aura resolution          | Separate expanded states for the kennel trap and the aura, including how the trap can be disabled.     |
| 03 - Owner and trigger cue             | A place or object and an icon, with and without an icon label as secondary text.                       |
| 04 - Bearowl active and inactive       | Explicit state text versus muting the row when the bearowl stops thrashing.                            |
| 05 - Braziers and the rolled result    | The same sample result in the original reminder or in a separate runtime note.                         |
| 06 - Hazard labels / clue versus place | Physical clues versus dangerous places or objects for five hazards, with shared trigger details below. |

## Prototype Caveats

- The boards show static states. Board 04 keeps an inactive row visible in both variants, and Board 05 keeps the ignition row visible after the roll. See the lifecycle findings below for the direction that came out of the review.
- Board 05 uses an illustrative roll of 6. Board 06 combines the authored brazier hall with four GM Core hazards placed in illustrative locations. Crossing the brazier hall prompts a balance check. The trap fires on failure.
- The comparisons use 400px row columns. The [composition study](../../../../../docs/planning/running-mode/tasks/reminder-inquiry-surface-composition.md) will test width, spacing, and scanning alongside other item types. The icon categories and glyphs are provisional.
- Board 02 shows one way to expand a trap or aura. The brazier hall's full hazard detail, including traversal, disarming, and charges, was deferred to [later statblock work](../../../../../docs/planning/running-mode/open-questions.md#how-should-environmental-reminders-present-statblocks).

## Outcomes

- [F019 - Places and objects made hazard reminders easier to recognize](../../../../../docs/planning/running-mode/findings.md#f019---places-and-objects-made-hazard-reminders-easier-to-recognize)
- [F020 - Inactive reminders took extra work and offered little value](../../../../../docs/planning/running-mode/findings.md#f020---inactive-reminders-took-extra-work-and-offered-little-value)
- [F021 - A rolled result can outlive its trigger reminder](../../../../../docs/planning/running-mode/findings.md#f021---a-rolled-result-can-outlive-its-trigger-reminder)
- [Surface runtime notes where they matter](../../../../../docs/planning/running-mode/pressures.md#surface-runtime-notes-where-they-matter)
- [Make situational changes cheap during play](../../../../../docs/planning/running-mode/pressures.md#make-situational-changes-cheap-during-play)
- [How should environmental reminder details be structured and presented?](../../../../../docs/planning/running-mode/open-questions.md#how-should-environmental-reminder-details-be-structured-and-presented)
