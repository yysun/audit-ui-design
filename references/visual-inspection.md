# Visual inspection

Use this guide to turn the [Playbook principles](ui-design-rules.md) into inspectable screen and component findings. Use the rules reference for citations.

## Look at the whole screen, then compare the parts

At the original viewport size, inspect how the screen is arranged before inspecting the DOM or enlarging a crop. Check grouping and alignment across the whole screen, then inspect the spacing inside each region. Next compare the visible anchors with the screen's purpose. Separate visible prominence cues from predictions about what users notice first.

| Dimension | Compare | Evidence to record |
|---|---|---|
| Layout, spacing, and grouping | A label and its own field compared with the next group. Equivalent cards, columns, edges, and baselines. The same group at different available widths | Which gap or axis implies the wrong group, which elements drift, or which content wraps, clips, or overflows. Name the viewport and whether it supports the intended reading order. |
| Hierarchy and balance | Intended focal point vs. similarly prominent actions, headings, badges, or illustrations | Which elements appear equally or differently weighted, and which cues drive that: position, occupied area, size, weight, contrast, or filled surfaces |
| Typography | Page title, section heading, body, metadata, labels, and values where they appear together | Roles that collapse or reverse because of size, weight, contrast, line height, or line length; where wrapping or truncation breaks a scan path |
| Color and contrast | Same role across components; different roles sharing a treatment; text or icon against its actual background | Which use is action, status, selection, or decoration; whether a label, shape, or other cue carries meaning without color; which foreground/background pair is hard to distinguish |
| Components and states | Same action or state across surfaces; default vs. selected, disabled, hover, or focus states where visible | The actual variant differences in fill, border, icon style, radius, or elevation and whether those differences represent meaning consistently |

Check visual emphasis locally as well as globally: a dominant action in a modal can be appropriate even when the screen behind it has its own primary action. A dashboard can legitimately give equal weight to metrics when comparison is the goal. Confirm the intended role before treating equality as a defect.

## Check interaction when it affects the finding

For static evidence, state the task and mark unobservable behavior as unverified. In a live flow, define an observable outcome, then walk only the steps needed to check it. Open relevant default, loading, empty, error, success, disabled, and focused states. Check responsive fit, long text, enlarged text, and keyboard behavior when they matter to the request. Use reversible scenarios to inspect recovery paths.

Keep interface observations, expert walkthroughs, and representative-user evidence distinct. If research, analytics, or support evidence is available within scope, use it to judge frequency and consequences and record its source and population. Reserve outcome and conformance claims for direct evidence. If a high-impact assumption remains uncertain, name the smallest test needed to resolve it.

## Substantiate the claim and give a fix that can be checked

- Use the screenshot and identify the exact region. When the visible comparison is enough, describe it directly. When a conclusion depends on a numerical threshold or a token mismatch, verify with rendered properties, layout measurements, or design specs where available. For contrast, judge the actual foreground against the actual rendered background; distinguish a qualitative legibility observation from a measured accessibility check.
- Give the proposed direction in terms of the observed relationship. Name the existing role or component variant if known. Use exact pixel values, colors, or token names only when the evidence supports them. For rechecks, reproduce the same viewport and state and compare the relevant elements again.
- A visible defect can be confirmed without a completed journey. Label predictions about what users will miss or misinterpret as hypotheses unless independently observed. A preference for a different palette or denser layout is optional unless it solves a documented problem. Consider product constraints and platform conventions when applying a Playbook heuristic.

**Example — emphasis and color roles:** In a settings dialog, “Save changes” and “Reset to defaults” use equally saturated filled blue buttons with matching size and weight. The dialog gives the routine commit and the reset the same visual priority. Keep the filled primary treatment for Save; give Reset the existing lower-emphasis destructive treatment with a text label that conveys the consequence. In the same state, verify that Save is the only filled primary action and Reset remains distinguishable without color.

**Example — proximity:** In the second row of a form, the “End date” label sits closer to the field above than to its own field below. That spacing visually attaches the label to the wrong field. Reduce the label-to-field gap and increase the space between field groups using the form's spacing scale. Verify at the affected width that every label is closer to its own field than to the adjacent group.
