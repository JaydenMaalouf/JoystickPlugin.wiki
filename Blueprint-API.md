# Blueprint API

Most games only need input keys and [Enhanced Input](Getting-Started). The nodes on this page are for everything else: listing devices, reading raw values, assigning devices to players, and simple rumble. Force feedback effects have their own pages, starting with [Force Feedback](Force-Feedback).

| Object | Get it with | Used for |
|---|---|---|
| **Joystick Subsystem** | **Get JoystickSubsystem** | Devices, their state, players, LEDs and sensors. |
| **Joystick Profile Manager** | **Get Joystick Profile Manager** | Changing axis and button settings at runtime. See [Profiles](Profiles#changing-settings-at-runtime). |
| **Joystick Haptic Device Manager** | **Get Joystick Haptic Device Manager** | Rumble, gain, auto-centre, and stopping effects. |

The Joystick Subsystem is an Engine Subsystem, so it's available from any Blueprint, including Editor Utility Widgets, and it keeps running between levels.

## Instance IDs

Every connected device gets a **Joystick Instance Id**. Most nodes take one to say which device you mean.

- An instance ID is assigned when the device connects. Unplugging and replugging a device gives it a new one.
- A device that has been unplugged keeps its ID and information until it reconnects. **Is Connected** tells you whether it's still there.
- When the same device reconnects, its old entry is replaced by the new one. It keeps its Unreal **Input Device Id** and its player assignment, so a replugged controller goes back to the same player.
- To identify a device across sessions, use its **Device Hash** from **Get Joystick Info**, not its instance ID.
- **Device Id From Instance Id** and **Instance Id From Device Id** convert to and from Unreal's own **Input Device Id**, which is what Enhanced Input and the platform input device mapper use.

## Joystick Subsystem

### Status

| Node | Description |
|---|---|
| **Is Ready** | True once the subsystem and the plugin's input device have both started. Input keys only work after this. |
| **Is Initialised** | True once the subsystem has started. The input device may not exist yet. |

Bind to the subsystem's [events](Events) rather than polling these.

### Devices

| Node | Description |
|---|---|
| **Get Instance Ids** | The instance IDs of the connected devices. Tick **Include Disconnected** to also get devices that were unplugged. |
| **Get Instance Ids For Platform User** | The instance IDs of the devices assigned to a platform user. |
| **Get Joystick Count** | The number of devices seen this session, including unplugged ones. |
| **Get Connected Joystick Count** | The number of devices connected now. |
| **Is Connected** | Whether a device is still connected. |
| **Get Joystick Info** | Everything known about a device: name, type, vendor and product IDs, device hash, and what it supports (rumble, haptics, LED, sensors). Returns false for an unknown ID. These are the same fields shown under **Connected Devices** in [Settings](Settings#information). |
| **Get Joystick Type** | The device's type: Gamepad, Wheel, Arcade Stick, Flight Stick, Dance Pad, Guitar, Drum Kit, Arcade Pad, Throttle or Unknown. |
| **Get Joystick Power Information** | The device's battery **State** (Unknown, On Battery, Off Battery, Charging, Charged, Error) and **Level** (0–100). |

### Input state

| Node | Description |
|---|---|
| **Get Axis Key Value** | The current value of an axis key, with its [device configuration](Device-Configuration) applied. The same value Enhanced Input receives. |
| **Get Axis Key Mock Value** | The value an axis key would have with the axis properties you pass in. Use it to preview a calibration before saving it. |
| **Get Joystick State** | A snapshot of every input on a device: **Axes**, **Buttons**, **Hats**, **Balls** and **Motion**. |

**Get Joystick State** returns raw values, before any device configuration:

| Field | Contents |
|---|---|
| Axes | **Value** and **Previous Value**, from -1 to 1. |
| Buttons | **Button State** and **Previous Button State**. |
| Hats | **Direction** and **Previous Direction**, as a Hat Direction. |
| Balls | **Direction** and **Previous Direction**, as a Vector 2D of movement since the last update. |
| Motion | **Gyro** and **Accelerometer** vectors, on devices with sensors that have been turned on with **Set Joystick Sensor Enabled**. |

> [!TIP]
> For gameplay, bind the device's keys in Enhanced Input instead of polling these nodes every frame. Input events only fire when something changes.

### Players

| Node | Description |
|---|---|
| **Map Joystick Device To Player** | Assign a device to a platform user through Unreal's input device mapper. **Player Id** is the platform user ID: 0 for the first local player, 1 for the second, and so on. New devices start on the primary platform user. |
| **Set Ignore Gamepads** | Stop or start handling gamepads with this plugin while the game runs. This doesn't change the saved **Ignore Gamepads** setting. |

### Device features

| Node | Description |
|---|---|
| **Set Joystick Led Color** | Set the light bar colour on devices with an LED, such as PlayStation controllers. |
| **Set Joystick Sensor Enabled** | Turn a gamepad's **Gyro** or **Accelerometer** on or off. Their readings appear in **Get Joystick State → Motion**. |
| **Has Rumble Device** | Whether any connected device supports standard or trigger rumble. |
| **Has Engine Force Feedback Device** | Whether any connected device will play Unreal's built-in force feedback: a rumble device, or a haptic device when **Apply Engine Force Feedback to Haptic Devices** is on in [Settings](Settings#force-feedback). |

### Events

The subsystem has four events: **Joystick Subsystem Initialised**, **Joystick Subsystem Ready**, **Joystick Plugged In Delegate** and **Joystick Unplugged Delegate**. See [Events](Events).

## Joystick Haptic Device Manager

These nodes act on the whole device, alongside or instead of [force feedback effects](Force-Feedback). Each returns true if it worked, and false if the device doesn't support it.

| Node | Description |
|---|---|
| **Play Rumble** | Gamepad-style rumble. **Low Frequency Rumble** and **High Frequency Rumble** are 0 to 1, for the heavy and light motors. **Duration** is in seconds; -1 rumbles until you stop it. Needs a device with standard rumble. |
| **Stop Rumble** | Stop **Play Rumble**. |
| **Play Rumble Triggers** | Rumble in the triggers, such as the Xbox impulse triggers. **Left Rumble** and **Right Rumble** are 0 to 1. **Duration** works as above. |
| **Stop Rumble Triggers** | Stop **Play Rumble Triggers**. |
| **Play Haptic Rumble** | A simple rumble on a haptic device, such as a wheel, that supports it. **Strength** is 0 to 1. **Duration** works as above. |
| **Stop Haptic Rumble** | Stop **Play Haptic Rumble**. |
| **Set Gain** | The device's overall force feedback strength, 0 to 100. Every effect is scaled by it. |
| **Set Auto Center** | The strength of the device's built-in centring spring, 0 to 100. 0 turns it off. Turn it off when you play your own centring spring. |
| **Pause Device**, **Unpause Device** | Pause and resume every effect on the device, such as when the game is paused. |
| **Stop All Effects** | Stop every effect playing on the device. |
| **Get Max Num Effects** | How many effects the device can hold at once. |
| **Get Max Num Effects Playing** | How many effects the device can play at the same time. |
| **Get Effect Status** | Whether the effect with a given SDL effect ID is playing. Only works on devices that report effect status. |

> [!NOTE]
> **Play Rumble** and **Play Rumble Triggers** are for gamepads. Wheels and other force feedback devices usually report no rumble support; use **Play Haptic Rumble** or a periodic [effect](Effect-Types) for them instead.

## Function library

| Node | Description |
|---|---|
| **Hat Direction To FVector2D** | Converts a Hat Direction to X and Y, each -1, 0 or 1. Up is (0, 1) and Right is (1, 0). Diagonals are (±1, ±1), so normalise the result if you use it for movement. |
| **Hat Direction As String** | The name of a Hat Direction, such as `Right_Up`. |
| **Is Joystick Key** | Whether a key belongs to a device handled by this plugin. Useful in rebinding menus to show joystick keys differently. |

## Example: listing connected devices

`BPC_JoystickDeviceMonitor` (in `Content/WikiExamples/Devices`) is an Actor Component that prints a line for each device as it's plugged in or unplugged, and lists the devices already connected when it starts. Add it to any actor, such as your Player Controller. Its event graph is shown on the [Events](Events#example-reacting-to-devices) page.

Its **Describe Device** function turns an instance ID into a readable line, such as `FANATEC Wheel (Wheel, instance 1)`:

<!-- IMG: blueprint-api-describe-device.png — the Describe Device function graph -->

1. **Get Joystick Info** looks up the device.
2. **Break Joystick Information** takes out its **Device Name** and **Type**. **Enum to String** turns the type into text.
3. **Format Text** builds the line from the name, type and the instance ID's **Value**.

**Log Connected Devices** loops over **Get Instance Ids** and prints a line for each device:

<!-- IMG: blueprint-api-log-connected-devices.png — the Log Connected Devices function graph -->

## Example: assigning a device to a player

In local multiplayer, each player usually has their own device. To give a device to the second player:

1. Get the device's instance ID, for example from **Joystick Plugged In Delegate** or **Get Instance Ids**.
2. Call **Map Joystick Device To Player** with that ID and **Player Id** 1.
3. Make sure the second local player exists (**Create Local Player**) and has an input mapping context that uses the device's keys.

The device now belongs to the second player's platform user, and keeps that assignment if it's unplugged and plugged back in. Call **Get Instance Ids For Platform User** to see which devices a player has.
