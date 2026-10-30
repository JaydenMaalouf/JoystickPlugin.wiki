# Profiles

A profile is an `.ini` file that configures one model of device: which axes to invert, what range they report, what to call each button, and how to correct its force feedback. Profiles live in the plugin's `Profiles` folder, ship with the plugin, are packaged with your game, and apply automatically when a matching device is connected.

A profile holds the same settings as a [device configuration](Device-Configuration). The difference is where it lives: a device configuration belongs to your project, while a profile belongs to the plugin and can be shared between projects or contributed back.

## Bundled profiles

| Profile | Device | What it does |
|---|---|---|
| `FanatecCSLDD.ini` | Fanatec CSL DD wheel base | Steering on axis 0 as -1..1, named "Steering". Pedals on axes 2 and 3 inverted and mapped to 0..1. Buttons 4 and 5 named "Paddle Shift Up" and "Paddle Shift Down". |
| `FanatecCSLElitePedalsLCV2.ini` | Fanatec CSL Elite Pedals LC V2 | Axes 0, 1 and 2 mapped from -1..1 to 0..1. |
| `FanatecUSBPedals.ini` | Fanatec pedals over USB | Axes 0, 1 and 2 mapped to 0..1 and named Throttle, Brake and Clutch. |
| `ThrustmasterT300RS.ini` | Thrustmaster T300 RS | Axes 1, 2 and 3 inverted. Uses the older `ProductGUID` identifier. |
| `ThrustmasterTH8.ini` | Thrustmaster TH8 shifter | Buttons 0 to 7 named Gear1 to Gear7 and GearR. |

The profiles that are loaded are listed, read-only, under **Project Settings → Engine → Joystick Input → Profile Configurations**.

## How profiles and device configurations combine

When a device connects, the plugin looks for a matching profile, preferring `DeviceHash` over the legacy `ProductGUID`. It then applies any matching [device configuration](Device-Configuration) from project settings on top. A hashed project configuration can override a legacy profile, and the reverse also works:

- An axis or button entry in the device configuration replaces the profile's entry with the same index. Entries for additional indices are included too.
- The profile's device name is retained unless **Override Device Name** is enabled in the device configuration.
- **Limit Collection Index** is taken from the device configuration when it's ticked there.
- Force feedback corrections are taken from the device configuration only when **Override Force Feedback Properties** is ticked there. A device configuration made just to rename an axis won't undo a profile's corrections.

## File format

```ini
[Joystick]
DeviceHash = B7FC15F8

[AxisProperties_0]
DisplayName = Steering
InputRangeMin = -1
OutputRangeMin = -1

[AxisProperties_2]
InvertInput = true
InputRangeMin = -1

[ButtonProperties_4]
DisplayName = Paddle Shift Up

[ForceFeedbackProperties]
InvertSpring = true
```

Booleans are `true` or `1`; anything else is false. Section names are matched case-insensitively.

### `[Joystick]`

| Key | Description |
|---|---|
| `DeviceHash` | The device to apply the profile to. Copy it from **Connected Devices** in [Settings](Settings#information). |
| `ProductGUID` | The identifier used by profiles from older plugin versions. Use `DeviceHash` for new profiles. |
| `DeviceName` | Use this name in the device's input key names, the same as **Override Device Name**. |
| `CollectionIndex` | Only connect this driver collection of the device, the same as **Limit Collection Index**. |

### `[AxisProperties_N]`

`N` is the axis index, as shown in the [Joystick Viewer](Debugging#joystick-viewer).

| Key | Default | Description |
|---|---|---|
| `DisplayName` | | The name shown in key pickers. |
| `InputOffset` | 0 | Added to the raw value before remapping. |
| `InvertInput` | false | Flip the raw value before remapping. |
| `InputRangeMin`, `InputRangeMax` | 0, 1 | The range the device produces. |
| `OutputRangeMin`, `OutputRangeMax` | 0, 1 | The range you want to receive. |
| `InvertOutput` | false | Flip the final value. |

Any key other than `DisplayName` turns on remapping for that axis. The processing order is the same as in [Device Configuration](Device-Configuration#axis-properties): invert input → add offset → map the input range to the output range (clamped) → invert output.

Range mapping is enabled when at least one input or output range key is present. Inversion or offset alone preserves the axis range. For example, `InvertInput = true` on its own reverses a -1..1 axis without clamping it.

> [!IMPORTANT]
> When range mapping is enabled, both stored ranges are used. Unset range values default to **0 to 1**. To map a pedal from -1..1 to 0..1, set `InputRangeMin = -1`; the remaining range defaults already describe the desired conversion. For a full-range -1..1 mapping, also set `OutputRangeMin = -1`.

### `[ButtonProperties_N]`

| Key | Description |
|---|---|
| `DisplayName` | The name shown in key pickers. |
| `InvertOutput` | Report the button as pressed when it's released, and the reverse. |

### `[ForceFeedbackProperties]`

Some drivers read the sides of a condition effect (spring, damper, inertia, friction) the wrong way round: they apply the **Left** values when the wheel is to the right of centre. These keys correct for that, so the same effect feels the same on every device.

| Key | Description |
|---|---|
| `InvertConditions` | Swap sides for every condition type. Overrides the four keys below. |
| `InvertSpring` | Swap sides for spring effects. |
| `InvertDamper` | Swap sides for damper effects. |
| `InvertInertia` | Swap sides for inertia effects. |
| `InvertFriction` | Swap sides for friction effects. |

Swapping sends the effect's **Left** values as **Right** (and the reverse) and mirrors its **Center**. See [Effect Types](Effect-Types) for what those values do.

> [!TIP]
> To check whether a device needs this, play a one-sided spring in the [Haptic Effect Editor](Haptic-Effect-Editor): **Left Coefficient** 0 and **Right Coefficient** 0.8. It should only resist when you turn the wheel right. If it resists when you turn left instead, the device needs `InvertSpring`.

## Creating a profile

### From a device configuration

The easiest way is to set the device up in project settings first, then convert it:

1. Create and tune a [device configuration](Device-Configuration) for the device.
2. Click **Convert to Profile** on its entry.
3. Enter a **Profile Name**, such as the make and model, and click **Convert**.

<!-- IMG: profiles-convert-to-profile.png — a device configuration entry with the Convert to Profile button -->

The plugin writes `Profiles/<Name>.ini` (spaces are removed from the name), reloads all profiles, and removes the device configuration from project settings, since the profile now does its job. Only settings that differ from the defaults are written.

> [!NOTE]
> The `Profiles` folder must be writable. If the plugin is installed in the engine (for example from Fab), copy it into your project's `Plugins` folder before converting, or the profile can't be saved.

### By hand

1. Copy the device's **Device Hash** from **Connected Devices** in [Settings](Settings#information).
2. Create a new `.ini` file in the plugin's `Profiles` folder, named after the device, such as `LogitechG920.ini`.
3. Add a `[Joystick]` section with `DeviceHash`, then the axis, button and force feedback sections you need.
4. Restart the editor. Profiles are only read at startup and after **Convert to Profile**.

## Changing settings at runtime

The **Joystick Profile Manager** reads and changes axis and button settings while the game runs. Use it for in-game options such as "Invert throttle" or a calibration screen.

| Node | Description |
|---|---|
| **Get Joystick Profile Manager** | Returns the profile manager. |
| **Get Axis Configuration** | Gets the current settings for an axis key, with profile and project settings combined. Returns false if the axis has none. |
| **Update Axis Configuration** | Changes the settings for an axis key. Applies immediately. |
| **Get Button Configuration** | Gets the current settings for a button key. Returns false if the button has none. |
| **Update Button Configuration** | Changes the settings for a button key. Applies immediately. |

Each node takes the input key, such as `Joystick_FANATEC_Wheel_Axis_1`, so it works directly with the key a player picked in an [Input Selector](Input-Selector). The device and index are worked out from the key.

**Update** writes the change into **Device Configurations** in project settings. In the editor, that's saved to `DefaultInput.ini`. In a packaged game, save the player's choice yourself (for example in a SaveGame) and apply it again at startup.

### Example: invert an axis

`BPL_JoystickProfileExamples` (in `Content/WikiExamples/Profiles`) is a Blueprint Function Library with a **Set Axis Inverted** function that you can call from anywhere, such as a settings menu checkbox.

<!-- IMG: profiles-set-axis-inverted.png — the Set Axis Inverted function graph -->

1. **Get Axis Configuration** fetches the axis's current settings.
2. **Select** uses those settings if the axis has some. Otherwise it uses a new configuration with the full -1..1 input and output range, so turning on remapping doesn't clamp the axis to 0..1.
3. **Set Members** turns on **Remapping Enabled** and sets **Invert Input**.
4. **Update Axis Configuration** applies the result, and **Success** reports whether it worked.

To use it from a checkbox, call **Set Axis Inverted** from the checkbox's **On Check State Changed** event, passing the axis key and the new checked state.

## Contributing profiles

If you've made a profile for a device that isn't bundled, please share it by opening an issue or pull request with the `.ini` file and the device's make and model. Name it after the manufacturer and model, such as `LogitechG920.ini`.

## Troubleshooting

**The profile isn't applied.**

- Check that the file is directly in the `Profiles` folder, not a subfolder, and ends in `.ini`.
- Check that its `DeviceHash` matches **Connected Devices** exactly, or that its legacy `ProductGUID` matches the device's product GUID.
- Restart the editor after editing the file.
- Run the `Joystick.List` console command. Each device's **Profile** line shows whether a configuration was matched and how many axis and button overrides it has. See [Debugging](Debugging#console-commands).
- With **Enable Logs** on, the Output Log lists each profile as it loads (`LogJoystickPlugin: Added joystick … configuration from profile: …`).

**An axis only goes from 0 to 1.** Its ranges aren't set. See the note under [`[AxisProperties_N]`](#axisproperties_n).

**A change in project settings doesn't override the profile.** Check that the configuration identifies the same device and uses the intended axis or button index. Device-level overrides must be enabled explicitly. See [How profiles and device configurations combine](#how-profiles-and-device-configurations-combine).
