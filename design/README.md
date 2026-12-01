# Visual contract

The definitive design is in SKILL.md; tokens.json contains its portable palette and layout metadata. Render a single rounded near-black panel, centered cyan title/icon, centered muted gray subtitle, four independently collapsible headings on the left, and aligned icon/text rows. Body text stays gray and compact; white is reserved for primary button surfaces, never text. Use semantic color sparingly: verified green, caution yellow/orange, confirmed failure red. In discussion mode, collapse the first three sections and provide a natural discussion region below. Do not use decorative tiles, emoji, or horizontal separators. Avoid restating facts across sections.

## Controls

Copy buttons expose exact prompt text. A reversible confirmation records the user's claim, not external verification. For required tasks, enable continuation only after all are confirmed. The client must submit a genuine continuation with the verified startup prefix; the standalone preview instead displays a local demonstration message. Actual tool execution, persistence, approval, and task state belong to the integrating host. Prefer keyboard-accessible native controls and clear focus indicators. If the interface cannot render interactive elements, fall back to concise headings, icon-free bullets, and visible actionable instructions.
