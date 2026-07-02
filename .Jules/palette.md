## 2026-07-02 - [Improved Keyboard Accessibility for Saved Cards]
**Learning:** For interactive panels like the 'Saved Cards' list, it is essential to manage focus programmatically. This means focusing the first item when opened and returning focus to the trigger element when closed via 'Escape' or cancellation, while allowing focus to move to the input field if an item is selected.
**Action:** Always implement focus traps or focus management for custom dropdowns and panels in this repository.
