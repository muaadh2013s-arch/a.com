## 2025-05-14 - [Accessible Dropdown Pattern]
**Learning:** For MikroTik RouterOS portals where JS is often minified and inline, implementing a standard ARIA dropdown pattern (listbox) requires manual focus management and keyboard listeners (Escape key) to ensure accessibility for keyboard and screen reader users.
**Action:** Always add aria-haspopup="listbox", aria-controls, and programmatically move focus to the first item on open, and return it to the trigger on close or cancel.
