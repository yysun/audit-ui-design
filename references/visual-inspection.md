# Visual inspection

Use this guide to turn the [Playbook principles](ui-design-rules.md) into inspectable screen and component findings. Use the rules reference for citations.

## Look at the whole screen, then compare the parts

At the original viewport size, form a first impression before inspecting DOM or enlarging a crop. Identify the visual anchors in the first viewport and compare them to what the screen is for. At component scale, inspect the particular labels, boundaries, and states responsible for the impression. Separate the screen's visible prominence cues from any prediction about what users notice first.

| Dimension | Compare | Evidence to record |
|---|---|---|
| Hierarchy and balance | Intended focal point vs. similarly prominent actions, headings, badges, or illustrations | Which elements appear equally or differently weighted, and which cues drive that: position, occupied area, size, weight, contrast, or filled surfaces |
| Color and contrast | Same role across components; different roles sharing a treatment; text or icon against its actual background | Which use is action, status, selection, or decoration; whether a label, shape, or other cue carries meaning without color; which foreground/background pair is hard to distinguish |
| Typography | Page title, section heading, body, metadata, labels, and values where they appear together | Roles that collapse or reverse because of size, weight, contrast, line height, or line length; where wrapping or truncation breaks a scan path |
| Spacing and alignment | A label and its own field vs. the next group; equivalent cards, columns, edges, or baselines | Which gaps or axes imply the wrong group; which repeated elements drift; whether container whitespace supports focus or interrupts the reading order |
| Components and states | Same action or state across surfaces; default vs. selected, disabled, hover, or focus states where visible | The actual variant differences in fill, border, icon style, radius, or elevation and whether those differences represent meaning consistently |

Check visual emphasis locally as well as globally: a dominant action in a modal can be appropriate even when the screen behind it has its own primary action. A dashboard can legitimately give equal weight to metrics when comparison is the goal. Confirm the intended role before treating equality as a defect.

## Substantiate the claim and give a fix that can be checked

- Use the screenshot and identify the exact region. When the visible comparison is enough, describe it directly. When a conclusion depends on a numerical threshold or a token mismatch, verify with rendered properties, layout measurements, or design specs where available. For contrast, judge the actual foreground against the actual rendered background; distinguish a qualitative legibility observation from a measured accessibility check.
- Give the proposed direction in terms of the observed relationship. Name the existing role or component variant if known. Use exact pixel values, colors, or token names only when the evidence supports them. For rechecks, reproduce the same viewport and state and compare the relevant elements again.
- A visible defect can be confirmed without a completed journey. Label predictions about what users will miss or misinterpret as hypotheses unless independently observed. A preference for a different palette or denser layout is optional unless it solves a documented problem.

**Example — emphasis and color roles:** In a settings dialog, “Save changes” and “Reset to defaults” use equally saturated filled blue buttons with matching size and weight. The dialog gives the routine commit and the reset the same visual priority. Keep the filled primary treatment for Save; give Reset the existing lower-emphasis destructive treatment with a text label that conveys the consequence. In the same state, verify that Save is the only filled primary action and Reset remains distinguishable without color.

**Example — proximity:** In the second row of a form, the “End date” label sits closer to the field above than to its own field below. That spacing visually attaches the label to the wrong field. Reduce the label-to-field gap and increase the space between field groups using the form's spacing scale. Verify at the affected width that every label is closer to its own field than to the adjacent group.
