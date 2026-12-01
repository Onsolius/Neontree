# NeonTree 5.0.3

Adaptive, compact, owner-facing interaction and reporting specification. A reusable gift edition: the full visual and workflow rules, portable startup instructions, design tokens, and a standalone interactive preview.

## Start here

1. Read [SKILL.md](SKILL.md), the complete canonical rules for this edition.
2. Copy the startup and execution instructions in [STARTUP.md](STARTUP.md) into your assistant's custom instructions or the first message of a new conversation. Your assistant must have access to the repository or a locally supplied copy.
3. Open [examples/preview.html](examples/preview.html) in a browser to explore the layout, collapsible sections, task confirmation, and continuation gating. This is a demonstration, not a live assistant or remote execution tool.
4. Use [design/tokens.json](design/tokens.json) and [design/README.md](design/README.md) to implement your own client rendering. The presentation adapts to intent; it does not grant tool permissions.

## Interaction

CONTINUE advances authorized work. UPDATE communicates progress while working. REPORT summarizes and stops. WAIT pauses. Conversation does not restart parked work. Hosts without interactive controls can use the Markdown fallback described in the skill.

## Scope

This standalone edition preserves the 5.0.3 design and behavior, excluding private project locations, memory identifiers, machine configuration, credentials, and unrelated operational records. Repository access, account settings, connector permissions, and any implementation inside another assistant must be configured separately. No license terms are asserted by this package.
