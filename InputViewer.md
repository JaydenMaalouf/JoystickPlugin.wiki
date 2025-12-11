# Joystick Input Viewer

The Joystick Input Viewer is an editor-only debugging tool that provides real-time visualization of all joystick inputs. This tool is invaluable for testing and debugging joystick configurations, verifying input mappings, and understanding how your joystick device communicates with Unreal Engine.

## Opening the Viewer

The Joystick Input Viewer can be opened like so:

- Navigate to **Edit → Project Settings**
- Go to **Plugins → Joystick Input**
- Click the **"Open Joystick Viewer"** button

## Features

### Device Selection

At the top of the viewer, you'll find a dropdown menu labeled **"Select Device:"** that lists all currently connected joystick devices. The viewer automatically:

- Updates the list when devices are plugged in or unplugged
- Selects the first available device by default
- Refreshes the display when switching between devices

### Real-Time Input Visualization

The viewer displays all input types supported by your joystick device:

#### Axis Bars

- Horizontal bars showing the current value of each axis
- Each bar displays the axis index and the corresponding input key name
- Values update in real-time as you move sticks, triggers, or other analog controls
- The bars visually represent the axis value from minimum to maximum range

#### Button Boxes

- Visual indicators for each button on the device
- Buttons light up or change appearance when pressed
- Each button displays its index and the corresponding input key name
- Organized in a wrap box layout that adapts to the window size

#### Hat Switches

- Circular or directional indicators showing hat switch positions
- Displays the current direction (up, down, left, right, and combinations)
- Shows both X and Y axis key names for the hat switch
- Updates instantly when the hat position changes

#### Ball Switches (Trackballs)

- Visual representation of trackball or ball input devices
- Shows the current position and movement of ball inputs
- Each ball switch displays its index

## How It Works

The Joystick Input Viewer:

1. **Subscribes to Events:** The viewer automatically listens to `JoystickPluggedIn` and `JoystickUnplugged` delegates from the `JoystickSubsystem` to stay synchronized with device connections.

2. **Real-Time Updates:** The viewer uses the `Tick` function to continuously poll the selected joystick's state and update all visual elements.

3. **Dynamic Widget Creation:** When a device is selected, the viewer queries the device state and creates appropriate widgets for each input type (axes, buttons, hats, balls).

4. **Automatic Cleanup:** When devices are unplugged, the viewer automatically removes them from the list and switches to another device if the currently selected one is disconnected.

## Use Cases

- **Testing Input Mappings:** Verify that your joystick inputs are correctly mapped to Unreal Engine input keys
- **Debugging Configuration Issues:** Identify which inputs are being detected and their current values
- **Device Verification:** Confirm that all buttons, axes, and other inputs are being recognized by the plugin
- **Range Testing:** Observe the actual value ranges produced by your device's analog inputs
- **Development Workflow:** Quickly test joystick functionality without needing to run the game

## Technical Details

- **Editor-Only:** This tool is only available in the Unreal Editor and is not included in shipping builds
- **Slate Widget:** Built using Unreal's Slate UI framework
- **Subsystem Integration:** Directly interfaces with the `UJoystickSubsystem` to query device states
- **Thread-Safe:** All updates occur on the main game thread during the widget's tick

## Notes

> ℹ️ **Performance:** The viewer updates every frame, so having it open may have a minor impact on editor performance. This is typically negligible for development purposes.

> 📘 **Multiple Devices:** If you have multiple joysticks connected, you can switch between them using the device dropdown to view each device's inputs independently.
