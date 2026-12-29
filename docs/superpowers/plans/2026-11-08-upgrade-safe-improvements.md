# Upgrade-Safe App Improvements Implementation Plan

> **For agentic workers:** Implement and verify each stage independently, with regression tests before changing behavior. Do not commit or delegate without the user's permission.

**Goal:** Address the app review findings while retaining existing users' financial data, settings, and access across updates.

**Architecture:** Retain the existing SQLite database and secure-storage keys. Apply additive, transactional migrations only where necessary, and test upgrades from representative version-1 databases and legacy settings. Prefer non-destructive behavior, and expose failures rather than presenting misleading success.

**Tech Stack:** Flutter, Dart, Riverpod, SQLite, flutter_secure_storage, local_auth.

**Spec:** User's request and the preceding review; the user approved a one-time legacy fallback PIN transition.

## Global Constraints

- Preserve all existing pockets, transactions, balances, categories, settings, credentials, and backup compatibility during upgrade.
- Never delete or overwrite existing user data as a side effect of upgrading; restore remains explicitly user-confirmed.
- Legacy users without a configured PIN may use the old fallback once, then must set a personal PIN before accessing the app. New installations must not get a default PIN.
- Keep existing features and existing working-tree changes; do not commit or create a worktree without confirmation.
- Verify behavior with regression tests and disclose any device or platform checks that cannot be performed.

## Review Focus

- Upgrading a version-1 database with existing transfers, budgets, categories and empty tables must retain all records and balances.
- Existing users with and without a PIN must retain access without silently changing their PIN.
- Invalid or incomplete backups must not replace current data, and older valid backups must remain importable.
- Denied notification permissions and unavailable financial data must not be reported as success or real zero balances.
- Privacy mode, large text, screen readers and both themes need verification across screens, including error states.

## Stages

1. **Upgrade and migration safety:** Add fixtures and tests for version-1 databases, stored settings, backup round trips and transfer balances. Establish upgrade-safe compatibility before altering persistence.
2. **Authentication:** Test and implement the approved legacy PIN transition, explicit PIN setup and repeated-attempt protection while preserving existing configured PINs and biometric access. Verify first install and unsupported-device paths.
3. **Financial data and recovery:** Prevent pocket deletion from silently altering other pockets' balances, keep transaction state synchronized, validate backup records before restore, retain compatibility with version-1 backups, and close restore progress dialogs on failure.
4. **Trust and privacy:** Propagate loading and error states instead of fabricated zeros; make hidden financial amounts consistent across dashboard, history, statistics and reports; prevent the AI from analyzing unavailable data and disclose data sent to Gemini.
5. **Transaction and export workflows:** Guard saves against repeated submissions, preserve input on failure, enable removing budget limits, and implement properly escaped downloadable/shareable CSV.
6. **Reminders:** Use the device's actual time zone, verify notification permissions, show scheduling errors and retain existing reminder settings.
7. **Reports and budgets:** Add useful history date/category filters, clearly labeled period comparisons, category budgets and alerts where supported, and downloadable reports without changing existing balances or records.
8. **Design and accessibility:** Improve contrast, button semantics, targets, focus, empty/loading/error states, visual hierarchy, responsive layouts, large-text behavior and both themes without replacing the established identity.
9. **Verification:** Run the complete test suite, analyzer and applicable builds; test upgrade and restore scenarios against old data, and exercise representative workflows on available platforms. Report any missing live-device or API verification honestly.

For every stage: write focused regression tests, run them to demonstrate the prior failure, implement the smallest compatible change, and rerun the tests before proceeding. Any migration must be reversible by restoring an existing backup and must not silently discard data.
