# Effects

This page details each force feedback effect type and their potential use cases. Understanding these effects will help you choose the right one for your specific gameplay scenarios.

## Constant Force

Applies a steady force in one direction.

### Usage

- **Steering resistance:** Simulate a car's resistance when turning at high speed
- **Strong wind effects:** Push the car to one side with consistent force

### Parameters

- **Direction:** Specifies the direction of the force (Polar, Cartesian, or Spherical)
- **Level:** Magnitude of the constant force. Range: `-1 to 1` (negative values reverse direction)
- **Length:** Duration in seconds (`0` for infinite)

### Use Case: Steering Resistance

Example values:

- **Direction:** Towards the center axis
- **Level:** `0.25` for moderate resistance
- **Length:** `0.2` for a consistent pull

## Periodic Effects

Periodic effects create oscillating forces in various wave patterns. They share common parameters but produce different sensations based on the wave type.

### Common Parameters

- **Magnitude:** Peak force. Range: `-1 to 1`
- **Offset:** Adjusts the wave baseline. Range: `-1 to 1`
- **Period:** Time in seconds for a full wave cycle (e.g., `0.050` for high-frequency vibrations)
- **Phase:** Starting point in the wave. Range: `0 to 360`
- **Length:** Duration in seconds (`0` for infinite)

### Sine Wave

Creates oscillating forces in a smooth sine wave pattern.

#### Usage

- **Engine vibration:** Simulate the car's engine revs with a subtle, constant vibration
- **Road texture feedback:** Convey a slightly rough road surface

#### Use Case: Engine Vibrations

Example values:

- **Magnitude:** `0.1` for subtle vibrations
- **Offset:** `0` (centered)
- **Period:** `0.070` for a low hum
- **Phase:** `0`

### Square Wave

Alternates between high and low forces abruptly.

#### Usage

- **Rumble strips:** Simulate the bumpy sensation when driving over track edges
- **Collision effects:** Add sharp feedback for smaller impacts

#### Use Case: Rumble Strips

Example values:

- **Magnitude:** `0.35` for a strong rumble
- **Period:** `0.1` for distinct bumps
- **Length:** Matches the time spent on rumble strips

### Triangle Wave

Produces a triangular wave pattern with linear transitions.

#### Usage

- **Gradual road undulations:** Simulate smoother, repeating road bumps or slopes

#### Use Case: Gradual Road Undulations

Example values:

- **Magnitude:** `0.15` for medium bumps
- **Period:** `0.3` for gradual transitions

### Sawtooth Wave

Creates a sawtooth pattern with either gradual increase or decrease followed by a sudden change.

#### Types

- **Sawtooth Up:** Gradual increase followed by a sudden drop
- **Sawtooth Down:** Sudden increase followed by a gradual drop

#### Usage

- **Accelerating up a bumpy hill:** Use Sawtooth Up for repetitive upward resistance
- **Braking downhill with uneven traction:** Use Sawtooth Down for gradual resistance buildup

#### Use Case: Accelerating Up a Bumpy Hill

Example values:

- **Magnitude:** `0.2`
- **Period:** `0.15` for a repetitive effect

## Ramp Force

A force that gradually increases or decreases over time.

### Usage

- **Acceleration feedback:** Gradual force increase as speed builds up
- **Slowing down:** Resistance that decreases as the car comes to a stop

### Parameters

- **Start:** Initial force magnitude. Range: `-1 to 1`
- **End:** Final force magnitude. Range: `-1 to 1`
- **Length:** Duration in milliseconds

### Use Case: Acceleration Feedback

Example values:

- **Start:** `0` (no force initially)
- **End:** `0.35` for strong acceleration
- **Length:** `1` (1 second to ramp up)

## Condition Effects

Alters the force dynamically based on axis positions (e.g., friction, spring, or damper).

### Usage

- **Steering feedback:** Simulate spring-like centering forces when turning the wheel
- **Traction loss:** Reduce steering force when losing grip

### Parameters

- **Direction:** Force direction
- **Center:** Dead zone around the center. Range: `0 to 1`
- **Strength:** Force magnitude. Range: `0 to 1`
- **RightSat / LeftSat:** Maximum force applied on each side. Range: `0 to 1`

### Use Case: Steering Resistance

Example values:

- **Center:** `0.06` for a slight dead zone
- **Strength:** `0.3` for moderate centering
- **RightSat:** `0.45`
- **LeftSat:** `0.45`

## Custom Effects

Allows combining or modifying effects for more complex behaviors.

### Usage

- **Dynamic collisions:** Combine a constant force with a periodic effect for a realistic crash response
- **Simulating terrain transitions:** Blend multiple effects (e.g., sine + condition) for grass or gravel

## Direction Values

When specifying direction for effects, you can use different coordinate systems:

- **Polar:** Angle in degrees from `0` (up)
- **Cartesian:** `[x, y]` components
- **Spherical:** 3D direction specification

## Choosing the Right Effect

Here's a quick reference guide for selecting effects based on common scenarios:

- **Rumble Strips:** Square Wave (Periodic Effect) for sharp, rhythmic feedback
- **Engine Vibrations:** Sine Wave for smooth and consistent vibration
- **Steering Resistance:** Condition Effect (Spring or Damper) for realistic steering feedback
- **Collision Impacts:** Square Wave or a short Constant Force burst
- **Off-road Terrain:** Triangle Wave or Sine Wave to mimic varying terrain roughness
