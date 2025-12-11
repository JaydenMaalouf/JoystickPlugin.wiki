# Force Feedback

## Introduction

Force Feedback Effects are exposed as UObjects to allow developers to easily define effects. The ideal way to manage these effects is to utilise the `JoystickForceFeedbackEffectComponent`.

The component has pre-defined functions that handle the lifetime of your effect (spawning, initialising, updating, starting and stopping).

Alternatively, effect objects are Blueprintable and have their own Tick, such that you can extend the effect to control its own data.

For detailed information about each effect type and their use cases, see the [Effects](Effects) documentation.

## Creating Force Feedback Effects

1. Within your **Content Browser**, click **Add/Import**
2. Then click **Blueprint Class**

![](https://user-images.githubusercontent.com/7008565/148008963-d6343579-20d9-4592-8d0e-0f947b398d06.png)

3. In the search bar, type `ForceFeedback` and choose your effect type

![](https://user-images.githubusercontent.com/7008565/148009077-abf673e0-ccbe-40e5-8fdc-753b9afbdc5f.png)

4. Name your asset and save
5. From here you can override the Effect Data, as well as override some functions exposed to the effect itself

![](https://user-images.githubusercontent.com/7008565/148010442-97b887f6-1fa0-4d0a-95f3-791a701a4ef0.png)

## Spawning Force Feedback Effects Manually

> ℹ️ **Note**  
> If you're using a Force Feedback Component, this is already handled by the component.

Sometimes during gameplay you may want to spawn an effect from an event. You can achieve this within the Joystick Plugin by constructing the effect type with `Auto Start` and `Auto Init` enabled.

![image](https://user-images.githubusercontent.com/7008565/187139584-3f550b6f-fee3-4d3f-acea-b1da87f712a4.png)
