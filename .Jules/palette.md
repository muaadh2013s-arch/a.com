## 2025-05-15 - Focused & Navigable Listboxes

**Learning:** In minified environments with custom listbox implementations (like Saved Cards), keyboard accessibility requires programmatic focus movement to the first item on open, 'ArrowUp/Down' listeners, and conditional focus return (return on 'Escape', but don't steal back on selection). Visual feedback for keyboard focus can be reliably added via JS listeners when CSS is minified and hard to modify.

**Action:** Use `focus`/`blur` listeners for theme-consistent background styles and implement a `skipFocus` parameter in `close` functions to distinguish between explicit cancellation and successful selection.
