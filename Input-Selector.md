# Input Selector

**Joystick Input Selector** is a UMG widget for choosing a key at runtime. It supports joystick axes and buttons, keyboard, mouse and gamepad inputs, and optional modifier chords. The widget selects a key; your menu applies that key to an input mapping.

## Add a selector

1. Open your Widget Blueprint in the Designer.
2. Find **Joystick Input Selector** in the Palette and add it to the hierarchy.
3. Set **Allowed Input Types** and **Allowed Key Types** in Details.
4. Bind **On Key Selected** in the Graph.

`UJoystickInputSelector` derives from `UUserWidget`. Use **Set Selected Key** to display an existing binding when the menu opens.

## Input filters

Both filters are bitmasks; you can enable several options together.

| Property | Options | Default |
|---|---|---|
| Allowed Input Types | Keyboard, Mouse, Gamepad, Joystick | Keyboard, Gamepad and Joystick |
| Allowed Key Types | Button, Axis, Modifier | Button and Axis |

For a steering binding, allow **Joystick** and **Axis**. For a gear-change binding, allow **Joystick** and **Button**. **Modifier** allows keys such as Shift to participate in the selected `FInputChord`.

The setters are **Set Input Selection Type** and **Set Key Selection Type**. There are no `SetAllowAxisKeys` or `SetAllowButtonKeys` functions.

## Selecting an axis

Click the selector, move the control to one end of its range, then to the other. Either direction works. Moving it slightly around the centre won't select it.

| Property | Default | Purpose |
|---|---|---|
| Use Axis Properties | On | Use the configured output range when an axis configuration exists. Otherwise use Min Range and Max Range. |
| Min Range / Max Range | 0 / 1 | Detection range when configured properties aren't used or aren't available. For an unconfigured -1..1 axis, set these to -1 and 1. |
| Min Range Offset / Max Range Offset | 0 / 0 | Move the detection endpoints inward when hardware cannot quite reach them. For -1..1, try +0.05 and -0.05. |
| Axis Selection Timeout | 5 seconds | Time allowed to travel from the first endpoint to the opposite endpoint. Expiry resets the attempt; selection remains active. |
| Dead Zone | 0.05 | Tolerance used when deciding whether an endpoint has been reached. |

The selector receives remapped axis values. Make sure its detection range matches the values shown in the [Joystick Viewer](Debugging#joystick-viewer).

## Events and cancellation

| Event | Parameter | Use |
|---|---|---|
| On Key Selected | Selected Key (`FInputChord`) | Apply or validate the new binding. Break the chord to read its Key and modifier flags. |
| On Is Selecting Changed | Selecting (`bool`) | Show instructions while selecting and restore the normal menu afterwards. |

The default cancellation keys are **Escape** and **Gamepad Special Right**. Set a different list with **Set Escape Keys**. **Get Is Selecting Key** reports the current selection state.

Appearance is controlled by **Style**, **Text Style** and **Margin**. **Key Selection Text** defaults to `...`; **No Key Specified Text** defaults to `Empty`.

## Example: a rebind row

The starter kit includes `Content/WikiExamples/InputSelector/WBP_JoystickRebindRow`, using Enhanced Input User Settings. Enable **Project Settings → Engine → Enhanced Input → Enable User Settings**. Give the relevant action mapping a unique player-mappable name, register its mapping context with that local player's user settings, and create the row with an **Owning Player**. Set the row's **Mapping Name** to that same name and **Display Name** to the label you want. The example edits the first key slot.

<!-- IMG: input-selector-rebind-graph.png — On Key Selected maps the chosen key through Enhanced Input User Settings and saves it -->

1. **Construct** calls **Refresh Selected Key**, which finds the current mapping in the active key profile and displays its key.
2. **On Key Selected** breaks the input chord, builds **Map Player Key Args** using Mapping Name and the selected key, calls **Map Player Key**, then **Save Settings**.
3. **On Is Selecting Changed** switches the label between Display Name and instructions for selecting a button or axis.

The owning player, enabled user settings and registered mapping are prerequisites. When adapting the row, validate these and handle **Map Player Key → Failure Reason** in your menu. The example doesn't resolve conflicts between actions or implement modifier chords.

For a menu that edits a runtime Input Mapping Context directly, use this flow:

1. Give the row the action being rebound and its current key. Call **Set Selected Key** with that key.
2. On **On Is Selecting Changed**, use **Selecting** to show “Move the control through its full range” or “Press a button”.
3. On **On Key Selected**, break **Selected Key**, validate its **Key**, and pass it to the owning menu.
4. In the menu, replace the intended mapping for that action in your runtime Input Mapping Context, then request a rebuild through the Enhanced Input Local Player Subsystem. Keep any required modifiers, such as pedal conversion or steering inversion.
5. Save the binding with your game's settings system and restore it when the menu or game opens again.

For player-mappable Enhanced Input actions, use your engine version's Enhanced Input User Settings workflow instead of editing a shared mapping asset. The selector doesn't persist bindings, resolve conflicts, or translate chord modifiers into Enhanced Input triggers for you.

## C++ filters

```cpp
#include "Widgets/JoystickInputSelector.h"
#include "Data/InputSelectorTypes.h"
#include "Data/KeySelectorTypes.h"

UJoystickInputSelector* Selector = CreateWidget<UJoystickInputSelector>(
    GetWorld(), UJoystickInputSelector::StaticClass());
Selector->SetInputSelectionType(static_cast<int32>(EInputSelectorTypes::Joystick));
Selector->SetKeySelectionType(static_cast<int32>(EKeySelectorTypes::Axis));
Selector->SetUseAxisProperties(false);
Selector->SetMinRange(-1.0f);
Selector->SetMaxRange(1.0f);
```

See [Getting Started](Getting-Started) for the input mapping setup and [Device Configuration](Device-Configuration) for axis ranges.
