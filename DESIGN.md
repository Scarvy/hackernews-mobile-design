---
name: Reader for Hacker News
description: An independent, quiet reading interface in black, white, and gray.
colors:
  black-shell: '#161616'
  silver-selected: '#CCCCCC'
  charcoal-action: '#393939'
  light-background: '#F4F4F4'
  light-surface: '#FFFFFF'
  light-border: '#DBDBDB'
  light-text: '#171717'
  light-secondary: '#5A5A5A'
  light-tertiary: '#767676'
  dark-background: '#121212'
  dark-surface: '#1F1F1F'
  dark-border: '#424242'
  dark-text: '#F6F6F6'
  dark-secondary: '#C5C5C5'
  dark-tertiary: '#A9A9A9'
  dark-shell: '#0D0D0D'
  sepia-background: '#F2E7D0'
  sepia-surface: '#FBF4E4'
  sepia-border: '#D3C1A0'
  sepia-text: '#4A3828'
  sepia-secondary: '#6B5643'
  sepia-tertiary: '#76634E'
  sepia-shell: '#4A3828'
typography:
  label:
    fontFamily: JetBrainsMono-Regular
    fontSize: 12px
    lineHeight: 16px
  meta:
    fontFamily: JetBrainsMono-Regular
    fontSize: 13px
    lineHeight: 18px
  body:
    fontFamily: DMSans
    fontSize: 15px
    lineHeight: 20px
  title:
    fontFamily: DMSans
    fontSize: 16px
    lineHeight: 22px
  headline:
    fontFamily: DMSans
    fontSize: 24px
    lineHeight: 32px
rounded:
  feed-tab: 6px
  settings-section: 12px
spacing:
  small: 8px
  row: 10px
  standard: 16px
  section: 24px
components:
  feed-tab-selected:
    backgroundColor: '{colors.silver-selected}'
    textColor: '{colors.black-shell}'
    typography: '{typography.title}'
    rounded: '{rounded.feed-tab}'
    padding: 6px 0
  story-row:
    backgroundColor: '{colors.light-surface}'
    textColor: '{colors.light-text}'
    padding: 10px 16px
  settings-section:
    backgroundColor: '{colors.light-surface}'
    rounded: '{rounded.settings-section}'
---

# Design System: Reader for Hacker News

## Overview

**Creative North Star: "The Quiet Reading Desk"**

Reader presents Hacker News content through its own compact reading interface. The app uses a dark shell around light or dark reading surfaces, restrained silver selection, and an original story-and-comments skeleton icon. Dense rows, clear hierarchy, and native controls keep attention on stories and discussions.

The shipped design is grounded in the [Reader Figma file](https://www.figma.com/design/X0Sz6cRwDB7mKBIGboVplE), particularly its Foundations and App Icon pages, and in `src/theme/colors.ts` and `src/theme/typography.ts`. The app icon family in `app.json` comes from the Figma story-and-comments skeleton: `icon.png`, Android foreground/background/monochrome images, and `splash-icon.png`. The mark also appears in Settings.

**Key Characteristics:**

- Light, Dark, and Sepia reading modes; the app identity remains monochrome.
- Black navigation shell with silver selected feed tabs.
- DM Sans for reading and controls; JetBrains Mono for compact metadata.
- Native-feeling rows, tabs, filters, and settings sections.

## Colors

The brand uses grayscale contrast rather than a hue accent. Sepia is a reader-selected content theme. Frontmatter values are the normative primitives; the native theme object supplies additional semantic aliases such as `author`, `score`, `headerText`, and `destructive` per mode.

### Primary

- **Black Shell:** navigation headers and the Light-mode feed selector; the launch background uses the same value.
- **Silver Selection:** the active feed tab against the dark selector.
- **Charcoal Action:** selected filter and emphasized metadata in the light palette.

### Reading modes

- **Light:** pale screen background, white reading surface, dark text, and hairline dividers.
- **Dark:** near-black screen, charcoal surface, light text, and mid-gray dividers.
- **Sepia:** parchment screen, warm reading surface, dark brown text, and sand dividers.

**The Independent Identity Rule.** App identity assets stay black, white, and gray. Reading modes may use their own semantic colors without borrowing Hacker News or Y Combinator branding.

**The Native Role Rule.** Read colors through `useTheme().colors` for theme-dependent UI. Static brand colors are limited to the shared `Colors` entries.

## Typography

**Display Font:** DM Sans, with regular through extra-bold weights from its bundled variable font.
**Body Font:** DM Sans. JetBrains Mono remains for ranks, domains, authors, scores, timestamps, and compact section labels.

**Character:** DM Sans keeps story titles and comments open and readable. Monospaced metadata provides a steady scanning rhythm for ranks, domains, authors, scores, and time.

### Hierarchy

- **Headline:** ExtraBold (24px / 32px) where a larger heading is needed; the source scale also includes 28px / 38px.
- **Title:** Bold (16px / 22px) for story rows and navigation titles.
- **Body:** Regular (15px / 20px) for reading text; 16px / 22px is also defined for larger body roles.
- **Meta:** Regular or Bold (13px / 18px) for domain, author, score, time, and section labels.
- **Label:** Regular or Bold (12px / 16px) for compact UI labels.

**The Reading Hierarchy Rule.** Use weight and gray value to separate title from metadata. The Feed caps titles at two lines for scanning; Search rows grow to show complete titles.

## Layout

Compact phone and folded iPhone Duo use a single feed list beneath the header and feed selector. When the content width after horizontal safe-area insets reaches 768pt, the feed becomes a 360pt sidebar beside a flexible story detail panel; the split responds to rotation and fold changes. Native tabs adapt into a vertical rail on the open Duo. Story rows use 16pt horizontal and 10pt vertical padding. Settings sections sit within 16pt screen gutters with 24pt separation. The recurring compact rhythm uses 8pt gaps, with 16pt as the common inset.

## Elevation & Depth

Reading surfaces are mostly flat, separated by tonal contrast and hairline borders. The native iPhone tab bar supplies its own system depth; ordinary story rows, settings sections, and the iPad bottom bar stay flat.

## Shapes

Story rows remain rectangular with hairline dividers; a selected iPad row gains a 3pt charcoal leading rule. Compact feed tabs use 6pt corners. Settings sections use 12pt corners and clip their rows.

## Components

### Feed selector

Five equal tabs sit on the dark shell. The active tab uses silver fill and dark bold text; inactive labels use a lighter gray. Each tab has 6pt vertical padding.

### Read filter

The Feed header centers the current date and places a 24pt menu icon on the left. The native tab label remains Feed. The menu opens a 296pt themed sidebar that slides in from the left over a dimmed feed; on phone it starts below the status bar, and on Duo it leaves the native side rail available. All stories, Unread stories, and Read stories are exclusive 48pt rows, with the active row filled in the theme accent. Choosing one closes the sidebar. The close icon, outside tap, and leftward swipe dismiss it. Clear read history appears below a divider, requires confirmation, and returns the filter to All. Feed rows scroll behind the translucent iPhone tab bar, with enough bottom space to bring the final row fully into view.

### Story row

Each row places a tabular rank before the source favicon and domain, then a bold title, followed by author and score/time metadata; a comment count pill aligns to the trailing edge. Favicons are 16pt and use the source site's own image, which may contain color; app chrome stays within the themed palette. A failed favicon uses a monochrome globe in the same slot. A text-only story has no domain line. Feed rows cap titles at two lines. Search rows expand for the complete title. Read stories soften the title to the secondary text color. Bookmarked stories reveal a small bookmark ribbon. The iPad selected state adds a 3pt leading rule.

### Settings section

Sections use a themed surface, hairline border, 12pt corners, clipped rows, and compact section labels. Rows have 16pt horizontal and 13pt vertical padding. The theme picker offers Light, Dark, Sepia, and System. Existing stored `sepia` preferences remain Sepia.

### Story actions sheet

Long pressing a story opens an Expo native bottom sheet with the same grabber, header, close control, and grouped row treatment as the theme picker. Its rows show icons and only the actions available for that story: Share, Bookmark or Remove Bookmark, Mark as Unread when read, and Upvote or Unvote when signed in. The browser menu uses the same sheet with Open Story and Open in Browser where applicable. The sheet uses the active Light, Dark, or Sepia palette; removal labels use the theme's destructive color. An action runs after the native sheet closes so system share and browser presentations do not collide with it.

### Search field

The search bar uses the themed surface and hairline border inside 12pt screen margins. It has 10pt corners, 12pt horizontal and 9pt vertical padding, a secondary search icon, and a 16pt regular text field with tertiary placeholder text.

### Navigation and identity

The iPhone and Duo native tab bar uses the iOS system's Liquid Glass surface and selected shape on current iOS versions. Its icon and label colors follow the theme where the system allows; the selected gray shape is drawn by iOS. On iPad, Expo Router tabs keep a flat, themed bar at the bottom in portrait and landscape, with four centered icons and labels. The header uses the theme's dark shell and light text. The story-and-comments skeleton is the app icon, splash mark, and 28pt Settings identity mark; it is independent of Hacker News and Y Combinator identity.

## Do's and Don'ts

### Do:

- **Do** use the per-mode semantic palette when rendering screen, surface, border, text, and metadata colors.
- **Do** keep content dense enough for scanning while preserving title and metadata hierarchy.
- **Do** use the story-and-comments skeleton asset family for Reader identity.

### Don't:

- **Don't** introduce a hue accent or official Hacker News / Y Combinator visual cues into Reader's identity.
- **Don't** lift ordinary reading rows; use borders and tonal separation.
- **Don't** treat the Figma notification icon reference as a shipped asset; `app.json` does not configure one.
