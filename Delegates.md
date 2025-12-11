# Delegates

The plugin has several delegates exposed to help developers implement event-driven gameplay. These delegates are available through the `UJoystickSubsystem`.

## Subsystem Delegates

### JoystickSubsystemReady

This delegate is used to let a developer know when the Joystick subsystem is ready to send events to the Engine. Before this delegate is called, no inputs will be processed.

![](https://user-images.githubusercontent.com/7008565/148010821-b7799725-1db1-4d81-a379-5ee557be0bfa.png)

**Usage:**

- Subscribe to this delegate to ensure the joystick system is fully initialized before attempting to use joystick inputs
- This is particularly important when accessing joystick functionality early in the game lifecycle

### JoystickPluggedIn

This fires when a joystick has been plugged in and is registered by the plugin as a valid device.

![image](https://user-images.githubusercontent.com/7008565/187139131-96bec814-afa5-4bca-a48a-44505bb58f78.png)

**Usage:**

- Detect when new devices are connected
- Automatically assign devices to players
- Update UI to reflect available devices

### JoystickUnplugged

This is fired when a valid joystick has been unplugged.

![image](https://user-images.githubusercontent.com/7008565/187139203-a24b0f71-86d5-4637-93cd-970b31231d13.png)

**Usage:**

- Handle device disconnection gracefully
- Reassign player controllers if needed
- Update UI to reflect device availability

