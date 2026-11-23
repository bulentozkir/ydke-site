# Sample settings

[smartticker-settings.sample.json](smartticker-settings.sample.json) includes every current persisted app-setting key, 28 independent quotes and six quote groups. The `version` value is the **settings schema version (1)**, not the application release number (1.0.6).

## Import

Export your current settings first: importing replaces quotes, groups, source approvals, appearance and view preferences.

1. Open **App Settings → Backup → Import settings…**, or **Quotes → Import file**.
2. Select [smartticker-settings.sample.json](smartticker-settings.sample.json).
3. If prompted about an unsaved quote draft, keep editing to cancel or approve discarding it to continue.

The separate **Import Sample Quotes Config** action downloads the sample published on GitHub. Local changes to this file are not available through that download until published; use the file import actions above to load the workspace copy.

## Explicit preferences

| Setting | Sample value / meaning |
| --- | --- |
| `language` | `en` |
| `launchAtLogin` | `false`; importing does not override the OS's existing startup registration |
| `backgroundOpacity` | `1.0` (opaque) |
| `compactStaticView` | `false` (comfortable tile/group spacing) |
| `staticColumnPreference` | `0` (automatic columns); 1–4 specifies a maximum. Fewer columns are shown if readable tiles would not fit. |
| `staticGroupPlacements` | Empty list: automatic placement until groups are dragged. Entries contain `groupName` and a zero-based `column`; multiple groups may share a column. Prices and News share the saved placements. |
| `collapsedStaticQuoteGroups`, `collapsedStaticNewsGroups` | Empty lists: all groups start expanded |
| `mainWindowPosition`, `staticNewsWindowPosition` | `null`: no machine-specific coordinates; the app chooses placement |
| `reduceMotion` | `false`; retained settings-schema compatibility even though its App Settings checkbox was removed. OS animation preferences still apply. |

The sample retains its existing scrolling-prices-only view, font sizes, window sizes, refresh intervals, colors and quote selectors. Pre-market/after-hours prices are displayed automatically when returned by the configured selectors; there is no separate display flag.

Group placements are independent of the current column count: empty column tracks are removed, and a narrower window temporarily fits groups into fewer readable columns without overwriting the saved targets. Widening the window restores the saved stacks. A right-edge drop can split a stack when another readable column fits. Omit this optional schema-1 field in older settings; current imports use an empty list when it is absent. Older application builds that do not support this field may reject an export containing it, so update the app before importing newer exports.

**Website access:** the existing sample explicitly sets `allowWebsiteCookiesAndCrossHostRedirects` to `true`. Importing it therefore enables in-memory cookies and cross-host redirects and skips the app's per-source approval step. Set it to `false` before importing if individual source approval is preferred. Import validation does not confirm that a website currently allows or returns data.

Alert definitions and their order are stored separately from app settings. Alert cloning/reordering and the two-pane Alerts layout require no additional settings keys. Temporary pause flags and draft state are also deliberately excluded. Do not add unsupported fields such as `isPaused`, `isMotionPaused`, `alertRules`, or a form font-size option that the current schema does not implement.

## Verification

- [SampleSettingsFileTests](../windows/tests/SmartTicker.Core.Tests/SampleSettingsFileTests.cs) validates the real sample, schema coverage, all quote IDs/groups/selectors, and JSON round-trip behavior.
- [SampleSettingsImportTests](../windows/tests/SmartTicker.Desktop.Tests/SampleSettingsImportTests.cs) invokes both actual **Import settings…** and **Import file** button handlers in the production-styled, headless app. Only file selection is simulated; the tests read this repository's sample and write through the real settings store in a unique temporary directory.
- The six application tests verify all imported settings and quote records, the configured-quotes list, persistence/reload, export/re-import, repeated import without duplicates, preservation of separate alert rules, file-picker cancellation, unsaved-draft decisions, and the starter import command with an offline source.
- Verified on 2026-09-09: **690/690 tests passed** across the full solution (139 Core, 491 Desktop, 60 Infrastructure), including all four sample-schema tests and six application import tests. No failures or skipped tests.

The verification does not replace the user's active settings, alter OS startup registration, or fetch live quote websites. Native OS file-picker interaction and current website selector availability are not covered by these automated tests.