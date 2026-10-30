# Device Configuration

Device configurations change how a specific device's axes and buttons are read: inverting a pedal, mapping a steering axis to -1..1, renaming an input, and so on. They're stored in **Project Settings → Engine → Joystick Input → Device Configurations**.

Many popular devices already ship with a [profile](Profiles) that does this for you. A device configuration in project settings is layered on top of the device's profile, if it has one.

## Creating a configuration

The quickest way is from the device itself:

1. Connect the device.
2. Open **Project Settings → Engine → Joystick Input**.
3. Click **Create Configurations for Connected Devices**. An entry is added for each connected device that doesn't already have one, with its **Device Hash** filled in.

You can also add an entry by hand and copy the **Device Hash** from **Connected Devices**.

<!-- IMG: device-configuration-axis-properties.png — a device configuration with an axis entry, remapping enabled -->

| Field | Description |
|---|---|
| Device Identify Method | **Hashed** (default) matches the device by **Device Hash**. **Legacy** matches by **Product Guid**, for configurations from older plugin versions. |
| Device Hash / Product Guid | The device to apply this configuration to. |
| Override Device Name | Use **Device Name** in key names instead of the device's own name, when **Use Device Name** is on. Useful when a driver reports an unhelpful name. **Restart** |
| Limit Collection Index | For devices whose driver exposes several collections (see [Settings](Settings#advanced)): only connect the collection matching **Collection Index**. Takes priority over the global prioritisation setting. **Restart** |
| Axis Properties | One entry per axis you want to change. See below. |
| Button Properties | One entry per button you want to change. See below. |
| Override Force Feedback Properties | Replace the force feedback corrections from the device's profile. See [Profiles](Profiles#forcefeedbackproperties). |

## Axis properties

Add an entry and set **Axis Index** to the axis number (as shown in the [Joystick Viewer](Debugging#joystick-viewer)). Most fields only appear once **Remapping Enabled** is ticked.

| Field | Description |
|---|---|
| Axis Index | The axis this entry applies to. |
| Override Display Name, Display Name | Rename the axis in key pickers, such as "Steering" instead of "FANATEC Wheel: Axis 0". **Restart** |
| Remapping Enabled | Turn on the fields below. |
| Input Offset | Added to the raw value before remapping. |
| Invert Input | Flip the raw value before remapping. |
| Rerange Input, Input Range Min/Max | The range the device actually produces. |
| Rerange Output, Output Range Min/Max | The range you want to receive. |
| Invert Output | Flip the final value. |

The value is processed in this order: invert input → add offset → map the input range to the output range (clamped) when either rerange flag is enabled → invert output. Inversion and offset alone preserve the range. Once range mapping is enabled, both stored ranges are used; set them explicitly for your device.

Raw axis values are in the range -1 to 1.

### Common recipes

**Steering wheel or joystick, full range -1 to 1.** This is what most devices already produce, so you usually don't need an entry.

**Pedal that rests at -1 and reads 1 when pressed, but you want 0 to 1:**

| Field | Value |
|---|---|
| Remapping Enabled | ✔ |
| Rerange Input | ✔, Min -1, Max 1 |
| Rerange Output | ✔, Min 0, Max 1 |

**Pedal that rests at 1 and reads -1 when pressed (inverted), and you want 0 to 1:** as above, plus **Invert Input** ✔. Alternatively set Input Range Min to 1 and Max to -1.

**Throttle lever where you only use the top half:** Input Range Min 0, Max 1, Output Range Min 0, Max 1. Values below 0 are clamped to 0.

> [!NOTE]
> Changes to axis and button properties apply straight away, including during Play In Editor. Display name changes need a restart.

## Axis configuration editor

You can also edit an axis visually. In the [Joystick Viewer](Debugging#joystick-viewer), click an axis to open its **Axis Configuration** window.

<!-- IMG: device-configuration-axis-editor.png — Axis Configuration window for the steering axis -->

- **Current Input** shows the axis moving live, with your changes applied.
- **Invert Input** and **Override Display Name** are the same as in the table above.
- **Working Range** is the input range: **-1 to 0**, **-1 to 1**, **0 to 1**, or **Custom**. With **Custom**, move the control to one end and click **Set** under **Min**, then move it to the other end and click **Set** under **Max** to capture the values.
- **Output Range** is **0 to 1** or **-1 to 1**.
- **Save** writes the result to **Device Configurations** in project settings.

Clicking a button in the viewer opens a similar window with **Invert Output** and **Override Display Name**.

## Button properties

| Field | Description |
|---|---|
| Button Index | The button this entry applies to. |
| Override Display Name, Display Name | Rename the button in key pickers. **Restart** |
| Invert Output | Report the button as pressed when it's released, and the reverse. Useful for switches that are "on" at rest. |

## Changing configurations at runtime

Axis and button properties can be read and changed while the game runs with the [Profile Manager](Profiles#changing-settings-at-runtime). That's how you'd build an in-game calibration or "invert axis" option. See [Profiles → Changing settings at runtime](Profiles#changing-settings-at-runtime) for an example.
