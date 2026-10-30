# Settings

All plugin settings are in **Project Settings → Engine → Joystick Input**. They're saved to your project's `Config/DefaultInput.ini`.

<!-- IMG: settings-overview.png — Joystick Input settings page with Information collapsed -->

Settings marked **Restart** only take effect after you restart the editor or game, because they change how input keys are created.

## Information

<!-- IMG: settings-connected-devices.png — Information section with a connected wheel expanded -->

**Connected Devices** lists every device the plugin has found, with its details. You'll need some of these values elsewhere:

| Field | Use |
|---|---|
| Instance Id | Identifies the device at runtime. Pass it to Blueprint nodes such as `Get Joystick Info` and `Play Rumble`. It changes each time the device is plugged in. |
| Device Name | The name reported by the driver. |
| Safe Device Name | The device name made safe for key names. It's used in the device's input key names. |
| Device Hash | A stable identifier built from the device name, vendor ID and product ID. Device configurations and profiles use it to match the device. |
| Product Guid | The SDL GUID. Used by older profiles (`ProductGUID`). |
| Type | Wheel, Flight Stick, Throttle, Gamepad, and so on, as reported by SDL. |
| Power, Led, Rumble, Haptic, Haptic Rumble, Gyro, Accelerometer | What the device supports. **Haptic → Supported** tells you whether force feedback effects will play. |

The two buttons at the top:

- **Create Configurations for Connected Devices** adds an entry to **Device Configurations** for every connected device that doesn't have one yet, ready to edit. See [Device Configuration](Device-Configuration).
- **Open Joystick Viewer** opens the [Joystick Viewer](Debugging#joystick-viewer).

## Joystick Settings

| Setting | Default | Description |
|---|---|---|
| Use Device Name | On | Use the device name in input key names, such as `Joystick_FANATEC_Wheel_Axis_0`. When off, every device uses `Joystick_Axis_0`. **Restart** |
| Include Device Index | Off | Add the device's input device ID to key names, such as `Joystick_FANATEC_Wheel_1_Axis_0`. Use it when you have two identical devices and need separate keys for each. Leave it off if the index isn't stable between sessions. **Restart** |
| Ignore Gamepads | Off | Leave gamepads (Xbox, PlayStation and similar controllers) to Unreal's own input handling, and only handle other devices through this plugin. **Restart** |
| Enable Paired Keys | Off | Also create a 2D key for each hat and ball, such as `Joystick_FANATEC_Wheel_Hat_0_2D`, alongside the separate X and Y keys. |
| Map Hat Axis to Keys | Up, Right, Down, Left | Which hat directions also get a button key, such as `Joystick_FANATEC_Wheel_Hat_0_Button_Up`. Add the diagonals if you need them. **Restart** |
| Profile Configurations | | Read-only. The configurations loaded from the plugin's `Profiles` folder. See [Profiles](Profiles). |
| Device Configurations | | Per-device axis and button settings. See [Device Configuration](Device-Configuration). |
| Key Configurations | | Adds UI navigation to individual keys. See [UI navigation](#ui-navigation-key-configurations). |

### Advanced

| Setting | Default | Description |
|---|---|---|
| Allow Duplicate Hashed Devices | On | When off, a second device with the same Device Hash as a connected device is ignored. **Restart** |
| Prioritise Devices by Collection Index | Off | Some drivers expose one physical device as several "collections" with the same GUID. When on, only one collection is kept, chosen by **Prioritisation Method**. **Restart** |
| Prioritisation Method | Lowest | Keep the collection with the **Lowest** or **Highest** index. **Restart** |
| Use Device Name as Hardware Device Identifier | Off | Report the device name as Unreal's hardware device identifier, such as for choosing input icons per device. **Restart** |
| Zero Based Indexing | On | Start key name numbering at 0 (`Axis_0`). When off, numbering starts at 1. **Restart** |

### Force Feedback

| Setting | Default | Description |
|---|---|---|
| Apply Engine Force Feedback to Haptic Devices | Off | Play Unreal's built-in force feedback (such as `Client Play Force Feedback`) on haptic devices like wheels, as a sine effect. Gamepads always receive it as normal rumble. **Restart** |
| Engine Rumble Frequency | 40 Hz | The frequency of that sine effect (1–1000 Hz). |

### Debugging

| Setting | Default | Description |
|---|---|---|
| Enable Logs | On | Write plugin messages to the `LogJoystickPlugin` log category. |
| Debug Axis | Off | Print every axis value change to the screen. Editor only. |

## Input key names

Each input on a device becomes an Unreal key. The name is made of a base name and the input:

| Input | Key name | Type |
|---|---|---|
| Axis | `<Base>_Axis_<N>` | 1D axis |
| Button | `<Base>_Button_<N>` | Button |
| Hat | `<Base>_Hat_<N>_X`, `<Base>_Hat_<N>_Y` | 1D axis |
| Hat (paired) | `<Base>_Hat_<N>_2D` | 2D axis |
| Hat direction | `<Base>_Hat_<N>_Button_<Direction>` | Button |
| Ball | `<Base>_Ball_<N>_X`, `<Base>_Ball_<N>_Y` | 1D axis |
| Ball (paired) | `<Base>_Ball_<N>_2D` | 2D axis |

The base name depends on **Use Device Name** and **Include Device Index**:

| Use Device Name | Include Device Index | Base |
|---|---|---|
| On | Off | `Joystick_<SafeDeviceName>` |
| On | On | `Joystick_<SafeDeviceName>_<Index>` |
| Off | Off | `Joystick` |
| Off | On | `Joystick_<Index>` |

Hat directions are `Up`, `Right_Up`, `Right`, `Right_Down`, `Down`, `Left_Down`, `Left` and `Left_Up`.

In key pickers, the keys are listed under the **Joystick** category with friendlier display names, such as **FANATEC Wheel: Axis 0**. An axis or button can be renamed with **Override Display Name** in its [device configuration](Device-Configuration).

> [!TIP]
> Not sure which number a control is? Open the [Joystick Viewer](Debugging#joystick-viewer) and move it.

## UI navigation (Key Configurations)

**Key Configurations** lets a joystick button drive UMG navigation. Add an entry, pick the key, then set:

- **Direction:** the navigation direction the key moves focus in (Up, Down, Left, Right, Next, Previous).
- **Action:** the navigation action the key performs (Accept, Back). Requires UE 5.4 or later.

Restart the editor or game after changing them.
