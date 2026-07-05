## 2026-07-05 - [Accessible Panel Focus Management]
**Learning:** Accessible focus management in this portal requires programmatically moving focus to the first list item when a panel opens, and returning focus to the trigger element when the panel is closed or cancelled.
**Action:** When implementing or modifying dropdowns/panels, always include logic to move focus to the first interactive child on 'open' and return focus to the trigger on 'close', unless focus should be maintained on a specific target like an input field.

## 2026-07-05 - [Conditional Focus Return Pattern]
**Learning:** For selection-based UI elements like 'Saved Cards', implement conditional focus management: return focus to the trigger button on 'Escape' or click-away (cancellation), but maintain focus on the target input field when an item is selected to preserve user flow.
**Action:** When implementing panel close logic, use a Boolean parameter (e.g., `skipFocus`) to allow conditional focus return to the trigger button vs. focus maintenance on a selected target.
