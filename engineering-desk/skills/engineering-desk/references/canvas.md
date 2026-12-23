## Widget Canvas in Claude

Only use this path when the maker explicitly requests a private saved Widget Canvas view. Explain that creating or revising the view saves its source to the maker’s ArkheOS account. Use the bundled Widget Canvas connection and the current tool schemas. If it needs sign-in, use the host's Connect control. If access is unavailable, give the useful result in chat and leave the connected step unverified.

Create the view from the following design in Widget Canvas. Use only fictional examples or a sanitized layout the maker has cleared for saving. Keep private records, previous answers, credentials, transcripts, personal data and real job identifiers out of the design and state. Include no external resources or dependencies. Show all values as text.

## Make it usable

Design for a phone first. Use a warm paper background, a small orange dot beside ArkheOS.ai, dark pine controls, clear focus indicators and large touch targets. Label the demonstration as fictional. Give immediate feedback inside the view. Include a visible reset.

1. Use render_widget for the complete new view and choose private visibility where supported. Set a distinct title. Save choices through WidgetCanvas.setState after each change. Read WidgetCanvas.getState on load and on the widgetcanvas:restore event. Validate the saved choices and use the defaults if absent. Keep the widget ID and revision private.
2. For a change, find the exact saved work with find_saved_widgets and get_widget_edit_source. Give render_widget the complete revised view with previous set to that widget ID and current revision. Omit visibility on revision. Preserve compatible state and controls. Check that the same ID came back at a higher revision. Reread on a conflict.
3. Use open_saved_widget with that same ID and revision for a fresh check. Verify visible choices with the maker when the host cannot read them. Never invent a saved choice. A click in the view grants no permission to install, publish, distribute or change a plugin. Do not publish or share the widget.

## Was it scratched before shipping?

Show two illustrated metal panels side by side, labeled Packing and Arrival. Draw the ID on each panel, ribs on the back and a distinct diagonal scratch where specified. Give each illustration a matching text description. Place packing view buttons below with the current choice highlighted. Save the shipment and selected packing view.

- Shipment 01 arrives with a scratch on A front. Start on B front with “Different panel”. Selecting A back gives “Wrong face”. Both require a packing view of A front. A front has the same scratch and changes the finding to “Visible before dispatch”. Cause remains unknown.
- “Check the next shipment” opens shipment 02 with a scratched C front at arrival. Reset the packing choice to C back, showing “Wrong face”. Offer C front as a fictional follow-up. It shows no visible scratch at packing. Selecting it gives “First visible on arrival”. The photos alone cannot establish cause.
- “Restart inspection” returns to shipment 01 and B front. Keep the fictional follow-up out of real findings and out of the chat exercise unless requested.
