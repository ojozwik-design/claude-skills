# Component Audit - Shell DS

Audit a single Figma component from the Shell Design System file for token/style compliance.

**Requires:** Claude Code + Figma Console MCP (with Desktop Bridge plugin running in Figma Desktop)

**Outputs:**
1. Sticky note in Figma next to the component (only if issues found)
2. MD report saved to `tasks/audit-results/{PageName}/{ComponentName}.md` with clickable Figma links
3. Optional auto-fix with plan approval

## Input

The user provides `$ARGUMENTS` - a Figma node ID (e.g. `20773-14833`), a Figma URL containing a node-id parameter, or empty (uses current selection).

Extract the node ID. If it's from a URL, convert `node-id=X-Y` to `X:Y` format.

## Shell DS Reference

### DS file
- **File key:** `s28T2nsrQLjMBp4H4udMJ3`
- **Figma link pattern:** `https://www.figma.com/design/s28T2nsrQLjMBp4H4udMJ3/?node-id={X-Y}`

### Variable collections (for classifying tokens)

| Collection | ID | Purpose |
|---|---|---|
| Semantic | `VariableCollectionId:13:4158` | Active design tokens - the only correct ones for components |
| Palette | `VariableCollectionId:15:3093` | Primitive colors - should NOT be used directly |
| Transparent | `VariableCollectionId:15:3278` | Transparent variants - flag as warning |
| Typography base | `VariableCollectionId:20:4115` | Font sizes - OK |
| Spacing | `VariableCollectionId:19654:3092` | Spacing values - OK |
| Radius | `VariableCollectionId:19654:3104` | Corner radius values - OK |
| Texts | `VariableCollectionId:21180:776` | Text content variables - OK |

### Token usage rules (what goes where)

**Fills:**
- TEXT nodes -> `foreground/*`, `feedback/on-*`, `decorative/on-*`, `ev/foreground`
- FRAME/RECTANGLE/INSTANCE (backgrounds) -> `background/*`, `feedback/*-light`, `feedback/*` base, `decorative/*-light`, `decorative/*` base, `ev/light`, `ev/primary`, `ev/strong`
- VECTOR/icons -> `foreground/*`, `feedback/*` (base + on-*), `decorative/*` (base + on-*), `ev/foreground`, `ev/primary`

**Strokes:** `border/*`, `ev/border` only

**Red flags:** TEXT with `background/*`, FRAME fill with `foreground/*`, stroke with `foreground/*` or `background/*`

### Suggested fix mappings

For primitives and foreign tokens, suggest the semantic equivalent:
- forest/* -> decorative/forest*, feedback/success*
- sunset/* -> feedback/error*
- sunrise/* -> feedback/warning*
- night/* -> feedback/info*
- ocean/* -> ev/*
- berry/* -> decorative/berry*
- violet/* -> decorative/violet*
- seaweed/* -> decorative/seaweed*
- earth/* -> decorative/earth*
- grey/900 (#292929) -> foreground/strong
- grey/50 (#F5F5F5) -> background/light
- grey/100 (#E0E0E0) -> border/subtle or background/subtle
- Text/On Foundation/Strong -> foreground/strong
- Text/On Foundation/Subtle -> foreground/subtle
- Text/On Foundation/Negative -> feedback/error or foreground/brand-red
- Foreground/On Selected -> foreground/on-selected
- Foreground/On Brand -> foreground/on-brand
- Background/Foundation -> background/foundation
- Background/Light -> background/light
- Background/Brand -> background/brand
- Border/On Foundation/Subtle -> border/subtle
- Monochrome/White/Default -> foreground/on-selected
- Monochrome/Black/Default -> foreground/strong
- Text/On Brand/On Background -> foreground/on-brand
- Text/On Brand/On Foreground -> foreground/on-dark
- Text/On Sentiment/On Background -> foreground/on-selected or foreground/on-dark
- Grey/Solid/50 -> background/light
- Grey/Solid/100 -> border/subtle or background/subtle
- Grey/Solid/300 -> foreground/inactive
- Grey/Solid/600 -> foreground/subtle
- Red/Default -> background/brand-red or feedback/error
- Yellow/Default -> background/brand or foreground/brand
- Forest/Default -> decorative/forest or feedback/success
- Ocean/Default -> ev/primary
- Surface -> background/foundation
- Primary -> foreground/brand or background/brand

## Figma API Patterns (critical for auto-fix)

These patterns are needed when the skill creates the sticky note or performs auto-fixes:

- **Fill variable binding:** Cannot assign `boundVariables` directly. Clone fills first:
  ```js
  const fills = JSON.parse(JSON.stringify(node.fills));
  fills[0].boundVariables = { color: { type: 'VARIABLE_ALIAS', id: variableId } };
  node.fills = fills;
  ```
- **Stroke variable binding:** Same pattern but with `node.strokes`.
- **Load fonts before text edits:** `await figma.loadFontAsync({ family, style })` before `.characters`
- **Text node creation order:** Set `fontName` BEFORE `.characters`
- **Node access:** Use `getNodeByIdAsync` not `getNodeById` - sync fails with dynamic-page access
- **resize() overrides sizing:** `resize()` resets `layoutSizingHorizontal` to FIXED. Set sizing AFTER resize.
- **layoutSizingHorizontal = 'FILL':** Set AFTER `appendChild`, not before
- **Master-only rule for auto-fix:** Only modify main components (masters), never instances. Use `getMainComponentAsync()` to verify.
- **Nested components:** If an instance inside a component has wrong colors, fix the master of that inner component, not the instance.

## Step 1: Get component info

Use `figma_execute` to:
1. Load the node by ID (`figma.getNodeByIdAsync`)
2. Verify it's a COMPONENT or COMPONENT_SET. If it's an INSTANCE, warn the user and trace to the main component instead.
3. Collect basic info: name, type, page name

## Step 2: Deep scan

Use `figma_execute` to run a comprehensive scan of the component and ALL its descendants. For each node in the tree, check fills and strokes.

### Scan script structure

The scan script should:
1. Get the target node
2. Use `findAll(() => true)` to get all descendants
3. For each node, inspect `fills` and `strokes` arrays
4. For each paint, check `boundVariables.color`
5. Categorize each paint into one of:

**Categories:**

| Category | Detection | Severity |
|----------|-----------|----------|
| `ok_semantic` | Variable from Semantic collection (`VariableCollectionId:13:4158`) | OK |
| `ok_spacing` | Variable from Spacing/Radius/Typography collections | OK |
| `deprecated` | Variable name starts with `_deprecated/` | ERROR |
| `primitive` | Variable from Palette collection (`VariableCollectionId:15:3093`) | ERROR |
| `transparent` | Variable from Transparent collection (`VariableCollectionId:15:3278`) | WARN |
| `foreign` | Variable from any other collection (not local) | ERROR |
| `raw_hex` | No `boundVariables.color` at all (solid paint without variable) | ERROR |
| `ok_image` | Paint type is IMAGE or GRADIENT - skip | OK |

**Additional checks per node:**
- If node type is TEXT: check if `textStyleId` is set. If empty string or missing - flag as `missing_text_style`. If style name contains `_Old/` - flag as `old_text_style`.
- Semantic correctness (token used in wrong context):
  - `foreground/*` token on a FRAME/COMPONENT/INSTANCE/RECTANGLE fill -> `wrong_context` (should be background/*)
  - `background/*` token on a TEXT fill -> `wrong_context` (should be foreground/*)
  - `background/*` token as stroke -> `wrong_context` (should be border/*)
  - `foreground/*` token as stroke -> `wrong_context` (should be border/*)

### Known skip patterns (false positives)

Do NOT flag the following:
- **Shell pecten/logo vectors**: nodes whose ancestor chain includes a node named containing "pecten", "logo", "Shell-logo", or "shell-cafe" - raw hex #DD1D21, #FFC600 are expected
- **Shell logo placeholder pattern**: Ellipse nodes with #D9D9D9 fill or #FFC600 at opacity 0.25 - these are the logo placeholder ring
- **Country flags**: Vector nodes inside a node named containing "flag" with raw hex colors
- **iOS status bar elements**: nodes inside a node named "statusBar", "Status Bar", "battery", "signal", "wifi", "clock" (iOS system)
- **Invisible/hidden nodes**: nodes where `visible === false`

### Script output format

Return a JSON object with ALL issues. Each issue must include the node's ID so we can generate Figma links in the report.

```json
{
  "component": "ComponentName",
  "nodeId": "X:Y",
  "page": "PageName",
  "totalNodes": 123,
  "totalPaints": 456,
  "summary": {
    "ok": 300,
    "deprecated": 2,
    "primitive": 5,
    "transparent": 3,
    "foreign": 10,
    "raw_hex": 20,
    "wrong_context": 1,
    "missing_text_style": 4,
    "old_text_style": 0,
    "skipped": 15
  },
  "issues": [
    {
      "type": "primitive",
      "node": "nodeName",
      "nodeId": "X:Y",
      "nodeType": "RECTANGLE",
      "property": "fill",
      "value": "forest/600",
      "hex": "#006F45",
      "detail": null
    }
  ]
}
```

IMPORTANT: The figma_execute result has a size limit. To manage payload size:
- Keep each issue object compact (short keys, no extra fields)
- If the component is very large (500+ nodes), split the scan into two figma_execute calls (first half / second half of descendants)
- Every issue MUST include `nodeId` - this is needed to generate clickable Figma links in the MD report
- Do NOT group/deduplicate in the scan script - grouping happens in Step 3

## Step 3: Group and describe issues

Before creating outputs, group the raw scan issues into **semantic problem groups**. Each group represents one logical problem a designer can understand and act on.

### Grouping rules

1. **Group by what's wrong, not by technical type.** Multiple issues that share the same root cause become one group. For example: `foreground/on-selected` used as fill on 10 component variants AND their Content-Container frames = one group "Background uses wrong token".
2. **Give each group a human-readable title** in Polish that describes the problem without jargon. Bad: "16x wrong_context: foreground/on-selected". Good: "Tlo karty uzywa tokenu tekstowego".
3. **Write a description** explaining WHY it's wrong - what the token is meant for, why it shouldn't be used this way, and what the visual impact of fixing it would be (e.g. "Wizualnie bez zmiany - ten sam kolor" or "Drobna zmiana odcienia").
4. **List affected layers** by name so the designer can find them in Figma.
5. **Provide a clear fix** - what to change to what.
6. **Mark team decisions** - if the fix is ambiguous (multiple possible targets, or context-dependent), note "wymaga potwierdzenia zespolu".

### Risk assessment per group

- **low**: Same hex value, different collection/name (1:1 rebind, no visual change)
- **medium**: Different hex but semantically correct (minor visual change)
- **high**: Ambiguous mapping or needs designer decision - NOT auto-fixable

## Step 4: Save report to disk

Create the report file at `tasks/audit-results/{PageName}/{ComponentName}.md`.

- Create the directory structure if it doesn't exist
- If the file already exists, overwrite it (re-audit)

### Report file format

```markdown
# Audit: {ComponentName}

**Date:** {YYYY-MM-DD}
**Page:** {PageName}
**Node ID:** {X:Y}
**Figma link:** https://www.figma.com/design/s28T2nsrQLjMBp4H4udMJ3/?node-id={X-Y}
**Nodes:** {totalNodes} | **Paints:** {totalPaints}

## Summary

| Category | Count | Status |
|----------|-------|--------|
| Semantic (OK) | {ok} | ok |
| Deprecated | {deprecated} | {error/ok} |
| Primitive | {primitive} | {error/ok} |
| Transparent | {transparent} | {warn/ok} |
| Foreign | {foreign} | {error/ok} |
| Raw hex | {raw_hex} | {error/ok} |
| Wrong context | {wrong_context} | {error/ok} |
| Missing text style | {missing_text_style} | {error/ok} |
| Old text style | {old_text_style} | {error/ok} |
| Skipped | {skipped} | - |

**Verdict:** {Clean / Minor fixes needed / Significant work needed}

## Znalezione problemy

### #{N} {Human-readable title}

{Description explaining why this is wrong, in plain Polish}

**Warstwy:**
- [{layerName}](https://www.figma.com/design/s28T2nsrQLjMBp4H4udMJ3/?node-id={X-Y}) ({property})
- [{layerName2}](https://www.figma.com/design/s28T2nsrQLjMBp4H4udMJ3/?node-id={X-Y}) ({property})

**Fix:** {what to change to what}
**Ryzyko:** {low/medium/high} - {explanation}

{Repeat for each problem group}

## Fix Plan

| # | Tytul | Obecny | Docelowy | Ryzyko |
|---|-------|--------|----------|--------|
| 1 | Tlo karty | foreground/on-selected | background/foundation | low |
| 2 | Obramowanie karty | background/light | border/subtle | medium |
| ... | | | | |

Issues marked **high** are listed but NOT included in auto-fix. They require designer decision.
```

## Step 5: Place sticky note in Figma (only if issues found)

**If there are 0 errors and 0 warnings - skip this step entirely.** No sticky note for clean components.

If there ARE issues, use `figma_execute` to create a structured, well-formatted audit note next to the component.

### Note structure

The note is a Figma FRAME with auto-layout containing nested frames:

```
_audit: {ComponentName}  (main frame, 420px wide, white bg, rounded 12, shadow)
  |
  +-- HEADER (red banner #F23B2C, padding 20/16/24/24)
  |     Title: component name (Inter Bold 18, white)
  |     Subtitle: page | date | nodes | paints (Inter Regular 11, light red)
  |
  +-- STATS ROW (light red bg #FFF2F2, horizontal layout)
  |     4 stat boxes: ERRORS (red), WARNINGS (amber), OK (green), SKIP (grey)
  |     Each: number (Inter Bold 22) + label (Inter Semi Bold 9, letter-spacing 10%)
  |
  +-- DIVIDER (1px, #E8E8E8)
  |
  +-- ISSUES SECTION (padding 20/0/24/24, gap 12)
  |     Section title: "ZNALEZIONE PROBLEMY" (Inter Semi Bold 10, grey, letter-spacing 12%)
  |     |
  |     +-- Issue Card 1 (grey bg #F7F7F7, rounded 8, padding 14/14/16/16, gap 8)
  |     |     Number+Title: "#1  Human-readable title" (Inter Semi Bold 12, number in red bold)
  |     |     Description: plain text explaining the problem (Inter Regular 11, dark grey #555)
  |     |     Layers: affected layer names (Inter Regular 10, grey #808080)
  |     |     Fix: suggested fix (Inter Semi Bold 11, green #1F8A4C)
  |     |
  |     +-- Issue Card 2 ...
  |     +-- ...
  |
  +-- DIVIDER (1px, #E8E8E8)
  |
  +-- FOOTER (padding 16/0/24/24)
        Verdict: "VERDICT: ..." (Inter Bold 12, red/green depending on result)
        Link: "Pelny raport..." (Inter Regular 10, grey)
```

### Colors by verdict

- **Errors present**: Header #F23B2C (red), stats bg #FFF2F2, verdict text red
- **Warnings only**: Header #F59E0B (amber), stats bg #FFFBEB, verdict text amber
- **Clean (0 issues)**: No note created

### Important implementation notes

- Load fonts first: Inter Regular, Semi Bold, Bold
- Set `layoutSizingHorizontal = 'FILL'` on child nodes AFTER `appendChild` (not before)
- For `setRangeFontName` / `setRangeFills`: use character index ranges to style parts of a single text node (e.g. bold red number, then semi-bold dark title)
- Drop shadow on main frame: `{ type: 'DROP_SHADOW', color: { r:0, g:0, b:0, a:0.06 }, offset: { x:0, y:2 }, radius: 8, spread: 0, visible: true, blendMode: 'NORMAL' }`
- Delete any existing `_audit:` frame from parent before creating new one
- Position: x = component.x + component.width + 40, y = component.y

## Step 6: Take screenshot

Use `figma_capture_screenshot` (plugin export, not REST API) on the audit note node (scale 1) to show the user the result. If the note is very tall (1500px+), use scale 0.5.

## Step 7: Summary and auto-fix offer

Tell the user:
- Component name and page
- Total issues found (errors / warnings)
- Verdict: "Clean" / "Minor fixes needed" / "Significant work needed"
- Link to the full report file

Then, if there are fixable issues (low or medium risk in the fix plan), ask:

> "Mam {N} napraw do wykonania ({M} low risk, {K} medium risk). {H} issues wymaga Twojej decyzji (high risk - pominiety w auto-fix). Chcesz zebym wykonal naprawy? Pokazuje plan:"

Show the fix plan table from the report. Wait for the user's approval before executing any fixes.

### Auto-fix execution (only after approval)

If the user approves:
1. Execute fixes one by one via `figma_execute`, grouped by type for efficiency
2. For each fix: rebind the variable using the fill/stroke clone pattern from the API Patterns section above
3. After all fixes: take a screenshot to show before/after
4. Update the report file - mark fixed issues as FIXED and add a "Fixes applied" section with date
5. Update or remove the sticky note (remove if all issues are fixed)

If the user declines or wants to fix manually - that's fine, the report and sticky note are already in place.

---

Task from user: $ARGUMENTS
