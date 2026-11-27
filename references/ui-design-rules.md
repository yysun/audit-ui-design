# UI/UX Playbook audit checks

Primary source: UXPeak, *The UI/UX Playbook: Learn tips, tricks and principles to design beautiful UI designs*. Use the user's attached handbook or the existing workspace copy, `The+UI_UX+Playbook+-+Learn+tips+and+tricks+to+design+beautiful+UI+designs.pdf`. This edition has 144 PDF pages. Locations in this catalog use **printed pages**. Add one to locate the corresponding physical PDF page. The cover and contents orient the reader; pp. 2–5 frame UI and UX, p. 109 introduces the bonus chapter, and pp. 142–143 offer next steps for learning. These framing pages do not add standalone checks.

This catalog covers the design and interaction guidance across pp. 6–141. Use these IDs to select checks by component, state, and screen. Check every relevant rule independently. Use the page ranges to look up the source material. In the delivered audit, state the applicable rule in plain language and place any used rule code in the closing identifier key. Consult the original pages, including the visual comparison, when an example, exception, or threshold drives a finding. The source PDF controls over this index. If the handbook is unavailable, use the catalog and disclose that the original pages were not inspected.

Treat prescriptions as the book's defaults or examples unless a product requirement or applicable standard makes them mandatory. Note when a platform, writing direction, accessibility need, or product convention justifies a departure. Reserve compliance claims for separate standards verification.

## Find relevant checks

- [Layout and alignment](#alignment-contrast-simplicity-and-whitespace) and [composition and consistency](#layout-balance-and-consistency)
- [Hierarchy, grouping, and clarity](#visual-hierarchy-proximity-and-clarity)
- [Typography](#typography), [color](#color), and [component cues](#visual-cues-depth-and-texture)
- [Interaction cost](#interaction-cost) and [specific UI patterns](#bonus-component-patterns)

Select the sections your scoped components and states call for. Use the full index to identify coverage for broad reviews.

## Visual hierarchy, proximity, and clarity

| ID | Printed pp. | Verify in the artifact |
|---|---|---|
| VH01 | 6–7 | Rank primary, secondary, and destructive actions by task importance. Compare size, weight, fill, contrast, and placement. Different button hues do not create hierarchy when the buttons have equally strong treatments. |
| VH02 | 8 | Compare the size and prominence of thumbnails, decorations, and metadata with the name, price, quantity, or other decision-critical information they support. An image that leads on a discovery screen may be secondary in a cart. |
| VH03 | 9 | Rank the information before judging its style. In a scorecard, compare each metric value to its label and supporting detail; the role users came to read should lead. |
| VH04 | 10 | Compare heading and body tones and the accent of the key action with nearby text and controls. Check for reversed hierarchy, such as a muted title over darker body copy. |
| VH05 | 11 | Check whether important values or sections disappear into an undifferentiated sequence of label/value rows. Compare font size, weight, color and informative icons as separate emphasis cues. |
| PX01 | 12 | Compare label-to-own-field and label-to-neighbor gaps, and within-group vs. between-group gaps. The book contrasts equal 28 px gaps with a 12 px label-to-field and 32 px intergroup example; test the relationship, not those exact values. |
| CL01 | 13 | Check that simplification leaves enough context to identify the screen, object, state, and next step. |
| CL02 | 14 | Compare task-relevant choices and copy with extra controls or options that obscure the decision. |
| CL03 | 15 | Compare labels, selection direction, and observable behavior. In a removal UI, check whether selecting actually marks items for deletion or implies the opposite. |

## Alignment, contrast, simplicity, and whitespace

| ID | Printed pp. | Verify in the artifact |
|---|---|---|
| AL01 | 16–17 | Identify the intended shared axes for text, images, and controls. Check both mismatched axes and elements aligned to the wrong visual reference. |
| AL02 | 17 | Compare stable leading edges for paragraphs and lists, right-aligned comparable numbers or prices, and selective centering for short titles or calls to action. Respect the writing direction. |
| AL03 | 18–19 | Test consistent alignment between identical components and across content lengths. When implementation is inspectable, look for a shared grid or auto layout versus manually positioned drift. |
| CT01 | 20–21 | Inspect contrast separately for legibility, visual priority, and affordance. Compare hue, weight or type style, size, outline, and depth against the surrounding surface. |
| CT02 | 21 | Check text over multiple images and crops, including lighter or busy areas. Where legibility falls apart, inspect whether a tone-matched overlay or blur can preserve text visibility. |
| SI01 | 22–23 | Check that only information useful at this moment competes for space. On cart-like screens, compare decision details with oversized images, social-proof noise, and policy copy; keep necessary context. |
| WS01 | 24–25 | Compare sidebar, toolbar, or card padding and intergroup gaps; check whether room to breathe improves reading and grouping without separating related items. Whitespace need not be white. |
| WS02 | 26 | Compare dense versus generous spacing at the actual viewport. Use the more spacious arrangement as a starting point, then tighten where density serves the task. Avoid both crowding and broken scan paths. |
| WS03 | 27–28 | Check repeated gaps and sizes against a consistent scale and proximity roles. The book illustrates bases of 2, 4, or 6 and warns against one-off values that disrupt rhythm; use the actual design system when known. |

## Layout, balance, and consistency

| ID | Printed pp. | Verify in the artifact |
|---|---|---|
| LY01 | 29–30 | Compare the layout's focal element with what matters to the decision, such as a purposeful image for food discovery. Check row dividers versus a simpler column arrangement for scanability and focus. |
| LY02 | 31 | Trace the visual order of context, details, price and action, independent of style. Check whether information appears before the point where it is needed. |
| LY03 | 32 | For choices that benefit from context, compare bare lists with selectable cards or other layouts that can add meaningful labels and cues. Verify that selected state and comparison remain clear. |
| LY04 | 33–34 | For authoring forms that produce a visible artifact, compare the field order and composition with the final output. Consider mirroring the result when that helps a person predict it. |
| BH01 | 35–36 | Compare the scale and occupied area of images, heading, body, and CTA. Check that individual elements retain their roles without overwhelming the composition. |
| BH02 | 35–36 | Inspect the amount and placement of a dominant hue relative to supporting colors, backgrounds, and actions. Compare the spacing, text sizes, and component proportions as a system. |
| CS01 | 37–39 | Compare shape and corner radius across equivalent cards, buttons, and image masks, including nested elements. Check for intended roles rather than requiring a single radius everywhere. |
| CS02 | 39–40 | Compare primary, secondary, and tertiary treatments across repeated surfaces. Card imagery or category should not arbitrarily recolor buttons with the same role. |
| CS03 | 41–42 | Compare repeated image masks, size, placement, and crop treatment so imagery supports a consistent scan pattern. |
| CS04 | 42–43 | Compare height, text line counts, and bottoms of CTAs across comparable cards in a row. When copy length cannot be fixed, check shared card height and bottom-aligned CTAs without clipping content. |
| CS05 | 44–45 | Compare icon size, detail, stroke weight and filled/outlined styles within the same role. A custom or open set is fine; mixing styles should communicate something deliberate. |

## Visual cues, depth, and texture

| ID | Printed pp. | Verify in the artifact |
|---|---|---|
| VC01 | 46 | Check whether the artwork or icon helps identify the concept or action faster. Compare the visual with the adjacent content and check for distraction or ambiguity. |
| VC02 | 47–48 | Compare initials, avatars and logos as cues for sender or entity identity. Prefer an informative picture or logo when available; check whether the cue identifies the entity rather than merely decorating the list. |
| DT01 | 49–50 | Check if a dropdown or overlay reads as a distinct plane above the page. Compare its treatment to ordinary in-page surfaces. |
| DT02 | 51 | Compare shadow harshness and spread at actual size; sharp or heavy shadows should not make low-elevation cards dominate. |
| DT03 | 52–53 | Inspect the shadow color against its surrounding background. Compare neutral and background-tinted treatments for color clash, especially on saturated or pastel surfaces. |
| DT04 | 54–55 | Compare elevation roles across buttons/cards/thumbs, modals, dropdowns, and alerts. The book illustrates soft, medium, and strong variants; verify the hierarchy and repeatability of the actual system. |
| DT05 | 55–57 | Check whether a subtle surface background or thin outline makes cards and regions distinguishable on a dashboard or similarly dense page. |
| DT06 | 58–60 | Compare layer boundaries, dividers and backgrounds: remove redundant borders where space/color already separate sections; check that retained borders do their job without overpowering content. |
| DT07 | 61 | Judge prominent outlines on their intent, visual softness, proportions, and fit with the rest of the UI. A thick border can pass when it reinforces focus and stays balanced. |
| DT08 | 62–64 | For glass effects, check whether transparency and blur create useful separation and suit the brand. Compare text/controls against the actual lightest or busiest backdrop; sacrifice the effect if it loses readability. |

## Color

| ID | Printed pp. | Verify in the artifact |
|---|---|---|
| CO01 | 65–66 | Map where the main accent is used across actions, links, decoration and content. Compare strong accents to the intended focal action. Both overuse of one accent and excessive unrelated colors can weaken meaning. |
| CO02 | 66–68 | Compare canvas and foreground: neutral surfaces often let content and accents lead, while colored headers, splash screens, or dedicated sections can work when foreground contrast and focus hold. |
| CO03 | 68–69 | Compare light and dark treatments where available. Check foreground legibility, layers, status colors, user preference and brand fit; do not guess an unavailable theme or mandate one for every artifact. |
| CO04 | 69 | Check that error, warning, success, and other color-coded states convey meaning via a visible label, icon, pattern or equivalent cue as well as hue. |
| CO05 | 70 | Compare semantic colors across screens and with expected conventions, such as red for error and green for success. Adapt tones to fit the palette without assigning contradictory roles. |

## Typography

| ID | Printed pp. | Verify in the artifact |
|---|---|---|
| TY01 | 71–73, 96 | Check the typeface against the brand, purpose, and text role. The book illustrates serif, script, and sans-serif choices for different tones and favors legible sans-serif body text as a default; judge the rendered glyphs before judging style. |
| TY02 | 74 | If family and licensing evidence are in scope, verify that the font license fits its use. Treat unavailable licensing evidence as unknown, not a visual failure. |
| TY03 | 74–75, 95–96 | Count deliberate type families, distinguishing weights and fallback scripts. The book favors one versatile family or one complementary heading/body pair. Check whether the pair clarifies roles and holds together visually. |
| TY04 | 75–79 | Check the measure of actual body copy at the scoped widths. The book suggests about 45–75 characters on desktop and 30–40 on mobile; account for script, content and typeface. Compare wide and constrained line lengths and the resulting line-return path. |
| TY05 | 80–81, 96 | Compare paragraph length, spacing between paragraphs, and informative subheadings. Check that heading weight/size supports navigation through longer copy. |
| TY06 | 82, 85, 95–96 | Compare heading and body tones; avoid treating both identically when tone is needed for hierarchy. The book suggests softer tones instead of pure black/white for both roles, but avoid faint text and preserve readable contrast. |
| TY07 | 83–84, 86, 95–96 | Compare heading and body weight; lighter headings can work if size or color supplies enough differentiation. Check fine strokes on small screens and less favorable backgrounds; thin styling should not erase letterforms. |
| TY08 | 87–89, 95–96 | Compare title, body, and metadata sizes at actual scale. The book uses about 16 px as a body starting point, warns below 12 px for body in p. 89 and below 10 px more generally in p. 95; use device, typeface and legibility to interpret these cues. |
| TY09 | 90 | For ordinary 16 px body copy the book suggests roughly 1.5–1.6× line height; compare cramped and overly disconnected lines (rough cautions below 1.2× and above 2×). Inspect rendered multiple lines. |
| TY10 | 91, 95–96 | Compare tighter heading leading with more generous paragraph leading. The book illustrates about 1.3× at a 36 px heading; test wrapped headings for crowding and separation. |
| TY11 | 92, 94–96 | Check text against the actual adjacent background; pp. 92 and 96 use 4.5:1 for most text and cite WCAG AA. Treat this as the book's starting point, measure when asserting a ratio, and do not infer compliance from a screenshot. |
| TY12 | 93, 96 | Check a stable leading edge for paragraphs and lists; limit centered or trailing alignment to cases whose length, writing direction, or role supports it. |
| TY13 | 94–96 | Assess the combined effect of color, size, weight, family, and line height on a real card or reading surface. A passing heading or body check alone does not establish a readable composition. |

## Interaction cost

| ID | Printed pp. | Verify in the artifact |
|---|---|---|
| IC01 | 97–98 | Record cognitive, physical, and time cost: reading, searching, interpreting, recalling, scrolling, clicking/tapping, typing, and waiting. Check the cost mechanism, not just click count. |
| IC02 | 99 | Check whether related controls are close and adequately sized for their input mode (Fitts's Law). |
| IC03 | 100 | Reduce the number or complexity of simultaneous choices where decision quality is preserved. Check whether recommended/popular shortcuts have a legitimate basis. |
| IC04 | 100–101 | Check whether dense information is chunked into meaningful groups with recognizable headings. Use working memory as a rationale, not a fixed item limit. |
| IC05 | 102 | Compare banners, pop-ups and animation with the task area; check whether they interrupt reading or action. |
| IC06 | 103 | Check familiar symbols/phrasing, visible options and current state, and predictable layout to reduce recall across views. |
| IC07 | 104 | Check whether steps can be removed or combined without changing the intended outcome. |
| IC08 | 105 | Check recurring work separately: consider bulk actions, reusable inputs, or automation where people repeatedly perform the same action. |
| IC09 | 106–107 | Check visible versus hidden choices, e.g. color samples in context, and nearby quantity controls with stepper/direct entry as appropriate. Ensure the primary action sits near the controls that determine its outcome. |
| IC10 | 108 | Check shortcuts such as one-click reorder only where stored information and intent make them appropriate. Preserve necessary review, clarity, and control. |

## Bonus component patterns

| ID | Printed pp. | Verify in the artifact |
|---|---|---|
| BP01 | 110–112 | Compare a gateway banner with directly showing a curated useful sample or list, including an appropriate way to explore more. |
| BP02 | 113, 115 | Match field size and treatment to expected data; compare compact CVC, expiry, and ZIP fields with generic full-width fields. |
| BP03 | 113–114 | For fixed-length verification codes, check whether slots or another visible pattern communicate the number of digits and make individual characters readable. Assess paste, keyboard and screen-reader behavior separately when relevant. |
| BP04 | 116–117 | Compare duplicate password entry with a single field and clear reveal/hide affordance. Check whether a person can verify what they entered without repeating it. |
| BP05 | 118 | Check that password requirements and their validation are visible during entry so a person can correct the problem before submitting. |
| BP06 | 119–120 | Check that the destructive action uses a specific label and recognizable destructive treatment, rather than a positive color or ambiguous confirmation. |
| BP07 | 120 | Check that a clear Cancel action provides an obvious safe exit from the confirmation. |
| BP08 | 120–121 | Check button order. The book illustrates Cancel left/Delete right for LTR; follow platform/locale conventions where they differ. |
| BP09 | 122–123 | Break long product copy into meaningful groups. Check whether visual cues such as ticks or stars help people scan the content instead of adding noise. |
| BP10 | 124 | If width supports it, compare a two-column feature layout with a single block. Check side-by-side scanability, visual balance, and reading order. |
| BP11 | 125–126 | Consider decision-support evidence the brief omits (such as benefits, testimonials, or a side-by-side comparison). Tie suggestions to a user question or information gap; keep unrelated material out, and label speculative additions as opportunities. |
| BP12 | 127–128 | Check that signup, booking or checkout keeps attention on completion. A relevant brand image can stay if it has no competing CTA or message and does not displace the task. |
| BP13 | 129–130 | At large widths, compare full-width stretched inputs and buttons against a focused form column with intentional surrounding space. Preserve the space required by the content. |
| BP14 | 131–132 | For overlapping images, check depth, crop, color harmony, and clear separation. The example uses a background-colored outline between overlapping elements; see whether boundaries stay distinct. |
| BP15 | 133–135 | Check whether commonly used mobile controls and CTAs sit within likely one-hand reach and remain visible with the actual viewport, content and states. |
| BP16 | 135–136 | Check whether an empty state explains the condition or benefit, offers a relevant next action, and uses examples, tips or illustration only when they help someone get started. |
| BP17 | 137 | Check that an error names what went wrong, gives an actionable recovery path, and uses a visual style coherent with the rest of the interface. |
| BP18 | 138–139 | Check that a 404 offers useful destinations or suggestions. Brand illustration, copy or interaction can help if recovery remains the focal point. |
| BP19 | 140–141 | Check whether dropdown icons communicate the destination alongside its label. Group related options under meaningful categories. |
| BP20 | 141 | Check that dropdown imagery is reserved for items that merit extra context or emphasis; avoid filling every row with a competing image. |
