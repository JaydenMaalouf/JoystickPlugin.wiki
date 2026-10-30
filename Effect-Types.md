# Effect Types

Effects are configured through their **Effect Data**. Create an instanced effect in an [Effect Group](Force-Feedback#create-an-effect-group), or derive a Blueprint class from the effect type. The device must support that type; check **Get Joystick Info → Haptic** or `Joystick.List`.

## Constant

**Force Feedback Effect Constant** pushes in a fixed direction. **Effect Level** is -1..1, default 1. A negative level reverses the force. It also has Direction, Duration, Replay and Envelope blocks.

For a short impact, start with **Effect Level** 0.1, **Duration** 0.1 seconds, one iteration, and an entry with **Auto Start** off. Tune the direction on your device before connecting it to collisions. To scale the jolt by how hard the vehicle was hit, see [Trigger an impact](Force-Feedback#trigger-an-impact).

## Ramp

**Force Feedback Effect Ramp** changes linearly from **Ramp Start** to **Ramp End** over its duration. Both are -1..1; defaults are -1 and 1. It also has Direction, Duration, Replay and Envelope blocks.

For a gradually increasing force, use Ramp Start 0 and Ramp End 0.1 over 1 second.

## Periodic

**Force Feedback Effect Periodic** repeats a waveform.

| Field | Range / default | Meaning |
|---|---|---|
| Effect Type | Sine (default), Triangle, Sawtooth Up, Sawtooth Down, Square | Wave shape. |
| Period | 0..32.767 seconds; default 0.2 | Time for one cycle. A 0.05-second period is 20 Hz. Use a positive value. |
| Magnitude | -1..1; default 1 | Wave amplitude. |
| Offset | -1..1; default 0 | Shift the waveform above or below zero. |
| Phase | 0..360 degrees; default 0 | Position in the waveform at the start. |

It also has Direction, Duration, Replay and Envelope blocks. For engine vibration, try Sine, Magnitude 0.05 and Period 0.05 seconds, then vary the period with engine speed, as the [engine vibration example](Force-Feedback#engine-vibration) does. Periodic phase is in degrees; direction angles use different units, described below.

## Condition

**Force Feedback Effect Condition** lets the device calculate a force from its own movement. Choose **Effect Type**: **Spring** (position), **Damper** (velocity), **Inertia** (acceleration) or **Friction** (resistance to motion).

Every field below is a vector, with X, Y and Z controlling separate device axes. All default to zero, so a default condition produces no force.

| Field | Range per axis | Purpose |
|---|---|---|
| Left Coefficient / Right Coefficient | -1..1 | Response slope on the negative / positive side. |
| Left Sat / Right Sat | 0..1 | Maximum magnitude on each side. |
| Dead Zone | 0..1 | Region around the centre with no response. |
| Center | -1..1 | Offset of the centre point. |

It has Direction, Duration and Replay blocks, without an envelope.

For a gentle centring spring on a one-axis wheel, try **Steering Axis** direction, Spring type, X coefficients 0.1 on both sides, X saturation 0.1 on both sides, and a small X dead zone. Leave Y and Z zero. Set Infinite Duration for a continuous spring. If it pushes away from the centre, check your device's [force feedback corrections](Profiles#forcefeedbackproperties) before increasing strength. Driver conventions vary.

For a damper, select Damper and use small coefficients and nonzero saturation on the steering axis. It should resist motion rather than pull towards a fixed position.

The device calculates condition forces from the wheel's own movement, so a fixed spring or damper already reacts to the player. To change the feel with the game, such as stiffening with speed, update the coefficients from **Received Tick**. See [Dynamic effects](Force-Feedback#dynamic-effects).

## Left/right

**Force Feedback Effect Left Right** drives two vibration motors. **Large Magnitude** and **Small Magnitude** are both 0..1 and default to 1. It has a Duration block, without Direction, Replay or Envelope blocks.

This is a haptic effect type. Devices with ordinary joystick rumble may instead need the Haptic Device Manager's **Play Rumble** API.

## Custom

**Force Feedback Effect Custom** sends raw samples to a device that supports custom effects. It doesn't combine other effect objects.

| Field | Meaning |
|---|---|
| Channels | Number of channels, stored as an unsigned byte. |
| Period | Sample interval in seconds, exposed as 0..1; use a positive value. |
| Samples | Number of samples per channel, 0..65535. |
| Data | Interleaved sample values, 0..32767. Supply Channels × Samples values. |

Missing sample values are filled with zero; excess values are ignored. It also has Direction, Duration, Replay and Envelope blocks. Custom effects aren't editable in the Haptic Effect Editor.

## Direction

| Direction Type | Direction encoding |
|---|---|
| Cartesian (default) | Whole-number X, Y and Z positions. Only their ratio matters; default `(1, 0, 0)`. |
| Polar | X is an angle in hundredths of a degree, 0..36000, clockwise from North. East is 9000. Y and Z are unused. |
| Spherical | X is an angle in hundredths of a degree, 0..36000, from `(1, 0)` towards `(0, 1)`. Y is elevation, -9000..9000. Z is unused. |
| Steering Axis | Uses the device's steering axis; the Direction vector is hidden. |

The perceived direction depends on device axes and driver support. Confirm the sign with a small force.

## Duration and iterations

**Duration Data → Duration** is seconds, from 0.001 to 4294.967, default 1. **Infinite Duration** requests an unbounded duration. Zero isn't the infinite-duration switch.

At the effect level, **Iterations** defaults to 1. **Infinite Iterations** repeats until stopped. A start delay occurs before playback; finite playback lasts delay + duration × the accepted iteration count. The plugin's completion tracking runs on effect ticks; see [Force Feedback](Force-Feedback#effect-lifecycle).

On Windows, finite duration × iterations must fit within about 4294.967 seconds. The plugin clamps the iteration count to the platform limit. Use Infinite Iterations and an explicit stop for long-running feedback. An infinite-duration effect doesn't need repeated finite iterations.

## Replay

**Delay** waits before the effect begins; **Retrigger Delay** is the minimum device-side interval between triggers. Both use seconds, range 0..32.767, default 0. Calling Start Effect on an effect already reported as playing doesn't restart it. Stop it first when a fresh start is required.

## Envelope

**Attack Duration** and **Fade Duration** are seconds, range 0..32.767. **Attack Level** and **Fade Level** are 0..1. All default to zero. An envelope shapes the beginning and end of an effect; keep its timing within the effect duration for predictable results.

Use the [Haptic Effect Editor](Haptic-Effect-Editor) to inspect waveforms and preview supported effects.
