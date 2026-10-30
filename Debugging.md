# Debugging

Use the Joystick Viewer to inspect hardware in the editor, then use console commands and overlays to follow input and force feedback during gameplay.

## Joystick Viewer

Open **Tools → Joystick Viewer**, or **Project Settings → Engine → Joystick Input → Open Joystick Viewer**. Select a device from the dropdown and move its controls.

<!-- IMG: debugging-joystick-viewer.png — Joystick Viewer showing axes, buttons and hats for the connected wheel -->

- Axes show their current values and registered key names. Click an axis to open its [Axis Configuration editor](Device-Configuration#axis-configuration-editor).
- Buttons show their pressed state. Click one to change its display name or inversion.
- Hats show their direction, with the keys available for each axis.
- Balls show relative motion where the device exposes them.

The viewer works outside PIE. It is an editor tool and isn't packaged into your game.

## Console commands

These commands are provided by the plugin's Developer module. Use the editor Output Log or the in-game console in development builds.

| Command | Purpose |
|---|---|
| `Joystick.List` | List known devices, connection state, instance IDs, GUIDs, hashes, matched configurations, input counts and haptic support. |
| `Joystick.FFB.Play <EffectGroupPath> [InstanceId]` | Create a feedback component on the first Player Controller and play a group. Requires a running game or PIE with a Player Controller. Omitting InstanceId targets all supported devices. |
| `Joystick.FFB.StopAll` | Stop plugin effects and rumble, and remove the temporary components made by the Play command. |
| `Joystick.Input.Debug 1` / `0` | Show / hide the live input overlay. |
| `Joystick.FFB.Debug 1` / `0` | Show / hide the force feedback overlay. |
| `Joystick.DebugBackground 0` / `1` | Hide / show the overlays' background panels. |

For example, to try the starter kit's vehicle group:

```text
Joystick.List
Joystick.FFB.Play /Game/WikiExamples/ForceFeedback/DA_FFB_Vehicle
Joystick.FFB.Debug 1
Joystick.FFB.StopAll
```

Entries with **Auto Start** off remain stopped when the Play command creates the group. Use a test group with the entries you want to hear or feel enabled for automatic playback. The command's component belongs to the Player Controller, not a vehicle, so effects that read their owner's vehicle, such as the engine vibration example, play at their class-default values.

## Input overlay

`Joystick.Input.Debug 1` shows connected devices' live axes, buttons, hats, balls and motion sensors. Use it to check whether input reaches the plugin before investigating your Enhanced Input mappings. Sensors must be supported and enabled to produce readings.

If an axis is visible here but your action never fires, check the registered key, active mapping context and local player assignment. If the input is missing here too, start with hardware detection and [Settings](Settings).

## Force feedback overlay

`Joystick.FFB.Debug 1` shows effects, their device, running state and effect-specific values. Use **Add Debug Value** and **Add Debug Text** from an effect Blueprint to display values such as speed, engine RPM or surface type beside that effect.

The displayed values describe what the plugin is sending. They aren't measurements of actual motor force. If the overlay shows an effect but the wheel remains still, inspect type support, gain, saturation and the device's driver settings.

## Logs

Enable **Enable Logs** in [Settings](Settings). Filter the Output Log by `LogJoystickPlugin` to see device discovery, loaded profiles and SDL errors. **Debug Axis** adds per-axis raw and mapped values in the editor and can produce a lot of output.

For a bug report, include the engine and plugin versions, platform, device model and driver, the output of `Joystick.List`, and a small reproduction. See [Troubleshooting](Troubleshooting).
