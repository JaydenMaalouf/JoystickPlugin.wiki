# Troubleshooting / FAQ

## Device doesn't appear

1. Confirm the operating system detects the controller and its driver is installed.
2. Confirm the plugin is enabled and the editor has restarted.
3. Open **Tools → Joystick Viewer** and run `Joystick.List`.
4. If the device is classified as a gamepad, turn off **Ignore Gamepads** in **Project Settings → Engine → Joystick Input** when you want this plugin to handle it.
5. Check **Limit Collection Index** and global collection prioritisation if the driver exposes several collections. A configuration can select a collection that isn't available.

Enable logs and look for SDL errors in `LogJoystickPlugin`. Include the device model and `Joystick.List` output when reporting a detection problem.

## Axis appears in the viewer but my action doesn't fire

Check that the Input Mapping Context is active on the correct local player, the mapped key matches the current registered key, and the pawn receives input. Changing **Use Device Name**, **Include Device Index**, **Zero Based Indexing** or a device-name override can change key names and require rebinding after restarting.

For multiple local players, check **Map Joystick Device To Player**. Use **Get Axis Key Value** to inspect the configured axis independently of Enhanced Input. See [Getting Started](Getting-Started).

## Axis range or direction is wrong

Raw axes are -1..1. In **Device Configurations**, enable **Remapping Enabled**, then set the input and output ranges you need. Enable the rerange flags before editing their range fields. Inversion alone preserves the input range; it doesn't automatically convert a pedal to 0..1.

If either rerange flag is enabled, the mapping uses both stored ranges, whose defaults are 0..1. Set both ranges explicitly when converting a full-range axis. Check for duplicate inversion in your Enhanced Input modifiers. See [Device Configuration](Device-Configuration#common-recipes).

## Input Selector won't select an axis

Enable **Axis** in Allowed Key Types and the relevant device category in Allowed Input Types. Move the axis to one endpoint and then the other within the selection timeout. Make the detection range match the remapped values; use inward endpoint offsets if the hardware cannot quite reach its limits. See [Input Selector](Input-Selector#selecting-an-axis).

## Profile doesn't apply

Put the `.ini` directly in the plugin's `Profiles` folder and restart after editing it. Match **DeviceHash** exactly, or use a valid legacy **ProductGUID**. A hash match takes precedence over a legacy profile when both exist. Project device configurations then override matching axis/button entries and explicitly enabled device-level overrides. See [Profiles](Profiles#how-profiles-and-device-configurations-combine).

## No force feedback

1. Run `Joystick.List` and check the device's haptic support and supported effect types. Input support doesn't imply force feedback support.
2. Check the component's **Instance Id**, its assigned Effect Groups and the entry's **Enabled** setting.
3. For a manually triggered entry, call **Start Effect By Name/Tag**. **Auto Start** off means the component won't start it automatically.
4. Check gain and the effect's actual fields. Condition effects need nonzero coefficients and saturation; their defaults are zero.
5. Stop other test effects if the device is out of storage or simultaneous playback slots.
6. Try the [Haptic Effect Editor](Haptic-Effect-Editor) with a small Constant effect. Check the driver's force feedback settings and logs if that also fails.

For two-motor gamepad vibration, try **Play Rumble** instead of assuming the device supports a full haptic effect type.

## Spring pushes away from the centre

Check the axis, direction and coefficient signs with a small force. Some drivers reverse condition sides. Use the profile's **Invert Conditions** or the effect-specific correction, such as **Invert Spring**, as described in [Profiles](Profiles#forcefeedbackproperties).

## A long effect stops early

On Windows, a finite effect's duration × iterations must stay within about 4294.967 seconds. The plugin clamps finite iterations accordingly. Use **Infinite Iterations** and stop explicitly for continuous feedback. See [Effect Types](Effect-Types#duration-and-iterations).

## Is Effect Running stays true

Finite completion is reconciled during effect ticks after the start delay and final iteration. Ensure either the component drives its effects or independent effect ticking is enabled. For a driver that keeps reporting a finished effect as playing, enable **Force Stop After Duration Lapsed**. Device-wide pause/unpause and external driver changes aren't a separate tracked playback clock.

## Debug commands aren't available

The commands live in the Developer module. Use an editor or development build; they aren't shipping-game UI. `Joystick.FFB.Play` also needs a running game with a Player Controller. See [Debugging](Debugging#console-commands).

## Plugin modules are missing or the packaged game won't load them

Use the plugin build matching your Unreal Engine version and platform. Rebuild when changing engines or plugin source. For Blueprint-only projects, follow the C++ conversion guidance in [Installation](Installation#blueprint-only-projects). Confirm the SDL library and profiles are included when packaging a source build.

## Where are the settings?

**Project Settings → Engine → Joystick Input**. The Joystick Viewer and Haptic Effect Editor are also in the **Tools** menu. See [Settings](Settings).
