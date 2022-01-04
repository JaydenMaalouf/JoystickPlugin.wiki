# Inputs

## Binding Inputs

All joysticks are exposed to the built in Input Mappings system within Unreal Engine  
This means you can bind to your joystick easily within the Editor itself  
![](https://user-images.githubusercontent.com/7008565/148001879-f4c98e61-8c40-48f9-94a4-45d3683511f9.png)

> ℹ️ **If your input doesn't show up**:  
You may need to close the Project Settings tab and reopen it!

## Remapping Input Ranges

The Joystick Plugin comes with a pre-built mapping remapping  
This allows Developers to tell the Engine that a specific Axis mapping should read the values produced by the controller in a specific way  
This is handy for Devices that don't map the values between 0 and 1 (or -1 and 1)  

For example, on the Thrustmaster T300RS the Accelerator is mapped between 1 and 0 (1 being not pressed)  
However, the Logitech wheel may map the Accelerator as 0 and 1 (0 being not pressed)  

* In the Project Settings, there is a Plugins section (near the bottom) - there you'll see the Joystick Input category
* In the Joystick Input you'll see the Devices list that the plugin has detected  
![](https://user-images.githubusercontent.com/7008565/148002420-982dd927-f4ee-43fd-83af-2dc4edbbef0e.png)
* Below that you'll see the Device Configurations section  
![](https://user-images.githubusercontent.com/7008565/148002486-89967102-edc4-4174-8d08-50be4f505842.png)
* Under the Axis Properties we can add remappings to adjust how Unreal reads our inputs  
![](https://user-images.githubusercontent.com/7008565/148002728-058cd9df-398d-4d36-9459-cacfc811cc5d.png)
> ℹ️ **Axis Properties correspond to the Axis Index**: *you may need to experiment to determine the correct index*

# Delegates

The plugin has several delegates exposed in a few places to help Developers implement a Event Driven gameplay

## Subsystem Delegates

* **JoystickSubsystemReady**  
This delegate is used to let a Developer know when the Joystick is ready to send events to the Engine  
Before this Delegate is called, no inputs will be processed  
![](https://user-images.githubusercontent.com/7008565/148010821-b7799725-1db1-4d81-a379-5ee557be0bfa.png)

## Joystick Device Manager Delegates

* **JoystickPluggedIn**  
This fires off when a Joystick has been plugged in and is registered by the plugin as a valid device  
![](https://user-images.githubusercontent.com/7008565/148010889-74626efc-1453-4850-8dc8-07014b58dc38.png)

* **JoystickUnplugged**  
This is fired off when a valid Joystick has been unplugged  
![](https://user-images.githubusercontent.com/7008565/148010994-d56524c8-fe18-4581-b8b3-d00de431e75b.png)

# Force Feedback

## Introduction

Force Feedback Effects are exposed as UObjects to allow Developers to easily define Effects  
The ideal way to control the data within these Effects is to extend upon the `JoystickForceFeedbackEffectComponent` (or `JoystickMultiForceFeedbackComponent` for scenarios where you have multiple effects being controlled by the one component)  

These Components have pre-defined functions that handle the Spawning, Initialisation and Starting of your Effect(s)

Alternatively Effect objects are Blueprintable and have their own Tick - such that you can extend the Effect to control its own data

## Create Force Feedback Effect

1. Within your Content Browser, click Add/Import
2. Then click Blueprint Class  
![](https://user-images.githubusercontent.com/7008565/148008963-d6343579-20d9-4592-8d0e-0f947b398d06.png)
3. In the search bar, type `ForceFeedback` and choose your Effect type  
![](https://user-images.githubusercontent.com/7008565/148009077-abf673e0-ccbe-40e5-8fdc-753b9afbdc5f.png)
4. Name your Asset and Save
5. From here you can override the Effect Data - as well as override some functions exposed to the Effect itself  
![](https://user-images.githubusercontent.com/7008565/148010442-97b887f6-1fa0-4d0a-95f3-791a701a4ef0.png)

## Spawn Force Feedback Effect

> ℹ️ **If you're using a Force Feedback Component, this is already handled by the Component**

Sometimes during Gameplay you may want to spawn an effect from an Event  
You can achieve this within the Joystick Plugin by calling `Create Effect`  
![](https://user-images.githubusercontent.com/7008565/148010300-975e6632-ca54-4105-ad68-24e42178d236.png)