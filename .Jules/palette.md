## 2025-05-14 - [Saved Cards Accessibility]
**Learning:** For toggleable components like 'Saved Cards', including `aria-haspopup="listbox"` on the trigger and an 'Escape' key listener on the document is essential for meeting keyboard accessibility standards.
**Action:** Always include these attributes and listeners for any new or existing dropdown/panel components to ensure they are navigable and closable via keyboard.

## 2025-05-14 - [MikroTik Hotspot Development]
**Learning:** The `hotspot_out/` directory contains the source templates for MikroTik RouterOS. These files are often minified or contain template variables (e.g., `{{network-name}}`).
**Action:** Use robust string replacement (e.g., via Python) when modifying these files to avoid issues with minification or lack of newlines.
