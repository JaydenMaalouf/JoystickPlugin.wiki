# Joystick Plugin

Joystick Plugin adds joysticks, steering wheels, pedals, flight sticks and other HID game controllers to Unreal Engine as native input devices, with full force feedback support. It is built on SDL3 and plugs straight into Unreal's input system, so every axis, button, hat and ball shows up as a regular `FKey` you can bind with Enhanced Input.

<!-- IMG: home-hero.png — Joystick Viewer showing a connected wheel with live axis data -->

Questions or bugs? [Create an issue](https://github.com/JaydenMaalouf/JoystickPlugin/issues/new).

## Features

- **Native input keys.** Every device input is registered as an Unreal key, so it works with Enhanced Input, the legacy input system and UMG.
- **Hot plugging.** Devices can be connected and disconnected at runtime, with events for both.
- **Player mapping.** Choose which device belongs to which local player.
- **Axis and button configuration.** Invert, remap ranges, rename and change how each input behaves, in Project Settings or at runtime.
- **Device profiles.** Ship ready-made configurations for specific hardware as `.ini` files.
- **Force feedback.** Constant, ramp, periodic, condition (spring, damper, inertia, friction), left/right and custom effects, grouped in Data Assets and triggered by name or Gameplay Tag.
- **Haptic Effect Editor.** Design and preview force feedback effects on your device inside the editor.
- **Rumble, LEDs and sensors.** Rumble motors, trigger rumble, LED colour, gyroscope and accelerometer, where the hardware supports them.
- **Input Selector widget.** A ready-made UMG widget for in-game key rebinding.
- **Debugging tools.** Joystick Viewer, on-screen overlays and console commands.

Supports Unreal Engine 4.27 to latest.

## Documentation

### Getting started

- [Installation](Installation): download, install and enable the plugin
- [Getting Started](Getting-Started): your first joystick input in Blueprint

### Input

- [Settings](Settings): every project setting
- [Device Configuration](Device-Configuration): axis and button remapping
- [Profiles](Profiles): per-device configuration files and runtime changes
- [Input Selector](Input-Selector): in-game rebinding widget

### Force feedback

- [Force Feedback](Force-Feedback): the component, Effect Groups and ticking
- [Effect Types](Effect-Types): every effect and its settings
- [Haptic Effect Editor](Haptic-Effect-Editor): designing effects in the editor

### Reference

- [Blueprint API](Blueprint-API): Subsystem, Profile Manager and Haptic Device Manager nodes
- [Events](Events): device and force feedback events
- [Debugging](Debugging): Joystick Viewer, overlays and console commands
- [Troubleshooting](Troubleshooting): common problems
