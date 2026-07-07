---
'@rapidset/rapidkit': minor
---

DropDown: add an optional `clearable` prop (default `true`). When set to `false`, the inline clear (×) button is hidden even while a value is selected. Use it when the option list already models "no selection" (e.g. an explicit "All" / "None" / "Any" option) so the clear button is not a redundant second way to reset. Existing behavior is unchanged.
