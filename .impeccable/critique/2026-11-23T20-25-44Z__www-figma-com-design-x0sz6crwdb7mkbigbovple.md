---
target: Reader monochrome Figma redesign
total_score: 32
max_score: 40
na_heuristics:
p0_count: 0
p1_count: 0
target_identity: 'url:https://www.figma.com/design/X0Sz6cRwDB7mKBIGboVplE'
timestamp: 2026-11-23T20-25-44Z
slug: www-figma-com-design-x0sz6crwdb7mkbigbovple
---

# Reader for Hacker News — monochrome Figma critique

Method: design review only (detector not applicable, native platform). Target: Figma X0Sz6cRwDB7mKBIGboVplE after the user's black, white, and gray direction. Reviewed phone feed, comments, Settings, app icon, iPad split view, and the Light/Dark/Gray variables. Android runtime was not part of this Figma assessment.

## Verdict

Reader now has a coherent independent identity: original folded-page mark, black header, white reading surfaces, silver selected state, and true achromatic variables. It does not borrow the sports logo or HN/YC visual identity.

## Nielsen heuristics (design evidence only)

| Heuristic               | Score / 4 | Evidence                                                               |
| ----------------------- | --------: | ---------------------------------------------------------------------- |
| System status           |         3 | Selected feed and read-filter states are clear.                        |
| Match to the real world |         3 | Familiar feed, story, comment, and Settings structure.                 |
| User control            |         3 | Back, feed, filter, theme, and account controls are visible.           |
| Consistency             |         4 | All five Figma pages and three color modes use neutral RGB values.     |
| Error prevention        |         3 | Clear Cache is bold and paired with a confirmation flow in code.       |
| Recognition             |         3 | Labels and section headings communicate actions.                       |
| Flexibility             |         3 | Phone and iPad have distinct layouts; reader themes persist.           |
| Minimal design          |         4 | Stories lead, and the icon is simple and legible.                      |
| Error recovery          |         3 | Error and loading components exist; interaction was not measured here. |
| Help                    |         3 | Settings states independent-app disclosure near the top.               |

Total: 32/40. This score is a judgment of Figma screens, not measured runtime usability.

## Strengths

- Black, white, and silver are used without residual chromatic fills or strokes.
- Selected tabs use dark labels on silver for strong contrast.
- iPad retains a useful master/detail layout instead of stretching the phone screen.

## Remaining observation

The iPad sidebar compresses long story titles and metadata. The hierarchy still prioritizes title and source. Check it again with real content during Android and final store-build validation.

## Persona and journey

A daily reader can scan, filter, and enter comments quickly. A reader looking for account identity sees the independence disclosure before account and theme settings. Gray-only destructive rows rely on the trash icon, bold text, and confirmation instead of a warning color.

Questions skipped: the user supplied the final palette and the remaining Android check is an environment/release gate, not a design preference.
