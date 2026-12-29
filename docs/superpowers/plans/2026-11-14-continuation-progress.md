# Improvement plan continuation

User confirmed prior device verification works on 2026-11-14. This is user-reported evidence, not an agent-run device test.

## Decisions
- Retain the current Material/indigo visual identity and existing app identifiers and secure-storage keys.
- Add Tempat Tinggal (home icon) directly after Layanan, including for existing installations, without renaming any saved category.
- Monthly category budgets apply across pockets and repeat every calendar month. Show local in-app warnings at 80% and 100%; do not send financial amounts through notification content.
- Add category budgets in an additive SQLite migration; include optional budget data in backups and accept older backups without that section.
- Report CSV exports use the displayed date range, pocket and transaction type.
- Persist PIN failures and the 30-second retry deadline without modifying saved PINs.
- Preserve unrelated user work and leave all changes uncommitted.

## Progress
- Category insertion and ordering: regression tests pass.
- Budgets and backup compatibility: implemented. SQLite version 2 only adds category_budgets. Full version-1 fixtures preserve every existing pocket and transaction field, including pocket budgets and custom category names. Tests cover updates, removal, invalid limits, legacy backup import, and failed-restore rollback.
- Filtered reports: implemented. The report share button exports the current date range, pocket, and income/expense selection; a widget test exercises both transaction types.
- Persistent PIN retry protection: implemented. Existing PIN values and storage keys are unchanged. Tests verify restarting during the retry delay and unlocking after it expires.
- Focused accessibility/responsive coverage: budget, report, statistics and history screens pass at 320px/200% text in light and dark themes; the lock screen is scrollable at 320px/200% text. History/report filters use Material choice chips; PIN controls have semantic labels. Filled/elevated button contrast is tested.
- Visual evidence: inspected fixture-data captures for budgets and reports, with normal/large text and light/dark themes. Captures are stored outside the repository in the approved session temporary directory. The optional visual_review_test.dart harness accepts font/output paths through environment variables.
- Android release 1.0.2+3: build passed. Existing application ID and signing configuration retained. The pre-existing `Parameter format not correct -` message remains in the build output.

## Verification boundaries
- Automated widget and fixture screenshots are not a physical-device screen-reader or keyboard audit of every app screen.
- Prior on-device upgrade, reminders and other verification is user-confirmed. Newly added behavior still needs a device smoke test.
- Review performed in this session without delegation, as required by the approved plan. No changes have been committed.

## Existing plan corrections
- The user subsequently approved fallback PIN setup for any installation without a saved PIN because old installs cannot be reliably distinguished from new installs.
- Earlier updates accepted structurally valid legacy backups with missing pocket references, warning the user rather than discarding records.
