## 2025-05-14 - [Robust JS Injection in Minified Templates]
**Learning:** In repositories with minified core JavaScript that loads asynchronously or with 'defer', standard IIFE injections might execute before the core functions are defined on the window object.
**Action:** Use a polling mechanism (e.g., setInterval) to check for the presence of required global functions before attempting to decorate or hook into them, ensuring the micro-UX logic is reliably attached.

## 2025-05-14 - [Hotspot Accessibility & Interaction]
**Learning:** Users often click login buttons multiple times on slow connections (common in hotspots).
**Action:** Always implement a visual loading state with 'pointer-events: none' and 'aria-busy="true"' to provide immediate feedback and prevent duplicate submissions.
