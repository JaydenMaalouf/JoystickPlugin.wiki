# Device Profiles

Device Profiles are pre-configured input mappings that automatically apply optimal settings for specific joystick and controller models. This system eliminates the need for manual configuration and ensures consistent, accurate input handling across different devices.

## Overview

The Joystick Plugin includes a **profiles system** that automatically loads device configurations from `.ini` files in the `Profiles` folder. When a compatible device is detected, the plugin automatically applies the appropriate profile settings, including:

- **Axis remapping** (input/output ranges, inversion)
- **Button display names** (user-friendly labels)
- **Input calibration** (offset, inversion, reranging)

Profiles are loaded automatically at plugin startup and take precedence over default settings, but can be overridden by user-configured settings in Project Settings.

## How It Works

### Automatic Profile Loading

1. On plugin initialization, the system scans the `Profiles` folder for `.ini` files
2. Each profile file is parsed and loaded into memory
3. When a device is connected, the plugin matches it to a profile using:
   - **DeviceHash** (preferred method) - A unique hash based on device vendor, product, and version
   - **ProductGUID** (legacy method) - The device's product GUID

### Profile Matching Priority

The plugin checks configurations in the following order:

1. **User-configured Device Configurations** (in Project Settings)
2. **Profile Configurations** (from `.ini` files in the Profiles folder)
3. **Default settings** (if no match is found)

This means users can override profile settings if needed, but profiles provide sensible defaults out of the box.

## Profile File Format

Profile files are standard INI configuration files with the following structure:

### Device Identification

```ini
[Joystick]
DeviceHash = CD0CBE85
```

Or for legacy devices:

```ini
[Joystick]
ProductGUID = DB1800030000044F0000B66E00000000
```

### Axis Properties

Configure axis behavior using `[AxisProperties_N]` sections where `N` is the axis index (0-based):

```ini
[AxisProperties_1]
InvertInput = true
DisplayName = Throttle
InputRangeMin = 1.0
InputRangeMax = -1.0
```

**Available Axis Properties:**

- `DisplayName` - Custom display name for the axis
- `InvertInput` - Invert the input values (true/false)
- `InputOffset` - Add an offset to input values (float)
- `InputRangeMin` - Minimum input value (float)
- `InputRangeMax` - Maximum input value (float)
- `OutputRangeMin` - Minimum output value (float)
- `OutputRangeMax` - Maximum output value (float)
- `InvertOutput` - Invert the output values (true/false)

### Button Properties

Configure button behavior using `[ButtonProperties_N]` sections where `N` is the button index (0-based):

```ini
[ButtonProperties_4]
DisplayName = Paddle Shift Up

[ButtonProperties_5]
DisplayName = Paddle Shift Down
```

**Available Button Properties:**

- `DisplayName` - Custom display name for the button
- `InvertOutput` - Invert the button output (true/false)

### Complete Example

Here's a complete example profile for a racing wheel:

```ini
[Joystick]
DeviceHash = CD0CBE85

[ButtonProperties_4]
DisplayName = Paddle Shift Up

[ButtonProperties_5]
DisplayName = Paddle Shift Down

[AxisProperties_1]
InvertInput = true
DisplayName = Throttle

[AxisProperties_4]
InvertInput = true
DisplayName = Brake

[AxisProperties_5]
InvertInput = true
DisplayName = Clutch
```

## Creating a Profile

### Step 1: Identify Your Device

1. Connect your device to your computer
2. Open your Unreal Engine project
3. Navigate to **Project Settings** → **Plugins** → **Joystick Input**
4. Find your device in the **Devices** list
5. Note the **Device Hash** (or Product GUID for older devices)

### Step 2: Create the Profile File

1. Navigate to `JoystickPlugin/Profiles/` in your project
2. Create a new `.ini` file named after your device (e.g., `LogitechG920.ini`)
3. Add the `[Joystick]` section with your device identifier:

```ini
[Joystick]
DeviceHash = YOUR_DEVICE_HASH_HERE
```

### Step 3: Configure Axes and Buttons

1. Test your device and identify which axes/buttons need configuration
2. Add `[AxisProperties_N]` and `[ButtonProperties_N]` sections as needed
3. Configure the properties based on your device's behavior

### Step 4: Test and Refine

1. Restart your Unreal Engine project (profiles are loaded at startup)
2. Test the device to ensure mappings are correct
3. Adjust the profile as needed

## Publicly Maintained Profile Repository

**The intent is to maintain a publicly accessible repository of device profiles** that can be shared and contributed to by the community. This will allow:

- **Community Contributions** - Users can submit profiles for their devices
- **Automatic Updates** - Profiles can be updated and distributed with plugin releases
- **Comprehensive Coverage** - Support for a wide range of devices without manual configuration
- **Quality Assurance** - Profiles can be tested and validated by the community

### Contributing Profiles

If you've created a profile for your device, consider contributing it to the project:

1. Test your profile thoroughly with your device
2. Ensure the profile follows the standard format
3. Submit a pull request or issue with your profile file
4. Include information about your device model and any special considerations

### Profile Naming Convention

When creating profiles, use descriptive names that include:

- Manufacturer name
- Device model
- Variant (if applicable)

Examples:

- `FanatecCSLDD.ini`
- `ThrustmasterT300RS.ini`
- `LogitechG920.ini`

## Profile Location

Profiles are stored in:

```
JoystickPlugin/Profiles/*.ini
```

This folder is included with the plugin and profiles are automatically packaged with your project.

## Troubleshooting

### Profile Not Loading

- Ensure the file has a `.ini` extension
- Check that the file is in the `Profiles` folder (not a subfolder)
- Verify the INI file format is correct (no syntax errors)
- Check the Output Log for profile loading messages

### Profile Not Matching

- Verify the DeviceHash or ProductGUID matches your device exactly
- Check that you're using the correct identifier type (DeviceHash is preferred)
- Ensure there are no typos in the identifier

### Profile Settings Not Applying

- Remember that user-configured settings in Project Settings take precedence
- Clear any existing device configurations in Project Settings to use profile defaults
- Restart the project after creating/modifying profiles (they load at startup)

## See Also

- [Usage Guide](Usage) - Learn how to use joystick inputs in your project
- [Setup Guide](Setup) - Initial plugin setup and configuration
