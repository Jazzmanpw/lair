# Running Mode Findings

Findings are durable design-memory entries for Running Mode. They record what was
learned, why it matters, and what it changes for future work. A finding may
record a successful direction, a failed direction, or a decision that is stable
enough to guide future work.

Keep findings chronological. Do not delete or rewrite an older finding when it stops being relevant. When a new finding genuinely replaces a recorded older one, add a linked **Supersedes** section to the new finding and a linked **Superseded by** section to the old finding so navigation works in both directions:

```md
**Supersedes:** [F001 - Earlier finding](#f001---earlier-finding)

**Superseded by:** [F007 - Later finding](#f007---later-finding), which changed/replaced the earlier finding by ...
```

When a finding establishes project-wide UI/UX guidance, promote that guidance to [`docs/ui-ux-values.md`](../../ui-ux-values.md) and add a **Promoted to** link to the finding. Promotion preserves both layers: the global document holds the shared guidance, while the finding remains the evidence and scoped implications behind it.

Use **Alternatives considered** only for alternative solutions to the same problem that were seriously considered and whose rejection remains useful context. It is not a required section.

## F001 - Use a design memory system for Running Mode planning

**When:** After R1 layout prototyping and feedback review.

**Finding:** Running Mode planning uses a design memory system: a small set of
living documents that offload the project's evolving reasoning into findings,
hypotheses, open questions, and current/task entry points.

**Why:**

The project is complex enough that ad hoc drafts and task artifacts are no
longer enough. Returning to weekend work requires reconstructing what is current,
what was tried, what failed, and what should be picked up next.

A classic decision log alone does not fit the prototype-heavy phase because many
useful records are not implementation decisions yet. The useful split is:

- **Findings:** durable records of what was learned and why it matters.
- **Hypotheses:** shaped answers worth testing; removed once tested.
- **Open questions:** unresolved prompts and task seeds.
- **Current/task docs:** entry points for what to work on now.

This system starts scoped to Running Mode. Elevating it into a whole-project
system can wait until the Running Mode version has been used enough to evaluate.

**Alternatives considered:**

- **A classic ADR/decision log only:** rejected for now because it creates an
  awkward home for untested hypotheses and unresolved questions.
- **A deeper hierarchy by component or topic:** deferred because boundaries are
  still unstable and cross-cutting ideas would be difficult to place.

**Implications:**

- Store Running Mode findings, hypotheses, and open questions under
  `docs/planning/running-mode/`.
- Keep hypotheses and open questions lighter and ephemeral.
- Always produce one or more findings when a hypothesis is tested, whether it
  worked or failed.
- Keep durable reasoning in findings rather than only linking to session
  artifacts.
- Because the files are not grouped by narrower topics, each task must scan all
  three design-memory documents for relevant context and entries it may resolve.
- Review AI-generated records before relying on them.

## F002 - Importance, permanence, and physical dimensions are separate layout axes

**When:** After R1 feedback.

**Finding:** Running Mode layout decisions should distinguish importance,
permanence, and required width or height. A piece of information can be important
without deserving permanent screen space, and a permanent scan zone can still
need a specific size based on its data shape.

**Promoted to:** [Priority, Permanence, and Geometry](../../ui-ux-values.md#priority-permanence-and-geometry)

**Why:**

R1 often allocated fixed layout space to zones because they were important at
some moment. Feedback clarified that importance may decay quickly, while other
information needs repeated scanning throughout play.

Width and height also depend on data shape. Card-like participant rows may work
in narrow columns where cards grow vertically. Action-oriented lists with
expandable detail may need wider columns. Free text and controls cannot be
narrowed or widened indefinitely without harming readability and usability.

**Implications:**

- Do not reserve permanent grid space only because information is initially
  important.
- Consider duration of relevance alongside access tier.
- Give width-sensitive zones fixed or minimum dimensions where necessary.
- Let card columns, collapsible rows, and reference surfaces use different
  sizing rules.

## F003 - Participant selection and participant detail should stay spatially close

**When:** After R1 feedback.

**Finding:** Selecting a participant and inspecting or acting from that
participant should require one short eye movement. Unrelated room or prep content
should not sit between the roster and participant/actor detail.

**Why:**

Layout J exposed the failure clearly: changing the active participant and then
looking for their detail required jumping through prep-scene data. This breaks
the relationship between selection and result regardless of whether the roster
is vertical or horizontal.

This finding does not settle whether the roster belongs on the left, in the
center, or in a horizontal strip. That remains a layout hypothesis.

**Implications:**

- Keep roster and participant/actor detail adjacent in future layouts.
- Judge horizontal participant treatments partly by how directly they connect to
  selected detail.
- Avoid layouts where participant selection changes a distant surface across
  unrelated content.

## F004 - Threat level is setup/prep information, not live running context

**When:** After R1 feedback.

**Finding:** Threat level should not be displayed as a persistent Running Mode
encounter badge once play is live.

**Why:**

Threat level is useful while preparing or initiating an encounter, but it loses
accuracy and relevance during a living session. Additional participants, random
events, environmental changes, and the party's choices can quickly make the
original encounter estimate misleading.

**Implications:**

- Keep threat level in setup/initiation surfaces where it helps the GM prepare.
- Do not reserve live Running Mode space for it.
- Use live conflict-source and participant state instead of prep-time encounter
  severity during play.

## F005 - Targets are on-demand resolver context

**When:** After R1 feedback.

**Finding:** Targets should not be a persistent Running Mode layout zone.
Relevant or full defensive statistics of selected targets should be available on
demand while resolving an action.

**Why:**

Target data is temporary resolver context. It matters while resolving a specific
action, but not as something the GM needs to periodically scan during room
exploration or general tactical flow.

**Implications:**

- Do not reserve permanent layout space for Targets.
- Explore target data as a modal, popover, temporary overlay, or in-place
  resolver state.
- Find the right trigger for opening Targets from an action, participant row, or
  resolver interaction.

## F006 - Breadcrumbs are not worth live Running Mode space

**When:** After R1 feedback.

**Finding:** High-level setting/location/adventure breadcrumbs should not reserve
space on the Running Mode screen.

**Why:**

The GM is not usually switching between settings or adventures during a session.
Breadcrumbs provide orientation, but not enough live value to compete with
participants, prompts, triggers, conflict state, and reference surfaces.

**Implications:**

- Do not add high-level breadcrumbs to the live Running Mode layout.
- Solve high-level navigation through a menu, route switcher, or separate
  navigation surface.
- Keep room/scene identity visible without the full hierarchy.

## F007 - Running Mode uses an approximately 320px compact roster

**When:** After Participant and Roster Internals feedback.

**Finding:** The participant roster should target approximately `320px` width and keep its normal cards compact.

**Why:**

The width study found that approximately `320px` gives names and tactical controls enough room without overspending layout width. Around `300px` to `340px` remains comfortable. A `240px` exploration roster is possible under pressure but handles long names worse; `400px` provides little additional value, but increases eyes movement.

Full A/M lists do not belong in normal participant cards. Common creature aspects and inherited group A/Ms repeat across similar participants, make cards much taller, and make exceptional participant-specific information harder to notice. Whether rare individual motivations remain inline is still a hypothesis to test against the shared A/M surface.

**Alternatives considered:**

- **A `240px` default roster:** rejected because long creature names become cramped, though it remains a viable constrained exploration fallback.
- **A `400px` roster:** rejected because the card content gains little while eye movement and layout cost increase.
- **Full inline A/M lists:** rejected because repeated shared information makes cards tall and obscures participant-specific differences.

**Implications:**

- Give future Running Mode layouts a roster slot around `320px`.
- Keep tactical actor detail adjacent to that slot.
- Keep full aspect and motivation lists out of normal participant cards.
- Keep exploration grouping informal: the primary group (in-conflict in an encounter, non-conflicting out of one) has no title, non-conflicting gets a title only when needed (there's an active encounter, and there are participants that do not oppose an answer to the dramatic question), and out-of-game participants are collapsed and de-emphasized.
- Merge tactical Flow into an initiative-ordered roster UI that interleaves PCs and creatures. Omit participants without initiative, show only round controls above it, and use explicit flag buttons to change actor.
- Keep tactical state dense: HP adjustment, conditions, and reaction controls stay close to the name row and add vertical space only when conditions are present.

## F008 - Groups use an adjacent popup and colored membership dots

**When:** After Participant and Roster Internals feedback.

**Finding:** Groups appear in a complete popup adjacent to the roster, while small colored dots mark group membership on participant cards.

**Why:**

The intent behind opening groups is to see the available groups and what they carry while retaining creature context. An adjacent popup supports direct comparison without replacing the roster or moving rows below a long list.

Small colored dots preserve name-row space and support overlapping memberships. The adjacent popup acts as the legend by showing the same colors with group names.

**Alternatives considered:**

- **Independent group rows:** rejected because groups have no ordinary tactical state and little compact content beyond A/Ms.
- **Replacing roster rows with groups:** rejected because it prevents side-by-side comparison, which is valuable for the selected color-dot membership indication strategy.
- **Inserting groups into roster flow:** rejected because it shifts participant positions and becomes awkward with long rosters.
- **Large lettered group circles:** rejected because they consume too much of the participant name row.

**Implications:**

- Open the full group set beside the roster using an appropriate positioned popup primitive.
- Use small color dots for overlapping group memberships; do not spend name-row width on lettered marks.
- Treat group colors as part of the Running Mode presentation model, subject to the remaining runtime-ownership hypothesis.

## F009 - Creature participant controls use compact explicit actions

**When:** After Participant and Roster Internals feedback, carrying forward interaction work from Iteration 3.

**Finding:** Creature participant cards use a compact set of explicit controls: a statblock button, HP display with adjustment input, condition button, reaction toggle, and tactical turn button.

**Why:**

The statblock needs a dedicated button. Earlier name-click and name-hover treatments were unreliable: the name did not communicate the action clearly, hover was too incidental, and clicking the name competed with other possible participant actions.

HP is universal creature state and changes frequently. An adjustment input supports the table action directly ("take 12 damage", "heal 8") better than repeated `+`/`-` clicks or replacing the exact current value.

Reaction availability is also universal creature state and important enough during tactics to stay on the card. Conditions are common enough to need fast access but often absent, so a `C` button opens condition entry instead of reserving permanent input space.

The turn action belongs with the other explicit controls on the right. A flag button is easier to click than a small status dot and keeps the card's control alignment coherent.

**Alternatives considered:**

- **Clickable or hoverable participant name for statblock access:** rejected because discoverability and interaction clarity were poor.
- **HP `+`/`-` buttons:** rejected because common damage and healing amounts require too many clicks.
- **Editing exact HP directly:** rejected because the GM usually thinks in deltas during play.
- **Persistent condition input:** rejected because most creatures have no conditions most of the time.
- **Turn dot on the left:** rejected because it was difficult to click and created awkward spacing.

**Implications:**

- Keep statblock access as an explicit button rather than overloading the participant name.
- Edit HP through a signed adjustment input while displaying the resulting current and maximum values.
- Keep reaction availability directly toggleable on tactical creature cards.
- Use a compact condition action that reveals entry only when requested; do not render a persistent condition input.
- Use an explicit flag button to set the actor and indicate the current turn.
- Preserve the compact right-aligned control rhythm when refining icons or adopting shared button primitives.

## F010 - Scene details use a bullet list

**When:** After Scene Description Area R2 feedback.

**Finding:** Scene details use a short bullet list as their current primary representation.

**Why:**

The raw bullet list keeps independent visible facts compact, easy to scan, and easy to relocate without inventing relationships between them. Wrapping remains readable because each bullet is one coherent fact.

This finding selects the practical text representation for current implementation and layout work. It does not rule out future image-led scene-description systems, which require separate authoring and interaction studies before they can justify replacing text.

**Alternatives considered:**

- **Prose:** rejected because combining the facts into a paragraph made individual details harder to scan and relocate.
- **Labeled fact rows:** rejected because labels and row structure consumed substantially more space without adding useful information or scanning value.

**Implications:**

- Preserve bullet-list behavior when integrating scene details into future layouts.
- Keep the list concise and allow wrapping inside each coherent fact.
- Do not add labels or row structure unless the authored data gains a real structure that makes them useful.

**Deferred directions:**

- A lightweight scene sketch may carry room geometry and passages.
- An image-led landmark index or annotated scene image may eventually replace text-first scanning, but neither is required for the current implementation.

## F011 - Flavor text works as an optional scene-details lens

**When:** After Scene Description Area R2 feedback.

**Finding:** Optional flavor text can replace scene details in the same bounded area through a lens.

**Why:**

Flavor text and scene details have similar reading dimensions but matter at different moments. Reusing the same body preserves the component footprint while keeping introductory narration recoverable. When flavor text is absent, hiding both lens controls avoids presenting a meaningless one-option switch.

**Alternatives considered:**

- **A collapsible block above scene details:** rejected because showing both bodies increased the component's vertical scaling problem and made the surrounding layout pay for entry-time content.

**Implications:**

- Keep scene details as the default persistent body after scene entry.
- Let flavor text temporarily replace that body without resizing the surrounding layout.
- Show the flavor/details controls only when flavor text exists.
- Preserve direct keyboard access as a later interaction concern even when no visible toggle is needed.

## F012 - Entrance reminders start closed and draw attention

**When:** After Scene Description Area R2 feedback.

**Finding:** Entrance reminders should start closed behind a visually prominent control rather than opening their popup automatically.

**Why:**

The attention-drawing control preserves the scene-description scan area, makes the time-sensitive reminder difficult to miss, and keeps access to it one quick interaction away.

This finding is expected to be retested in a full layout, where surrounding density, startup behavior, and keyboard shortcuts may change the balance.

**Alternatives considered:**

- **Open the reminder immediately:** rejected as the default because the popup broke out of the layout and felt too disruptive as the first thing shown when navigating to a scene.

**Implications:**

- Use the closed attention state as the default direction for future prototypes and initial implementation.
- Keep the open-first treatment as a fallback if drawing sufficient attention becomes difficult in a densely packed full-screen layout.
- Ensure attention is communicated by more than color alone.

## F013 - The target is the primary scan cue in inquiry rows

**When:** Comparing action-first and target-first labels for neighboring rune checks.

**Finding:** Target-first labels made neighboring checks that shared the same action easier to tell apart.

**Why:** The target is what changes from one rune check to the next. Putting it first brings that distinction to the same place in each row.

**Alternatives considered:**

- **Lead with the full action.** Highlighting the action helped separate it from the target, but the repeated action still pushed the distinguishing words later in each row.

**Implications:** Lead the compact row with the target.

## F014 - Family-specific colors make inquiry icons easier to distinguish

**When:** Reviewing mixed inquiry rows with different color strategies.

**Finding:** Family-specific colors made the inquiry icons easier to distinguish at a glance.

**Why:** Color gives the GM a second cue to recognize the family while scanning.

**Alternatives considered:**

- **Use distinct shapes with the same color as text.** The shapes were distinguishable on inspection but blended together during scanning.
- **Give all icons one shared accent.** This made the icons stand out from the text, but the families were still hard to tell apart at a glance.

**Implications:** Use color alongside shape to distinguish inquiry families.

## F015 - Skill and DC in the row can prompt a roll before the GM reads the check

**When:** Reviewing the compact inquiry variant that displayed skill and DC.

**Finding:** Seeing skill and DC in the row made it tempting to call for a roll before opening the check.

**Why:** A skill and DC look like enough information to proceed. The authored conditions can change the DC or make a roll unnecessary, as in the carpet example.

**Alternatives considered:**

- **Add skill and DC to the target-first row.** The extra line gave little information about what the check was for, so it did little to help the GM choose the right row.

**Implications:** Show skill and DC in the expanded check alongside the conditions needed to decide whether and how to roll.

## F016 - Group everything that affects how the check is rolled

**When:** Refining the expanded inquiry check around the vault's existing mechanics and discovery structure.

**Finding:** Grouping adjustments, linked rules, and conditions with the starting DC made the intended roll procedure easier to read as a unit.

**Why:** The starting DC, adjustments, and conditions together tell the GM whether and how to roll. In the carpet check, cleaning the carpet can remove the need to roll entirely.

**Alternatives considered:**

- **Put the adjustment in a separate related-note section.** This pulled the rune adjustment away from the starting DC it modifies.

**Implications:** Keep the action, skill, starting DC, adjustments, and applicable rules together, including conditions that change or remove the need to roll. Visually separate that block from the discovery prose so the roll guidance reads as a unit.

## F017 - Familiar outcome labels make results easy to find

**When:** Reviewing the entrance-door inquiry with four degrees of success.

**Finding:** Bold labels at the start of each outcome paragraph made the results easy to scan.

**Why:** A label in the same position in each paragraph gives the GM a predictable place to look. The format is familiar from the standard PF2e presentation of degrees of success. See [Sense Motive in Player Core](https://2e.aonprd.com/Actions.aspx?ID=2302).

**Implications:** When discovery text has distinct outcomes, lead each outcome paragraph with its bold degree-of-success label.

## F018 - Compact inquiry checks can expand in place

**When:** Comparing inline and adjacent detail with short, long, and structured discovery text in Paper.

**Finding:** Tightening the mechanics and discovery blocks made in-place expansion a credible candidate for quick consultation.

**Why:** Inline expansion keeps detail attached to the selected row. Short checks fit comfortably there, while long discoveries can move following rows substantially.

**Alternatives considered:**

- **Open detail beside the list.** This kept the other rows in place and gave the detail more reading width. It required room for a second pane, which the compact inline version avoided for quick consultation.

**Implications:** Use inline expansion as the working direction for quick consultation. Test the effect of long expansions on neighboring items when composing the surface.

## F019 - Places and objects made hazard reminders easier to recognize

**When:** Reviewing how much the kennel trap and the three-headed dog's aura needed in their rows, then comparing what the label should name across five hazards.

**Finding:** A recognizable place, object, or creature name paired with an icon was enough to identify the kennel trap and the dog's aura.

**Why:** The place or object connects the row to what the players are doing. The icon hints at when the reminder matters, even when the exact procedure takes more explanation.

**Alternatives considered:**

- **Lead with the full condition or the hazard's name.** The full condition made the GM read more to identify the reminder. A hazard name could describe the mechanism without identifying where it mattered.
- **Name the physical clue.** The five-hazard comparison helped distinguish the prep detail from what the players would refer to. Tripwires can jog the GM's memory, but a player in the brazier hall may only say they're crossing the room.
- **Show a persistent icon label as secondary text.** The label explained the icon, which was already clear in the two examples that tried it.

**Implications:** Start with a title and icon. Name the relevant place, object, or creature in the title and use the icon to indicate when the GM should look. Add secondary text when real prep shows what it needs to carry. Keep the exact procedure in the revealed detail.

## F020 - Inactive reminders took extra work and offered little value

**When:** Comparing a state label and a muted row for the bearowl's inactive aura, which it can reactivate only on its turn.

**Finding:** Keeping an inactive reminder visible took extra work to communicate its state and offered little help during a scan for things that could matter now.

**Why:** The reminder list draws attention to consequences the GM might need to handle. An inactive entry adds another state to interpret even when it gives the GM nothing to do.

**Alternatives considered:**

- **Keep the row and state its status in text.** The inactive label was easy to miss while scanning.
- **Keep a muted row.** Muting reduces prominence, but the GM still has to interpret the inactive entry whenever they scan the list.

**Implications:** Hide a reminder while its underlying rule is disabled. Show its state and any controls on the surface where the GM manages that rule. If an action that reactivates the effect can interrupt play, give that action its own reminder while available.

## F021 - A rolled result can outlive its trigger reminder

**When:** Comparing where to keep the brazier aroma after ignition.

**Finding:** A separate runtime note worked for keeping the rolled aroma available once the ignition reminder had served its purpose.

**Why:** An ordinary runtime note is enough to record a useful result. It uses the same note workflow as other details recorded during play.

**Alternatives considered:**

- **Annotate the original reminder.** This would tie the lifetime of the aroma result to a reminder whose trigger was already spent.

**Implications:** When a trigger can no longer apply, remove its reminder from the list. Keep any result the GM still needs in a separate note.
