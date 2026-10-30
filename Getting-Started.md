# Getting Started

This walkthrough connects a joystick axis to an Enhanced Input action and reads it in Blueprint. Install and enable the plugin first using [Installation](Installation).

## 1. Check the device

Connect the controller, then open **Tools → Joystick Viewer**. Select your device and move the axis you want to use. Note its axis index, key name and value range.

<!-- IMG: debugging-joystick-viewer.png — use the viewer to identify the axis and its key before mapping it -->

If the device doesn't appear, check **Ignore Gamepads** under **Project Settings → Engine → Joystick Input** and follow [Troubleshooting](Troubleshooting#device-doesnt-appear).

## 2. Create an Input Action

In the Content Browser, create an **Input Action** named `IA_Steering` and set **Value Type** to **Axis1D (float)**. Create an **Input Mapping Context** named `IMC_Joystick`.

Add `IA_Steering` to the context and choose the axis key you identified in the viewer. Key names are generated from your device and [key naming settings](Settings); use the key picker rather than copying a key from another controller's example.

For steering, a centred range of -1..1 is useful. For pedals, 0..1 is usually more convenient. Configure ranges in [Device Configuration](Device-Configuration) before adding extra input modifiers, so you don't invert or remap twice.

## 3. Activate the mapping context

In your local Player Controller's **Begin Play**:

1. Get the **Enhanced Input Local Player Subsystem** for that controller.
2. Call **Add Mapping Context**, selecting `IMC_Joystick` with priority 0.
3. Ensure the controller possesses the pawn that will consume the action.

For a single-player prototype using the default local controller, **Get Player Controller (0)** gives you that controller. In split screen, add the context to each intended local player's subsystem and map the physical device to that player with **Map Joystick Device To Player**.

## 4. Read the action

In the possessed Pawn or Player Controller, add the `IA_Steering` input event. Read its **Action Value** as a float and print it while **Triggered** fires. Move the axis and verify that the number follows it.

Handle **Completed** and **Canceled** too: reset your stored steering value to zero when the action stops. Otherwise a vehicle can keep its last steering value after input ends. When adapting this to a Chaos vehicle, pass the value to its movement component's **Set Steering Input**.

## 5. Handle disconnection

Bind to **Joystick Unplugged Delegate** and clear the affected player's stored input when their device disconnects. Devices already present at Begin Play won't generate a new plug event; enumerate them with **Get Instance Ids**. See [Events](Events#devices-connected-before-you-bind).

## Next steps

- Rename inputs and tune pedals in [Device Configuration](Device-Configuration).
- Share hardware defaults with [Profiles](Profiles).
- Build a rebind menu with [Input Selector](Input-Selector).
- Add wheel effects with [Force Feedback](Force-Feedback).
- Use [Blueprint API](Blueprint-API) for device information, rumble, LEDs and sensors.
