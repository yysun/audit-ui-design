# Visual evidence and repair comparisons

## Save the evidence at each checkpoint

Use the project’s existing review folder, or create the smallest useful review folder in the authorized workspace. Keep a stable view ID across captures of the same screen, state, and viewport. An index in the report is sufficient.

| Checkpoint | Save |
|---|---|
| Before the audit | Save the original first visible viewport for each scoped screen and any known critical states as the baseline. Preserve supplied images or exports when they are the baseline. |
| After the audit | Save the exact set that supports the final verdict. Keep the baseline and add any scrolled, responsive, expanded, focus, or other state captures obtained during inspection and independent review. Retake disputed or changed views when needed. A read-only audit can reference the same original file at both checkpoints when the view is unchanged. If a fresh closing set is requested, recapture the same conditions and label the unchanged version. |
| After fixes | Recapture every affected screen, region, and meaningful state needed to verify the fixes. Pair these with the saved baseline or the corresponding unmodified capture from audit close. Keep the earlier evidence when adding another repair round. |

Keep the original files at their captured dimensions. Prefer lossless screenshots when supported. Save crops and annotated images as separate derivatives. Keep filenames or stable links usable across sessions. A folder per stage such as baseline, audit, and after is sufficient. Reuse the same capture in multiple findings when it supports each of them. Use approved fixtures or redact sensitive content consistently for delivery. Respect restrictions on storing or sharing the originals.

For each view, record the screen and state, viewport and image dimensions, device or scale when relevant, version or date, and any known inputs, scroll anchor, and focus condition that affect the comparison. Link to the exact source file from its finding or check. If a required state is inaccessible or the pre-fix capture is missing, label the gap. Recover the actual old version in a permitted environment when feasible and identify it as a historical recapture.

## Match comparisons before drawing conclusions

- Match the viewport, theme, scale, data and action state, scroll position or semantic anchor, and focus or hover condition as closely as the interface permits. Capture after animations settle. Clear transient focus and hover with normal interaction for ordinary screenshots. Capture intentional keyboard, hover, or disabled states separately with explicit labels. Check the visible controls and their labels in both originals.
- Preserve the whole view for context. For a subtle change, include the same region as an enlarged pair. Use equal magnification and align comparable anchors. If content shifted, use the closest equivalent region and identify the anchor and what moved. Explain any unavoidable mismatch and restrict the conclusion to what the comparison supports.
- If the intended change affects the state itself, such as selected styling, capture the same user action and progression on both versions. For an enabled/disabled check, compare the corresponding enabled states and the corresponding disabled states across versions. Show the two states together at the same scale when explaining their relative prominence.
- Show measured gaps, alignment, dimensions, or contrast values when available. State how they were obtained and distinguish measurements from visual estimates. Use directly observed behavior or test evidence for keyboard operation, hit targets, or task outcomes.

## Record the audit in Markdown

Use the Markdown report as the source for agent handoffs. For each finding, record the applicable rule, the observation, the verification outcome, and any measured change or evidence limit. Link directly to the original images with relative paths when possible. Include both versions for a verified fix. Keep the screenshot index and links to behavior test evidence in the same report.

## Present the repair results in PDF

Deliver one PDF comparison after implemented or rechecked visual repairs. Use the project’s review destination and retain earlier comparisons when updating an existing report.

- Begin with a short finding index. Each comparison shows what changed, why it mattered, and the verification result. Identify the screen, state and viewport, then show labeled Before and After views at the same scale. Group repeated fixes where useful and keep links to every affected screen or state.
- Title each comparison by the specific problem it addresses. Give each pair a caption that names the rule in plain language, points to the specific elements, and states the observable difference. Name or link the source when helpful. If you use codes, explain each one in a key at the end of the PDF. For small spacing or alignment changes, show a magnified inset or matching crops alongside the full context. Add a minimal marker or guide only when it helps locate the change.
- Size both images in a pair identically and keep enough resolution for zooming. Keep the labels, captions, and paired details on the same page. Use magnified crops for differences that would be hard to see in whole-screen thumbnails. Make the comparison pages easy to find via headings, an index, or bookmarks. Check that captions and enlarged details are readable on a phone-width preview when mobile is part of the handoff.
- When evidence remains incomplete, show the available version and state what is missing. Use the same outcome labels as the audit report, such as Resolved, Partially resolved, Unresolved, or Regressed.

Example caption. **Align related elements to a shared edge.** Compare the heading and the first field in each settings section. In the revised capture, each heading and field starts on the same left edge, giving the two sections a consistent alignment.

## Verify the delivered artifact

Verify that the Markdown links resolve to the original files. If there is a PDF, render it and inspect it at reading size and at enlargement. Check that the before and after labels and states are correct, images are proportional and paired at equal scale, and the smallest claimed change is discernible in its detail view. Confirm that each visual change has a comparison or a clearly named evidence gap. Link behavior-only changes to the retest or recorded outcome. Keep the report and originals accessible even when the comparison is shared separately.
