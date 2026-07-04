# Palette's Journal - Critical Learnings

## 2025-05-14 - [Accessible Focus Management in custom dropdowns]
**Learning:** Custom dropdown panels (like 'Saved Cards') require careful focus management to be truly accessible. Focus must move to the first item on open to assist screen readers and keyboard users, but focus return to the trigger should be conditional. If a user cancels (Escape/click-away), return focus to the trigger. If they select an item, focus should stay on the target input to preserve the user flow.
**Action:** Use a `skipFocus` parameter in the `close()` function to handle these two states cleanly without duplicating logic.

## 2025-05-14 - [Visual Feedback in Minified CSS Environments]
**Learning:** When working with minified build artifacts where CSS cannot be easily extended with new classes, JavaScript focus/blur listeners are an effective way to inject temporary styles (like background-color) to provide essential visual feedback for keyboard navigation.
**Action:** Decorate dynamically created interactive elements with `style.background` toggles in their focus/blur handlers.
