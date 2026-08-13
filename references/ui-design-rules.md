# UI design rules

This reference distills the evaluation principles in *The UI/UX Playbook: Learn tips, tricks and principles to design beautiful UI designs* by UXPeak. Page citations use the printed playbook page first and the physical PDF page in parentheses. The source PDF is intentionally not bundled because it is about 125 MB; these are concise evaluation rules, not a reproduction of the book.

## Contents

- Visual hierarchy and clarity
- Spatial system and layout
- Consistency and visual language
- Color and typography
- Interaction cost
- Applied interface states
- Interpreting the rules

## Visual hierarchy and clarity

### Visual hierarchy - playbook pp. 6-11 (PDF pp. 7-12)

- Rank content and actions by importance to the user's task before styling them.
- Use size, weight, color, contrast, and position to make the intended reading and action order visible.
- Give the primary action clear dominance. Do not give destructive, secondary, and primary actions equal weight.
- Prevent secondary metadata, decorative imagery, or low-value metrics from competing with the user's decision.
- Check whether a first-time viewer can identify the screen purpose, key information, and next action within seconds.

### Proximity - playbook p. 12 (PDF p. 13)

- Place related labels, fields, controls, and content closer together than unrelated groups.
- Use larger separation between groups to make structure visible without relying on borders everywhere.
- Check ambiguous label-to-control relationships and repeated lists for accidental grouping.

### Clarity - playbook pp. 13-15 (PDF pp. 14-16)

- Preserve the information and context required to act; simplicity must not create ambiguity.
- Remove overwhelming choices, competing controls, and unnecessary explanation that obscure the task.
- Make labels, instructions, selections, and outcomes describe what the interface actually does.
- Treat misleading copy or reversed selection logic as a functional defect, not a wording preference.

### Simplicity - playbook pp. 22-23 (PDF pp. 23-24)

- Keep elements that help the current task and remove those that merely fill space or advertise unrelated value.
- Reduce cognitive load without hiding necessary comparison, context, or recovery.
- Judge simplicity by task comprehension and completion, not by element count alone.

## Spatial system and layout

### Alignment - playbook pp. 16-19 (PDF pp. 17-20)

- Align text, controls, imagery, and cards to intentional axes or a grid.
- Use left alignment for most left-to-right body text; use right alignment for comparable numeric values; reserve centered text for short, self-contained content.
- Keep repeated components aligned consistently across screens and states.
- Treat a near-miss alignment as meaningful when it breaks scan paths or makes the interface look structurally unreliable.

### Contrast - playbook pp. 20-21 (PDF pp. 21-22)

- Use contrast to support readability, hierarchy, focus, and recognition of interactive elements.
- Check text over images, muted text, disabled states, boundaries, and selected states under realistic backgrounds.
- Do not sacrifice readable contrast for trend or brand color.
- Treat standards-based contrast testing as separate evidence; visual inspection alone cannot prove compliance.

### Whitespace - playbook pp. 24-28 (PDF pp. 25-29)

- Give content enough room to be read, grouped, and operated without crowding.
- Use padding and margins consistently so spacing communicates relationships.
- Prefer a spacing system based on a repeatable unit instead of arbitrary values.
- Do not treat unused space as waste; use it to protect focus and legibility.
- Avoid excessive whitespace when it fragments related content or forces unnecessary scrolling.

### Layout - playbook pp. 29-34 (PDF pp. 30-35)

- Arrange content in the order users need to perceive and act on it.
- Use the viewport deliberately; preserve focus and scan paths instead of stretching every component to available width.
- Allow creative layouts only when they retain clear grouping, order, and interaction affordances.
- For authoring or configuration forms, consider mirroring the final output when that reduces translation effort.

### Balance and harmony - playbook pp. 35-37 (PDF pp. 36-38)

- Check the distribution of visual weight across image, text, controls, and empty space.
- Keep component proportions appropriate to their importance; oversized imagery or controls should not dominate by accident.
- Judge the screen as a system. Individually attractive elements can still create an unbalanced whole.

## Consistency and visual language

### Consistency - playbook pp. 37-45 (PDF pp. 38-46)

- Keep equivalent actions, components, and states visually and behaviorally consistent.
- Check shape, corner radius, button hierarchy, image treatment, card height, icon family, stroke weight, fill style, and placement.
- Allow variation only when it communicates a real difference in meaning or state.
- Prefer fixing the shared token or component when inconsistencies repeat.

### Visual cues - playbook pp. 46-48 (PDF pp. 47-49)

- Use relevant icons, imagery, avatars, and logos to accelerate recognition and explain context.
- Ensure visual cues add meaning rather than decoration or competing focal points.
- Pair unfamiliar or consequential icons with labels; a pictogram is not automatically understandable.

### Depth and texture - playbook pp. 49-64 (PDF pp. 50-65)

- Use shadow, outline, background, blur, or overlap to communicate elevation, grouping, and interaction layers.
- Prefer subtle, coherent shadows and define a repeatable elevation system.
- Use borders sparingly; whitespace and background contrast may separate regions with less clutter.
- Apply glass effects only when foreground content remains readable across the actual background.
- Break a visual-style rule only when the exception is intentional and the interface remains usable.

## Color and typography

### Color - playbook pp. 65-70 (PDF pp. 66-71)

- Reserve the primary or accent color for meaningful emphasis and interaction. When everything is accented, nothing is prioritized.
- Use background color deliberately and verify foreground readability in light and dark contexts.
- Never rely on color alone to communicate status; add text, iconography, shape, or position.
- Follow familiar status conventions unless a strong product reason and redundant signal support an exception.
- Check whether color use is consistent across screens and component states.

### Typography - playbook pp. 71-96 (PDF pp. 72-97)

- Choose typefaces for readability first and keep the font family set restrained and coherent.
- Establish hierarchy through coordinated size, weight, color, spacing, and position rather than one cue alone.
- Use readable body sizes appropriate to platform and typeface; the playbook presents 16 px as a common web baseline, not a universal mandate.
- Use tighter line height for short headings and more generous line height for paragraphs.
- Break long text into paragraphs and meaningful subheadings; keep long-form text on a stable reading axis.
- Avoid very light text colors and extra-light weights when they reduce legibility.
- Check text/background contrast against the applicable accessibility standard when compliance matters.
- Avoid using typography as decoration when it damages scanning, comprehension, or localization.

## Interaction cost

### Core model - playbook pp. 97-99 (PDF pp. 98-100)

Interaction cost includes mental effort, physical effort, and time. Inspect reading, scrolling, searching, interpreting, clicking, typing, waiting, remembering, correcting, and recovering.

### Reduction strategies - playbook pp. 99-108 (PDF pp. 100-109)

- Keep related actions near their objects and give important targets an adequate hit area.
- Reduce and organize choices; highlight recommended options only when the recommendation is legitimate.
- Chunk dense information with clear headings and progressive disclosure.
- Remove banners, pop-ups, animation, and unrelated visuals that interrupt the primary task.
- Prefer recognition over recall by exposing likely actions, familiar symbols, current state, and relevant choices.
- Remove or combine unnecessary steps, automate repetition, and preserve entered data where safe.
- Expose frequent choices directly when hidden menus add avoidable clicks and uncertainty.
- Measure improvement by reduced effort and error, not by click count alone.

## Applied interface states

These patterns come from the playbook's bonus guidance, pp. 109-141 (PDF pp. 110-142). Treat them as contextual patterns, not universal laws.

- **Immediate value:** expose useful content instead of forcing users through promotional gateways.
- **Inputs:** match field size, format, keyboard, and assistance to the expected data.
- **Verification codes:** make entry, paste, correction, and screen-reader use work as one coherent input even if the visual treatment uses separate slots.
- **Passwords:** avoid redundant confirmation when reveal controls and inline validation prevent errors more efficiently.
- **Destructive actions:** label the consequence clearly, distinguish the destructive action, provide a safe exit, and follow platform placement conventions.
- **Dense content:** divide long blocks into meaningful sections; use icons only when they improve recognition.
- **Focused flows:** remove navigation and promotion that compete with checkout, signup, booking, or another critical completion task.
- **Large screens:** constrain forms and reading content instead of stretching them merely to fill the viewport.
- **Mobile reach:** keep frequent or primary actions within comfortable reach without hiding important navigation.
- **Empty states:** explain the state and provide a relevant next action.
- **Error states:** state what happened, preserve user work, and provide a recovery path.
- **Navigation menus:** group related destinations and use consistent, meaningful visual cues.

## Interpreting the rules

- Treat the playbook as a strong visual-UI foundation, not a complete UX or accessibility standard.
- Prefer the user's task, evidence, platform convention, localization, and design system over mechanical compliance with a heuristic.
- Distinguish defects from taste. A deviation is a finding only when it creates a credible consequence or breaks an explicit constraint.
- Prefer systemic fixes to isolated pixel changes when several findings share a cause.
