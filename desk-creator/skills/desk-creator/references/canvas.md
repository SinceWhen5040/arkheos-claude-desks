## Widget Canvas in Claude

Only use this path when the maker explicitly requests a private saved Widget Canvas view. Explain that creating or revising the view saves its source to the maker’s ArkheOS account. Use the bundled Widget Canvas connection and the current tool schemas. If it needs sign-in, use the host's Connect control. If access is unavailable, give the useful result in chat and leave the connected step unverified.

Create the view from the following design in Widget Canvas. Use only fictional examples or a sanitized layout the maker has cleared for saving. Keep private records, previous answers, credentials, transcripts, personal data and real job identifiers out of the design and state. Include no external resources or dependencies. Show all values as text.

## Make it usable

Design for a phone first. Use a warm paper background, a small orange dot beside ArkheOS.ai, dark pine controls, clear focus indicators and large touch targets. Label the demonstration as fictional. Give immediate feedback inside the view. Include a visible reset.

1. Use render_widget for the complete new view and choose private visibility where supported. Set a distinct title. Save choices through WidgetCanvas.setState after each change. Read WidgetCanvas.getState on load and on the widgetcanvas:restore event. Validate the saved choices and use the defaults if absent. Keep the widget ID and revision private.
2. For a change, find the exact saved work with find_saved_widgets and get_widget_edit_source. Give render_widget the complete revised view with previous set to that widget ID and current revision. Omit visibility on revision. Preserve compatible state and controls. Check that the same ID came back at a higher revision. Reread on a conflict.
3. Use open_saved_widget with that same ID and revision for a fresh check. Verify visible choices with the maker when the host cannot read them. Never invent a saved choice. A click in the view grants no permission to install, publish, distribute or change a plugin. Do not publish or share the widget.

## Desk workbench

Show the reusable steps, access limits, an editable rule, the companion layout and a live fictional result. Adapt these together for the requested Desk. For Print Desk use this rehearsal.

- Read supplied records only. Match the order to its artwork, check the approval and report holds with the next check. Never release an order or contact a customer.
- Start with “Require approval for the exact artwork revision” checked. Show Order, Blocker and Next step. Give each field a named move-up button, disabled on the first row. Reorder the preview immediately.
- Pigeon Prom needs 200 posters on revision C. The initial approval names B. Show “Hold for approval” and request C approval. If the rule is off, show “Review required” and ask which rule applies.
- “Add matching approval” supplies C, shows “Check passed” and leaves release to the print lead. “Restore earlier evidence” returns to B. “Reset preview” restores all defaults. Keep the field order, rule and approval choice across changes and reopen.

Confirm the chosen field order and correction with the maker before including them in a private Desk. A saved view alone does not change a plugin.
