## 2025-05-15 - [Saved Cards Accessibility]
**Learning:** For toggleable components like 'Saved Cards' that function as a listbox, adding `aria-haspopup="listbox"` and `aria-controls` to the trigger, along with an 'Escape' key listener for closing the panel, significantly improves keyboard accessibility.
**Action:** Always include these ARIA attributes and keyboard listeners for similar dropdown or popup components in this portal.
