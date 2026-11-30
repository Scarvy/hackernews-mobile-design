# Product

<!-- impeccable:product-schema 1 -->

## Platform

adaptive

## Users

Readers who follow Hacker News discussions, including product teams who track mentions of their products.

## Product Purpose

Give people a readable way to browse stories and discussions, search, save items, and participate with their own Hacker News account.

## Operating Context

The app runs on iPhone, iPad, and Android. Readers browse feeds and comments, search the Algolia Hacker News index, and can sign in to vote and synchronize favorites. The iPad feed uses a split view.

## Capabilities and Constraints

- Preserve existing store listings, app identifiers, and user data during the rebrand.
- Keep the existing reading, searching, bookmarking, voting, and account flows working.
- The app currently reads the public Firebase API for feeds, stories, and comments. Hacker News has announced an eventual replacement API and wants to coordinate a migration; no endpoint or migration date has been supplied.
- The app's over-the-air update runtime is tied to its app version.

## Brand Commitments

- The visible app name and independent brand name are “Read for Hacker News.”
- The app must have its own name, logo, and color scheme and must not appear to be an official Hacker News or Y Combinator product.
- A factual descriptor such as “for Hacker News” is acceptable in the app name.
- Do not use the Y Combinator name or Y logo, an orange HN logo or HN in an orange square, Y Combinator orange or similar shades, or other official-looking identity cues.
- The user identified HACK's distinct logo and colors as an example of appropriate separation, not as assets to copy.
- The original black, white, and gray palette remains in the Light and Dark themes. Deep Blue is an optional reading theme, and the native launch artwork uses a multicolor gradient behind the original story-and-comments mark. The app does not use the team's logo or lettering.

## Evidence on Hand

- Existing implementation and assets in `app/`, `src/`, and `assets/images/`.
- Direct feedback from Hacker News/Y Combinator, provided by the user in this conversation.
- No specification for the replacement API is available yet.

## Product Principles

- Make the app's independent identity clear at first glance and in store listings.
- Keep the reading experience fast and legible across phone and tablet.
- Preserve continuity for current users through the rebrand.
- Keep external data sources behind replaceable boundaries so the announced API migration can be coordinated when specifications arrive.
