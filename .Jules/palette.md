## 2026-06-29 - [Saved Cards Accessibility]
**Learning:** Custom toggleable panels that function as listboxes (like the 'Saved Cards' list) require explicit ARIA attributes (aria-haspopup, aria-controls) and keyboard listeners (Escape key, Arrow navigation) to be fully accessible to screen readers and keyboard users.
**Action:** Always include `aria-haspopup="listbox"` and `aria-controls` on triggers, and implement `Escape` and arrow key navigation for any list-like dropdown components.
