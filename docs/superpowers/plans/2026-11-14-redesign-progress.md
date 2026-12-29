# Pocket-first redesign progress

## Status: rolled back at the user's request

The user rejected the redesign on 2026-11-14. All 24 pre-redesign source files were restored byte-for-byte from the saved ZIP, and the three redesign-only widgets and tests were removed. Earlier functional improvements were retained. The following sections are historical records, not a description of the current UI.

Rollback packaging uses version `1.0.4+5` so it can update over the rejected `1.0.3+4` APK without uninstalling. Database files, backend Dart sources, credentials and installed app data were not touched. The rejected source was saved outside the repository before restoring the baseline.

Rollback verification: all 24 restored source files match the baseline ZIP byte-for-byte, and 30 unrelated Dart files retained their hashes. The three new presentation widgets are gone. The default test suite passes 75 tests, with 12 opt-in captures skipped; `flutter analyze` reports no issues. Redesign-specific tests were removed, and the earlier responsive/report/statistics coverage was retained. The rollback APK build passed in 135.7 seconds; `aapt` confirms the unchanged package name and version `1.0.4`, code `5`. Artifact: `build/app/outputs/flutter-apk/app-release.apk`. The existing `Parameter format not correct -` warning remains non-fatal. No device installation was performed.

Spec: `docs/superpowers/specs/2026-11-14-ledger-redesign.md`.

## Scope and decisions
- Continue the user's approved implementation in the current checkout. Earlier functional improvements and the redesign are both uncommitted; do not move or reset the checkout.
- Preserve database schemas, storage keys, identifiers and signing configuration during the redesign.
- Keep all four tabs and existing financial actions. The redesigned APK is version `1.0.3+4`, newer than the pre-redesign `1.0.2+3` build.
- Ruling: retain missing pocket references and precise stored amounts during note-only edits, rather than silently normalizing them to a visible pocket or rounded whole rupiah. The cost if wrong is that unresolved legacy pocket references remain unresolved; users may explicitly choose a replacement.
- Ruling: transfer edits retain their destination and type, show the destination, and reject choosing that destination as the source. This protects existing transfers without introducing a new destination-edit workflow.
- Ruling: keep native file sharing, biometrics, reminders and installed-app upgrade verification as device checks, not simulated success claims.

## Implementation
- Shared theme, headers, pocket tiles and transaction ledger rows applied to dashboard, pockets, details, history, statistics and reports.
- Simplified transaction and transfer forms; retained category selection, merchant presets, dates, notes, save errors and transaction deletion confirmation.
- Flattened AI conversation styling, settings, avatar presets and lock visuals. Custom profile images, stored avatar selections and PIN logic are unchanged.
- Pocket/profile dialogs reflow at narrow widths and large text; pocket icon and color choices use keyboard-focusable controls.
- No commits, pushes, installation, or changes to an installed app's data were performed.

## Verification evidence
- `flutter test`: 115 passed; 48 opt-in screenshot tests skipped in the default run.
- Opt-in `test/visual_review_test.dart`: 48 captures passed, covering 11 screens plus expanded report details in both themes at 390px/normal text and 320px/200% text. Capture data is synthetic and does not open the installed user database.
- Transaction form checks cover positive amount validation, expense/income categories, merchant presets, note trimming, preserved transfer IDs/destination/type/dates, delete cancel/confirm, balance limits, direction swap, save failure/retry, missing pocket references and precise legacy amounts.
- Navigation checks exercise dashboard expense/income/transfer entry, four tabs, pocket detail, settings, profile dialog cancellation, and live dark/light theme switching.
- Responsive checks cover navigation, dashboard, pockets, details, both forms, AI, budgets, reports, statistics, history, settings and both dialogs at 320px/200% text in both themes.
- `flutter analyze`: no issues found. `git diff --check`: no whitespace errors; Git printed its existing LF/CRLF conversion warnings.
- `flutter build apk --release`: passed in 237.3 seconds after the first attempt exceeded its 120-second command limit. The pre-existing `Parameter format not correct -` warning remains. Artifact: `build/app/outputs/flutter-apk/app-release.apk`, 26,027,441 bytes.
- `aapt dump badging` confirms package `com.example.moneytracker.money_tracker`, version name `1.0.3`, version code `4`. Existing debug signing configuration is unchanged. This does not independently verify compatibility with a particular installed app's signing key.
- APK SHA-256: `5009E397C1A47039A8792FAA25C68818277B768E2D2F08632A185C6B84690BA7`.

## Final review and fix pass
- One read-only reviewer compared the visual source against the pre-redesign ZIP. It found no critical issues and three important large-text issues: constrained header titles, clipped dropdown values, and expanded report rows that could overflow.
- All three were reproduced by `test/large_text_regressions_test.dart` before fixing them. Headers now reflow controls above the title, dropdowns allocate full scaled line heights, and expanded report rows stack their content. Eight new regression cases pass in the final 115-test suite.
- The taller dropdowns exposed lazy form-field disposal during validation. Both short entry forms now keep their fields mounted inside a scroll view; the existing blank-amount regression passes again.
- No reviewer minors were reported.
- Final ruling: leave earlier database, security, calculation and service work outside this UI review. It has its own existing tests; treating this as a fresh audit of that work would misrepresent the baseline and duplicate the earlier task. Cost: this review gives no new independent assurance for those components.
- Final ruling: leave inherited transaction-delete concurrency and API-key-sheet behavior unchanged. They were not introduced by this redesign. Cost: this task does not resolve any pre-existing edge cases there.
- Final ruling: black chip-label bars in early captures were a fixture-font issue, not a production defect. The screenshot harness now supplies a font to chip labels; fresh captures show readable labels. Cost: screenshots remain a test rendering, not a physical-device font audit.

## Preview delivery gate
- PASS, purpose and identity: the spec records the palette, typography, pocket markers, layout, spacing and motion reasons; no generated logo, profile image, invented user claim, or promotional AI decoration was added.
- PASS, automated layout scope: responsive cases and scaled-line-height geometry checks pass in both themes; the expanded report is exercised, not only its collapsed state.
- PASS, tested interactions: four tabs, entry routes, pocket detail, settings, profile cancellation, both theme selections, category/merchant choices, amount validation, save/retry, transfer swap/balance checks and delete cancel/confirm execute in widget tests. Report CSV selection is covered by the existing filtered-export test.
- PASS, build and evidence: analyzer clean, 115 tests green, 48 fixture captures green, Android APK built and metadata checked. Existing button contrast tests pass in both themes.
- PENDING, distribution gate: exhaustive on-device contrast, keyboard/screen-reader traversal and native OS interactions have not been audited. Do not describe the preview as a fully passed accessibility or every-control device audit.

## Rollback boundary
The pre-redesign source archive is `money-tracker-ui-before-redesign-20261114.zip`. It contains repository-relative `lib/views`, `lib/core/theme`, and `lib/providers/gemini_provider.dart` source, with no user database or credentials. Restore only that scoped source if requested, not the whole git working tree.

New UI-only files not present in the archive:
- `lib/views/widgets/app_page_header.dart`
- `lib/views/widgets/pocket_balance_tile.dart`
- `lib/views/widgets/transaction_ledger_row.dart`

UI regression/capture tests and this spec/progress document may remain when reverting the visual source, but redesign-specific expectations may then need updating. The APK version increment can be handled separately; do not downgrade installed version codes or uninstall an existing app to force a rollback.

## Delivery boundary
This is a preview for the user to inspect, not a claim that every device interaction passed. Automated UI interactions and fixture captures do not verify native share sheets, file pickers, notification delivery, biometrics, screen readers, all keyboard routes, or an in-place APK upgrade on a physical device. A device smoke test remains required before distribution.
