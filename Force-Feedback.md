# Force Feedback

Use a **Joystick Force Feedback Component** to create effects for connected devices, handle hot plugging, and start effects by name or Gameplay Tag. An **Effect Group** Data Asset holds the effects and their tuning.

For ordinary gamepad vibration, the Haptic Device Manager also exposes [rumble nodes](Blueprint-API#joystick-haptic-device-manager). Full wheel force feedback requires a device and driver that support the chosen effect type.

## Create an Effect Group

<!-- IMG: force-feedback-effect-group.png — the DA_FFB_Vehicle group: an always-on engine vibration entry and a tagged Impact entry with Auto Start off -->

1. In the Content Browser, create a **Data Asset** with class **Force Feedback Effect Group**.
2. Set **Display Name**, **Description** and, optionally, **Group Tag**.
3. Add an entry under **Entries**, choose its **Effect** type, and expand it to tune **Effect Data**.
4. Give the entry a **Name** or **Tag** so gameplay can find it.

| Entry field | Purpose |
|---|---|
| Effect | An instanced effect template with its own settings. Each supported device receives a separate runtime copy. |
| Enabled | Disabled entries aren't created. |
| Name | Exact name used by Get/Start/Stop Effect By Name. |
| Tag | Gameplay Tag used by Get/Start/Stop Effect By Tag. |
| Priority | Higher values are allocated first when the device has limited effect slots. Priority is compared across all groups on this component. |
| Auto Start | Starts with the component. Turn this off for impacts and other effects triggered by gameplay. |

The component's optional **Effect Type** creates a single class-default effect in addition to its groups. It is allocated before group entries. Use groups when you need named effects or several tuned instances.

## Add the component

1. Add **Joystick Force Feedback** to the actor that owns the feedback, such as a vehicle or Player Controller.
2. Add your Data Asset to **Effect Groups**.
3. Set **Instance Id**. `-1` targets every connected device that supports each effect; an explicit instance ID targets one device.
4. Play the level. With the default auto-initialise and auto-start settings, entries with **Auto Start** enabled begin automatically.

The component creates effects for newly connected devices and removes them when those devices disconnect. Effects also end when the component ends play.

## Trigger an impact

For a fixed jolt, make an entry with a **Constant** effect, give it a name or tag, and turn **Auto Start** off. On a collision, call **Start Effect By Name** or **Start Effect By Tag**. Every hit then feels the same.

To make the jolt follow the collision, give the effect a function or event that sets its strength, and call it from gameplay. `BP_FFB_Impact` (in `Content/WikiExamples/ForceFeedback`) does this with a **Play Impact** event. `DA_FFB_Vehicle` holds it as the `Impact` entry, tagged `ForceFeedback.Vehicle.Impact`.

<!-- IMG: force-feedback-impact.png — Play Impact stores the level from Get Impact Level, and restarts the effect with it when it isn't zero -->

1. **Get Impact Level** works out the signed level, and **Play Impact** stores it in **Last Impact Level**.
   - **Map Range Clamped** turns the **Impulse** into a level between 0 and **Max Level**. Impulses below **Min Impulse** give 0, so scrapes and light taps are ignored.
   - **Get Impact Side** compares the **Hit Normal** with the owner's right vector using **Dot**, and returns 1 or -1, so the wheel kicks away from the impact. It returns 1 if the effect has no owning actor.
2. The branch only continues if the level isn't zero.
3. **Stop Effect**, **Set members** (Effect Level) and **Start Effect** restart the effect with the new level. **Auto Update On Start** sends the new level before playback. Stopping first matters: starting an effect that is still playing doesn't restart it.
4. **Add Debug Value** shows the impulse and level in the [force feedback overlay](Debugging#force-feedback-overlay). Use those values to tune **Min Impulse** and **Max Impulse** for your vehicle's mass and speed.

To call it, handle **On Component Hit** on the vehicle's mesh. Call **Get Effects By Tag** on the force feedback component with `ForceFeedback.Vehicle.Impact`, loop over the result, **Cast To BP_FFB_Impact**, and call **Play Impact** with the hit's **Normal** and the **Vector Length** of its **Normal Impulse**. The effect uses **Steering Axis** direction; if impacts push the wrong way on your wheel, swap the two **Select Float** values in **Get Impact Side**.

Tag matching includes descendants: querying `ForceFeedback.Vehicle` matches effects tagged `ForceFeedback.Vehicle.Impact`. A matching **Group Tag** also selects every effect in that group. Names match exactly. Both getters return arrays because a component can own matching effects on several devices.

**Start Effect** on the component starts its Auto Start entries; **Stop Effect** stops every effect it owns. **Set Effect Groups** destroys the old instances and creates the new set once play has begun. References returned before a group swap must be refreshed.

## Effect lifecycle

Effects expose **Initialise Effect**, **Start Effect**, **Stop Effect**, **Update Effect** and **Destroy Effect**. The component normally manages initialisation and destruction for you. When constructing an effect yourself, set its instance ID before initialising and retain an object reference for as long as you use it.

**Get Effect Status** queries the device and requires status-query support. **Is Effect Running** reports the plugin's tracked state. On ticked finite effects, the plugin reconciles completion after the start delay and all requested iterations have elapsed. Devices without status queries use that timing as the completion fallback. **Get Elapsed Time** returns seconds since the last start, including the start delay, and resets to zero when stopped.

**Force Stop After Duration Lapsed** additionally sends a stop after the finite playback window. Use it for drivers that keep reporting a completed effect as running. Completion tracking requires effect ticks; disabling both component-driven and independent effect ticks prevents this reconciliation.

See [Events](Events#force-feedback-events) for callbacks. Component-owned cleanup doesn't forward **On Destroyed Effect** to the component because it removes its delegate bindings first.

## Ticking

| Setting | Default | Behaviour |
|---|---|---|
| Auto Initialise | On | Create the effect on the device automatically. |
| Auto Start On Initialisation | On | Start automatically, subject to the component and entry's Auto Start setting. |
| Override Effect Tick | On | The component drives its effects instead of each effect ticking independently. |
| Auto Update Post Tick | On | Send effect data to the device after Received Tick. |
| Auto Update On Start | On | Send the latest data before starting. |
| Use Effect Rate | Off | Accumulate elapsed time and tick at Effect Hz. |
| Effect Hz / Max Subticks | 60 / 12 | Fixed effect rate and maximum catch-up ticks per frame. |
| Tickable / Tickable In Editor / Tickable When Paused | On / On / Off | Independent effect tick controls. Component-driven ticking follows the component instead. |

Component **Set Tickable(false)** stops its effects when it is running. Turning it back on starts the Auto Start entries again. It doesn't resume a one-shot effect from its previous position.

**Use Native Async Physics Tick** and **Use Physics Callback Tick** run feedback on the physics thread. The latter uses Chaos substeps. Choose one route. The component's initial native-async setting follows the project's async physics setting. In either mode, **Received Tick** and effect callbacks must avoid game-thread-only work, including ordinary actor or widget operations. Use normal component ticking for Blueprint logic that reads gameplay objects.

## Dynamic effects

An effect with fixed settings is enough when the feel never changes. A spring that always pulls to the centre is one example: the device calculates condition effects from the wheel's own position, so they react to the wheel without any Blueprint. To react to the game, such as speed, engine revs or a collision, create a Blueprint class derived from an effect type and change its **Effect Data** while it runs:

- Override **Received Tick** for values that change continuously. With **Auto Update Post Tick** on, the changed data is sent to the device after every tick.
- Add a function or custom event for one-off changes, as [the impact example](#trigger-an-impact) does.
- Use **Get Owning Actor** to reach the actor that owns the component. Look up components you need once, in **On Initialised Effect**, and store them in a variable rather than searching every tick.
- Use **Add Debug Value** and **Add Debug Text** to label the inputs behind your effect in the [debug overlay](Debugging#force-feedback-overlay). These debug nodes are development-only.
- Put calculations in pure functions and call them from the event graph. Several examples call the same function twice, once to set the effect and once for its debug value, instead of wiring one result across the graph.

Ticking Blueprint logic like this must run on the game thread; keep the component's physics-thread options off. See [Ticking](#ticking).

The starter kit's `Content/WikiExamples/ForceFeedback` folder contains these examples:

| Asset | Type | Reacts to |
|---|---|---|
| `BP_FFB_CenteringSpring` | Spring condition | Nothing: a fixed, gentle pull to the centre. |
| `BP_FFB_SpeedSensitiveSpring` | Spring condition | Speed: the centring gets stiffer as the vehicle goes faster. |
| `BP_FFB_Damper` | Damper condition | Speed: steering is heavy when parking and lightens as speed rises. |
| `BP_FFB_EngineVibration` | Sine periodic | Engine revs and load: the buzz rises in pitch with RPM and gets stronger under load. Load drops when the driven wheels leave the ground or the gearbox is in neutral. |
| `BP_FFB_Impact` | Constant | Collisions: strength and side come from the hit. See [Trigger an impact](#trigger-an-impact). |

`DA_FFB_Steering` groups the speed-sensitive spring and the damper (group tag `ForceFeedback.Steering`). `DA_FFB_Vehicle` groups the engine vibration and the impact (group tag `ForceFeedback.Vehicle`). The engine and damper examples read a **Chaos Wheeled Vehicle Movement Component** or the owner's velocity, so they work on the starter kit's vehicles without changes.

### Speed-sensitive spring and damper

Both derive from `BP_FFB_SpeedConditionBase`, a condition effect with one pure function, **Get Owner Speed Kmh**. It converts the owning actor's **Get Velocity** to km/h, and returns 0 when there's no owner. Derive your own speed-based condition effects from it rather than repeating the calculation.

<!-- IMG: force-feedback-speed-sensitive-spring.png — Received Tick writes Get Stiffness to the spring's left and right coefficients -->

The spring's **Get Stiffness** maps the speed with **Map Range Clamped** from 0..**Full Stiffness Speed Kmh** to **Min Stiffness**..**Max Stiffness**. **Received Tick** writes it to the X component of both **Left Coefficient** and **Right Coefficient**.

<!-- IMG: force-feedback-damper.png — Received Tick writes Get Damping to the damper's left and right coefficients -->

The damper's **Get Damping** maps the other way: **Low Speed Damping** at a standstill fades to **High Speed Damping** at **Light Steering Speed Kmh** and above. Saturation is set in the class defaults, so only the coefficients change.

### Engine vibration

<!-- IMG: force-feedback-engine-vibration.png — On Initialised Effect stores the vehicle movement component; Received Tick smooths the engine load, then sets Period and Magnitude -->

1. **On Initialised Effect** finds the owner's **Chaos Wheeled Vehicle Movement Component** with **Get Component by Class** and stores it in **Vehicle Movement**.
2. **Received Tick** smooths **Get Target Load** into **Smoothed Load** with **FInterp To**, at **Load Interp Speed**. Smoothing stops wheels skipping over bumps from making the buzz stutter.
3. **Get Vibration Period** lerps from **Min Frequency Hz** at idle to **Max Frequency Hz** at the redline, using **Get Engine Rpm Fraction**, and returns 1 ÷ frequency. Most wheel motors can't reproduce much above 60–80 Hz, so keep the maximum below that.
4. **Get Vibration Magnitude** returns RPM fraction × load × **Strength**, where load is lerped from **Idle Load Floor** to 1 by **Smoothed Load**. The floor keeps some vibration when the engine has no load. Keep **Strength** low, around 0.05–0.1, because this effect runs all the time.

An engine only works hard when its torque reaches the ground. **Get Target Load** accounts for that:

<!-- IMG: force-feedback-target-load.png — Get Target Load: throttle × grounded drive fraction, or zero in neutral -->

- The throttle, clamped to 0..1, is multiplied by **Get Grounded Drive Fraction**.
- In neutral (**Get Current Gear** is 0) the load is 0, however hard the throttle is pressed.

<!-- IMG: force-feedback-grounded-drive-fraction.png — Get Grounded Drive Fraction loops over the wheels and divides the grounded drive torque by the total -->

**Get Grounded Drive Fraction** loops over every wheel with **Get Wheel State** and **Break Wheel Status**. It adds each wheel's absolute **Drive Torque** to a total, and to a grounded total when the wheel is **In Contact**, then returns grounded ÷ total. Weighting by drive torque means undriven wheels count for nothing, so a rear-wheel-drive car with its front wheels in the air still counts as fully loaded. With no drive torque at all, it returns 1. The fraction shows in the overlay as **Grounded**.

The starter kit's C++ `UEngineVibration` uses the same grounded and neutral checks, plus the engine's torque curve.

[Effect Types](Effect-Types) describes every field and gives starting values.

## Device controls and limits

From **Get Joystick Haptic Device Manager**, use **Set Gain**, **Set Auto Center**, **Pause Device**, **Unpause Device** and **Stop All Effects** for device-wide control. These affect other users of the same device as well. Check support in **Get Joystick Info → Haptic**.

**Get Max Num Effects** is the number of effects a device can store; **Get Max Num Effects Playing** is its simultaneous playback limit. Each component only counts its own allocations, so several components can still compete for slots.

On Windows, a finite effect's duration multiplied by its iterations is limited by the driver's 32-bit microsecond representation, about 4294.967 seconds total. The plugin clamps finite iteration counts to fit. For continuous feedback, use **Infinite Iterations** and stop explicitly. See [Effect Types](Effect-Types#duration-and-iterations).
