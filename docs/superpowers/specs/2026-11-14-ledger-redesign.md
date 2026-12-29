# Pocket-first visual redesign

Status: rejected by the user and rolled back to the saved pre-redesign source on 2026-11-14. This is historical design documentation, not the current implementation direction. Keep the prior visual design unless the user explicitly requests another change.

Approved direction: the user asked to implement the recommended restrained, pocket-first redesign and inspect it afterward. No further concept round is required.

## Scope and constraints
- Presentation-only changes: do not change database schemas, settings keys, calculations, signing configuration, or existing transactions.
- Retain the four navigation destinations, all existing actions and Indonesian product language.
- Light and dark themes must stay usable, including at 200% text size.
- Use existing Material icons and platform sans fonts. No new generated assets or dependencies.

## Direction
Money Tracker is a personal ledger organized by pockets, not a collection of simulated bank cards. Let account names, balances and activity define the identity. Muted indigo identifies actions; user-selected pocket colors identify pockets in small markers. Income and expense use accessible semantic colors plus signs and labels.

Use near-white / ink surfaces, tabular numerals, short labels, flat sections and compact transaction rows. Remove gradient fills, waves, decorative shadows, sparkle icons and AI marketing treatments. Separate sections through spacing and dividers, not nested cards. Make one action primary and retain secondary actions without visual competition.

Design read: a personal finance ledger for Indonesian pocket-based bookkeeping. ENERGY 1 / RHYTHM 2 / MOTION 1. Balance totals lead, pocket markers identify accounts, and dense activity rows give the app its ledger character. Motion is limited to standard control and navigation feedback.

Decision reasons:
- Neutral surfaces let saved amounts and account names carry the hierarchy; muted indigo identifies actions without turning every panel into a promotion.
- Platform sans type keeps Indonesian labels readable without downloading fonts; tabular numerals stabilize financial comparisons.
- Pocket colors remain small identity markers chosen by the user, not full-card backgrounds.
- Compact ledger rows make transaction scanning easier; narrow screens stack amounts below details instead of shrinking text.
- Labeled single-column forms expose source, category, amount and date directly rather than hiding choices in swipe cards.
- Spacing separates summary, actions, pockets and activity; borders group related settings and form controls, not decorative tiles.
- Existing Material glyphs describe real actions. Existing avatar choices and custom photos remain available; no new assets were generated.

## Implementation sequence
1. Save a UI-only baseline outside the working tree so earlier feature changes can be retained when undoing the redesign.
2. Add failing small-screen regression coverage for dashboard and pockets; retain existing report, history, statistics and lock-screen coverage.
3. Establish shared theme, headers, pocket tiles and ledger rows; apply them to dashboard and pockets.
4. Align history, statistics, reports, pocket detail, AI and secondary screens with those components and tokens while preserving interactions.
5. Run tests, analyzer, fixture screenshot review and Android build. Record the actual verification limits.

## Baseline
`money-tracker-ui-before-redesign-20261114.zip` contains the pre-redesign `lib/views` and `lib/core/theme` files with repository-relative paths. It contains no user database or credentials. Do not use git reset/checkout to undo this work; earlier improvements are also uncommitted. New UI-only files are documented separately when complete.
