# 10 · Interaction design

Start at a device in the world. Use opens its summary. The Devices tab exposes ports, Terminal runs a diagnostic, and selecting a result opens its trace. Keep the device name, current port and permission visible when moving between these views.

| Surface | Layout and primary interaction | Feedback and recovery |
|---|---|---|
| Device configuration | Device name and type above port rows. Select a port to edit its settings. | Show admin and carrier independently. Missing device closes editor with a removal notice. |
| Interface form | Address, mask and gateway with Apply and Cancel. | Preserve draft on validation error. A stale edit shows server values and allows re-entry. |
| PC terminal | Scrollable transcript, prompt, history and pending probe line. | Replace pending status with result and link to trace. Timeout includes virtual duration. |
| Router terminal | Prompt includes session mode and selected interface. Route output aligns prefixes and next hops. | Wrong mode offers the required context. Permission denial leaves prompt active. |
| Switch terminal | Port list beside transcript. Selecting a learned entry highlights its port. | Empty table explains learning starts on ingress. |
| Packet inspector | Expand Ethernet, network and payload fields. Compare ingress and egress side by side. | Highlight changed TTL or MAC and show disposition. Evicted records show retention notice. |
| Monitor | Filter timeline by device, trace, protocol or disposition. | Show hidden-event count, dropped-capture count and last revision. |
| Simulation mode | Toolbar for pause, resume and next event. Display virtual clock, queue depth and selected hop. | Disable step while running. Empty queue reads “Waiting for input”. |
| Topology overview | Pan/zoom graph plus keyboard-selectable device and link list. | Port labels and line styles distinguish down, selected and active links without color. |

Tab and Shift+Tab move focus, Enter activates, Escape dismisses the current panel, arrow keys traverse lists, and Up/Down recall terminal history while editing a prompt. Restore focus to the invoking control. Provide text equivalents for animation, visible keyboard focus and scrollable layouts at narrow widths. Verify the entire ping-and-inspect journey with mouse, keyboard only and reduced motion.
