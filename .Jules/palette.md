## 2026-07-03 - Accessible Focus Management in Custom Dropdowns
**Learning:** Custom UI components in this portal (like 'Saved Cards') lack native focus management. For accessibility, focus must be programmatically moved to the first item upon opening, and returned to the trigger button upon cancellation (Escape) to maintain user context.
**Action:** Use programmatic .focus() in toggle functions; pass a 'restoreFocus' flag to the close handler to differentiate between cancellation (restore focus to trigger) and selection (move focus to next field).
