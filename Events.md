# Events

The plugin tells you when devices come and go, and when force feedback effects change state. Bind to these instead of checking every frame.

## Subsystem events

Bind to these on the **Joystick Subsystem** (**Get JoystickSubsystem** → **Bind Event to …**).

| Event | Parameters | Fires when |
|---|---|---|
| **Joystick Plugged In Delegate** | Instance Id | A device is connected and ready to use. |
| **Joystick Unplugged Delegate** | Instance Id | A device is disconnected. Its information is still available from **Get Joystick Info** until it reconnects. |
| **Joystick Subsystem Initialised** | | The subsystem has started. |
| **Joystick Subsystem Ready** | | The subsystem and the plugin's input device have both started, and the devices connected at startup have been added. |

### Devices connected before you bind

Devices that are already connected when the game starts are added during engine startup, before your Blueprints exist, so you won't get a **Plugged In** event for them. Bind to the events, then handle the devices that are already there with **Get Instance Ids**, as the example below does.

The same goes for **Initialised** and **Ready**: they normally fire before any game Blueprint runs. If you need to wait for the plugin, for example in an Editor Utility Widget that may open during startup, check **Is Ready** first and only bind to **Joystick Subsystem Ready** if it returns false.

> [!NOTE]
> With **Prioritise Devices by Collection Index** on, the plugin waits 0.25 seconds after a device appears to collect all of its driver collections before choosing one, so **Plugged In** fires slightly later. See [Settings](Settings#advanced).

### Example: reacting to devices

`BPC_JoystickDeviceMonitor` (in `Content/WikiExamples/Devices`) is an Actor Component that prints a message when a device is plugged in or unplugged. Add it to any actor, such as your Player Controller.

<!-- IMG: events-device-monitor.png — the device monitor component's event graph -->

1. **Event Begin Play** gets the Joystick Subsystem and binds **On Joystick Plugged In** and **On Joystick Unplugged** to its two delegates.
2. It then calls **Log Connected Devices** to print the devices that were already connected.
3. Each event passes the device's instance ID to **Describe Device**, wraps the result in **Format Text**, and prints it.

**Describe Device** and **Log Connected Devices** are shown on the [Blueprint API](Blueprint-API#example-listing-connected-devices) page.

A typical use is pausing the game and showing a "Reconnect your controller" message when the player's device is unplugged.

## Force feedback events

Each [force feedback effect](Force-Feedback) reports five events. You can handle them on the effect itself, or on the **Joystick Force Feedback Component** that owns it.

| Event | Fires when |
|---|---|
| **On Initialised Effect** | The effect has been created on the device and can be started. |
| **On Started Effect** | The effect starts playing. |
| **On Stopped Effect** | The effect stops with **Stop Effect** (directly, by name or by tag), finishes its finite playback, or is force-stopped by **Force Stop After Duration Lapsed**. |
| **On Updated Effect** | New values have been sent to the device with **Update Effect**. When **Auto Update Post Tick** is on, this fires every tick. |
| **On Destroyed Effect** | The effect is removed from the device with **Destroy Effect**. It doesn't fire when the component cleans up its effects, such as when a device is unplugged or the component ends play. |

> [!NOTE]
> Finite completion is checked on effect ticks after the start delay and all iterations have elapsed. Devices with status queries must then report that playback has ended; devices without them use the elapsed duration. **Force Stop After Duration Lapsed** can stop drivers that keep reporting the effect as running. Completion resets **Is Effect Running** and **Get Elapsed Time**, and fires **On Stopped Effect** once. Keep either component-driven or independent effect ticking enabled.

### On an effect

In an effect Blueprint (a Blueprint class based on one of the effect types), override the events in **My Blueprint → Functions → Override**. They fire for that effect only.

Other Blueprints can bind to an effect's delegates instead: **OnInitialisedEffect**, **OnStartedEffect**, **OnStoppedEffect**, **OnUpdatedEffect** and **OnDestroyedEffect**. Each passes the effect. Get the effects from the component with **Get Effects**, **Get Effects By Name** or **Get Effects By Tag**.

### On the component

The component's events fire for every effect it owns and pass the effect, so you can tell which one it was from its **Effect Name** or **Effect Tag**. To handle them, create a Blueprint class based on **Joystick Force Feedback Component**, override the events there, and add that component to your actor instead.

Avoid heavy work in **On Updated Effect**: with **Auto Update Post Tick** on, it runs every tick for every effect, and on the physics thread when the component ticks there. See [Force Feedback → Ticking](Force-Feedback#ticking).
