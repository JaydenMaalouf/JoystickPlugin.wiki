# Joystick Input Selector

The Joystick Input Selector is a UMG widget that allows users to bind joystick inputs (buttons, axes, hats, etc.) to game actions. It provides an intuitive interface for selecting joystick keys, with special handling for analog axes that require movement detection.

## Overview

The `UJoystickInputSelector` widget is a Blueprintable UMG widget that extends `UWidget`. It provides a button-like interface that, when clicked, enters a "selection mode" where it listens for input from joystick devices. Once an input is detected, it fires delegates to notify of the selected key.

## Adding to Your UI

### In Blueprint

1. In your UMG Widget Designer, locate the **Palette** panel
2. Under the **Advanced** category, find **Joystick Input Selector**
3. Drag it into your widget hierarchy
4. Configure the properties in the **Details** panel

### In C++

```cpp
UJoystickInputSelector* InputSelector = CreateWidget<UJoystickInputSelector>(GetWorld(), UJoystickInputSelector::StaticClass());
// Configure properties
InputSelector->SetAllowAxisKeys(true);
InputSelector->SetAllowButtonKeys(true);
// Add to your widget hierarchy
```

## Properties

### Key Selection Options

- **Allow Button Keys** (`bAllowButtonKeys`): When enabled, allows binding to button inputs
- **Allow Axis Keys** (`bAllowAxisKeys`): When enabled, allows binding to analog axis inputs
- **Allow Gamepad Keys** (`bAllowGamepadKeys`): When enabled, allows binding to standard gamepad inputs
- **Allow Non-Gamepad Keys** (`bAllowNonGamepadKeys`): When enabled, allows binding to non-gamepad inputs (keyboard, mouse, etc.)
- **Allow Joystick Keys** (`bAllowJoystickKeys`): When enabled, allows binding to joystick-specific inputs
- **Allow Modifier Keys** (`bAllowModifierKeys`): When enabled, allows modifier keys (Ctrl, Alt, Shift) to be included in the input chord

### Axis Selection Settings

- **Min Range Offset** (`MinRangeOffset`): Offset value for detecting minimum axis range
- **Max Range Offset** (`MaxRangeOffset`): Offset value for detecting maximum axis range
- **Axis Selection Timeout** (`AxisSelectionTimeout`): Maximum time (in seconds) allowed between moving an axis to min and max positions (default: 2.5 seconds)
- **Dead Zone** (`DeadZone`): Dead zone percentage to avoid unintentional axis mapping (default: 0.05)

### Appearance

- **Widget Style**: The button style used for the selector
- **Text Style**: The text style for displaying the selected key
- **Margin**: Padding around the text
- **Key Selection Text**: Text displayed while waiting for input (default: "...")
- **No Key Specified Text**: Text displayed when no key is bound (default: "Empty")

### Escape Keys

- **Escape Keys** (`EscapeKeys`): Array of keys that will cancel selection when pressed (default includes `Gamepad_Special_Right`)

## How It Works

### Button Selection

1. User clicks the widget to enter selection mode
2. Widget displays the "Key Selection Text" (default: "...")
3. User presses a button on their joystick
4. Widget captures the input and fires the `OnKeySelected` delegate
5. Selection mode exits and the selected key is displayed

### Axis Selection

Axis selection is more complex because axes are analog inputs that can be at any position:

1. User clicks the widget to enter selection mode
2. User moves the axis to its **minimum** position (or 0.0 if no custom range is configured)
3. User then moves the axis to its **maximum** position (or 1.0 if no custom range is configured)
4. Both movements must occur within the `AxisSelectionTimeout` period
5. Widget detects the min→max or max→min movement pattern
6. Widget fires the `OnAxisSelected` delegate
7. Selection mode exits and the selected axis key is displayed

> 📘 **Note:** The axis selection requires moving the axis through its full range. This prevents accidental axis bindings when the user is trying to select a button.

## Events/Delegates

### OnKeySelected

Fired when a button or non-axis input is selected.

**Signature:** `FOnKeySelected(SelectedKey: FInputChord)`

**Usage in Blueprint:**

- Right-click the widget → **Add Event** → **On Key Selected**
- The `SelectedKey` parameter contains the `FInputChord` with the selected input

**Usage in C++:**

```cpp
InputSelector->OnKeySelected.AddDynamic(this, &AMyClass::HandleKeySelected);

void AMyClass::HandleKeySelected(FInputChord SelectedKey)
{
    // Handle the selected key
}
```

### OnAxisSelected

Fired when an axis input is selected.

**Signature:** `FOnAxisSelected(SelectedAxis: FInputChord)`

**Usage in Blueprint:**

- Right-click the widget → **Add Event** → **On Axis Selected**
- The `SelectedAxis` parameter contains the `FInputChord` with the selected axis

**Usage in C++:**

```cpp
InputSelector->OnAxisSelected.AddDynamic(this, &AMyClass::HandleAxisSelected);

void AMyClass::HandleAxisSelected(FInputChord SelectedAxis)
{
    // Handle the selected axis
}
```

### OnIsSelectingChanged

Fired when the selection mode starts or stops.

**Signature:** `FOnIsSelectingChanged()`

This is useful for:

- Disabling other UI elements while selection is active
- Showing/hiding instructional text
- Preventing other input handling during selection

## Functions

### Setting the Selected Key

```cpp
void SetSelectedKey(const FInputChord& InSelectedKey);
```

Programmatically set the selected key. This is useful for:

- Loading saved key bindings
- Setting default bindings
- Resetting the selector

### Getting Selection State

```cpp
bool GetIsSelectingKey() const;
```

Returns `true` if the widget is currently in selection mode, `false` otherwise.

### Configuration Functions

All the key selection properties can be set programmatically:

```cpp
void SetAllowAxisKeys(bool bInAllowAxisKeys);
void SetAllowButtonKeys(bool bInAllowButtonKeys);
void SetAllowGamepadKeys(bool bInAllowGamepadKeys);
void SetAllowNonGamepadKeys(bool bInAllowNonGamepadKeys);
void SetAllowJoystickKeys(bool bInAllowJoystickKeys);
void SetAllowModifierKeys(bool bInAllowModifierKeys);
void SetMinRangeOffset(float InMinRangeOffset);
void SetMaxRangeOffset(float InMaxRangeOffset);
void SetAxisSelectionTimeout(float InAxisSelectionTimeout);
void SetDeadZone(float InDeadZone);
void SetEscapeKeys(const TArray<FKey>& InKeys);
```

## Usage Examples

### Basic Button Binding

```cpp
// In your widget class
UJoystickInputSelector* JumpButtonSelector;

// In your setup function
JumpButtonSelector->SetAllowButtonKeys(true);
JumpButtonSelector->SetAllowAxisKeys(false);
JumpButtonSelector->SetAllowGamepadKeys(false);
JumpButtonSelector->SetAllowNonGamepadKeys(false);
JumpButtonSelector->SetAllowJoystickKeys(true);

JumpButtonSelector->OnKeySelected.AddDynamic(this, &UMyWidget::OnJumpButtonSelected);
```

### Axis Binding for Steering

```cpp
UJoystickInputSelector* SteeringAxisSelector;

SteeringAxisSelector->SetAllowButtonKeys(false);
SteeringAxisSelector->SetAllowAxisKeys(true);
SteeringAxisSelector->SetAllowGamepadKeys(false);
SteeringAxisSelector->SetAllowNonGamepadKeys(false);
SteeringAxisSelector->SetAllowJoystickKeys(true);
SteeringAxisSelector->SetAxisSelectionTimeout(3.0f); // Give more time for steering wheel movement

SteeringAxisSelector->OnAxisSelected.AddDynamic(this, &UMyWidget::OnSteeringAxisSelected);
```

### Clearing a Binding

Users can clear a binding by:

- Right-clicking the widget (when not in selection mode)
- Pressing the escape key (gamepad face button left by default) when the widget has focus

## Best Practices

1. **Restrict Input Types:** Only allow the input types you need. For example, if binding a button action, disable axis keys to prevent confusion.

2. **Adjust Timeout for Axes:** For devices like steering wheels that require large movements, increase the `AxisSelectionTimeout` to give users more time.

3. **Provide Feedback:** Use the `OnIsSelectingChanged` event to show instructional text or highlight the widget when selection is active.

4. **Handle Escape:** Make sure users know they can cancel selection by pressing Escape or the configured escape keys.

5. **Save Bindings:** Store the `SelectedKey` value (from the `FInputChord`) and restore it when the UI is reopened.

## Technical Notes

- The widget uses Unreal's input system and works with the Joystick Plugin's input device abstraction
- Axis selection uses a time-based detection system to identify when an axis has been moved through its full range
- The widget respects the dead zone settings from `UJoystickInputSettings` for axis properties
- Selection mode captures all input events to prevent other UI elements from interfering
- The widget automatically handles focus management during selection mode
