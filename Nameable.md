`Interface` providing 2 methods:
- `getUnformattedName()` Returns object name without any formatting. Used as key in `Map`. Implementation of this method for `enum` could be for example `Enum#name()`
- `getFormattedName()` Should return more readable/formatted names. Used in UIs for object names

This **has to** be implemented in objects for {arrays}