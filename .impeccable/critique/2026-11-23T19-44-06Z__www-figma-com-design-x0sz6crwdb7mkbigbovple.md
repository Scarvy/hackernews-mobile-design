---
target: Reader for Hacker News Figma redesign
total_score: 28
max_score: 40
na_heuristics:
p0_count: 0
p1_count: 2
target_identity: 'url:https://www.figma.com/design/X0Sz6cRwDB7mKBIGboVplE'
timestamp: 2026-11-23T19-44-06Z
slug: www-figma-com-design-x0sz6crwdb7mkbigbovple
---

# Reader for Hacker News — native Figma design critique

Method: design review only (detector not applicable, native platform). Target: existing Figma file X0Sz6cRwDB7mKBIGboVplE, primary phone feed, comments, settings, iPad split view, reusable components, and icon.

## Verdict

The deep blue, mint, and folded-page mark establish an independent identity. The information structure is familiar and efficient for reading. The remaining design debt is in inherited color and type details, not the overall direction.

## Nielsen heuristics (design evidence only)

| Heuristic               | Score / 4 | Evidence                                                                                       |
| ----------------------- | --------: | ---------------------------------------------------------------------------------------------- |
| System status           |         3 | Active feed and read-filter states are visible; loading and error states exist in the file.    |
| Match to the real world |         3 | Feed, comments, favorites, and sign-in use familiar reader language.                           |
| User control            |         3 | Back, filter, theme, and read controls are visible.                                            |
| Consistency             |         2 | Before correction, warm surfaces and a purple clock conflicted with the new palette.           |
| Error prevention        |         3 | Clear Cache is separated and marked destructive.                                               |
| Recognition             |         3 | Tab labels and section headings clarify actions.                                               |
| Flexibility             |         3 | Phone and iPad layouts adapt structurally; read filtering helps frequent readers.              |
| Minimal design          |         3 | Story rows prioritize title and source; dense metadata remains a tradeoff.                     |
| Error recovery          |         3 | Error and sign-in screens are present, though interactions were not tested.                    |
| Help                    |         2 | Independence disclosure needed more prominence, and new API transition is not yet user-facing. |

Total: 28/40. These are judgments from Figma screens, not measured runtime usability.

## Strengths

- Original folded-page app mark remains legible at small size and avoids HN/YC brand cues.
- Deep blue header and mint accent form a coherent independent palette.
- iPad uses a story list plus detail pane instead of scaling the phone layout.

## Priority issues and changes

1. **P1 — Selected feed tab contrast.** White label on mint had poor contrast. Bind selected label to deep blue.
2. **P1 — Inherited warm surfaces and purple clock.** Story and settings backgrounds and time icon broke palette consistency. Bind surfaces and clock to semantic colors.
3. **P2 — Independence disclosure.** The Settings note was 11 pt and easy to overlook. Increase to 13 pt, simplify copy, and enlarge the component.

## Cognitive load and emotional journey

The five feed choices and three read-filter choices make the primary task quick, though the feed has dense metadata. The comment screen has a clear reading path. The Settings disclosure reinforces independence at the point a reader looks for account and app identity information.

## Persona red flags

- A reader with low vision may struggle with small metadata and would have struggled with the original selected-tab label.
- A product-team user looking for monitoring still needs a distinct discovery path once that feature is ready; the current reader flow should not imply it already exists.

## Minor observations

- The code implementation should retain the app identifiers while replacing visible branding and bundled icons.
- The pending replacement HN API has no known public contract yet; architecture should isolate it without inventing endpoints.
