## 0.3.0

> Note: This release has breaking changes.

 - **BREAKING** **FEAT**: Updating to material_ui ([#3](https://github.com/resengi/recurrence_kit/issues/3)). ([b5067c6c](https://github.com/resengi/recurrence_kit/commit/b5067c6cbb45410f8f00ebc5f49f8d21a1d0e4eb))

    Updating the recurrence kit to use material_ui and changing the CI pipeline to modernize it.


## 0.2.0

> Note: This release has breaking changes.

 - **BREAKING** **FEAT**: Major refactor to add some new features and fix bugs ([#2](https://github.com/resengi/recurrence_kit/issues/2)). ([da3ded41](https://github.com/resengi/recurrence_kit/commit/da3ded41fb6e75bc53a795928abbe1b1bcd4763a))

## 0.1.1

 - **FEAT**: Initial feat of the main business logic for the package ([#1](https://github.com/resengi/recurrence_kit/issues/1)). ([dce5d7a5](https://github.com/resengi/recurrence_kit/commit/dce5d7a5ba7c2dc8bc941411063c73be611266a8))

## 0.1.0

- Initial release.
- `RecurrenceType` — enum for daily, weekly, monthly, and yearly frequencies.
- `RecurrenceEndType` — enum for never, on-date, and after-count end conditions.
- `RecurrenceRule` — immutable recurrence model with `fromJson`, `toJson`, `copyWith`, `displayText`, and equality.
- `RecurrenceEngine` — pure stateless computation with direct-jump arithmetic.
  - `occursOnDate` — checks whether a rule matches a specific date.
  - `nextOccurrences` — returns the next N occurrence dates.
  - `computeEndDateFromCount` — resolves "after N occurrences" to a concrete end date, with optional `maxCount` safety cap.
- `RecurrencePicker` — inline editor widget for building recurrence rules interactively.
- `RecurrencePickerTheme` — single config class for colors, font sizes, spacing, and functional options.
- DST-safe date calculations throughout the engine.
- Monthly relative weekday support (`"2nd Tuesday"`, `"last Friday"`).
- Short-month and leap-day fallback handling.
