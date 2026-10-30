# Haptic Effect Editor

The Haptic Effect Editor lets you design a force feedback effect, see its response, and preview it on a connected device before wiring it into gameplay. It supports Constant, Ramp, Periodic, Condition and Left/Right effects.

<!-- IMG: haptic-editor-overview.png — Haptic Effect Editor with waveform, properties and connected-device preview -->

## Open the editor

Choose **Tools → Haptic Effect Editor**. You can also right-click a supported effect Blueprint or Effect Group Data Asset in the Content Browser and choose **Edit with Haptic Effect Editor**. For a group, choose the entry from the submenu.

The main graph shows an effect's force over time. Condition effects show force against position or motion instead. The Details panel holds the effect properties; the device preview shows the selected device's live input.

## Create and preview an effect

1. Choose **New Effect**, then select an effect type.
2. Set the properties in Details. [Effect Types](Effect-Types) explains their fields and units.
3. Select a connected haptic device in the device picker. Check that it supports the effect type.
4. Start with a small magnitude, such as 0.05 or 0.1, and press **Play**.
5. Use **Stop** to end playback. Enable **Loop** for repeated playback while tuning, then stop when finished.

The transport's Loop setting follows the effect's Infinite Iterations setting. Property changes while playing can restart the preview. The preview creates a device effect, so it uses a hardware effect slot just like runtime feedback.

<!-- IMG: haptic-editor-toolbar.png — effect type and waveform controls, transport, device picker and asset controls -->

## Read the graphs

For Constant, Ramp and Periodic effects, compare the waveform with the duration, envelope and start delay. Scrub the timeline to inspect a point in the response. The status display shows playback timing, iteration and evaluated force.

For a Condition effect, choose Spring, Damper, Inertia or Friction. Adjust the left/right coefficients, saturation, centre and dead zone, and move the control to compare the live input with the response curves. A condition depends on device motion, so a flat timeline wouldn't describe its behaviour.

<!-- IMG: haptic-editor-condition.png — centring spring showing its condition response and device input -->

## Open and save assets

**Open Existing** opens an effect Blueprint or an entry from an Effect Group. When a group is open, use its entry selector to choose which effect to edit.

**Save** writes changes back to the open asset. **Ctrl+S** also saves the effect while the editor has focus. **Save Effect As** offers:

- **Effect Blueprint Class**: a reusable effect class whose defaults contain the tuning.
- **Effect Group Data Asset**: a group containing the effect, ready to assign to a Joystick Force Feedback Component.

Save before switching to **New Effect** or a different asset if you want to keep your current tuning. Previewing alone doesn't add an effect to your game's component.

## Use the result in gameplay

Assign the saved group to a component's **Effect Groups**, or assign an effect Blueprint class to **Effect Type**. Configure entry names, tags and Auto Start in the group. See [Force Feedback](Force-Feedback).

If the graph looks correct but the device produces no force, use the checks under [Troubleshooting](Troubleshooting#no-force-feedback). The graph describes the requested effect; hardware support, gain and driver configuration still determine what you feel.
