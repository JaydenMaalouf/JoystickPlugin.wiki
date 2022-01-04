# Introduction

Force Feedback Effects are exposed as UObjects to allow Developers to easily define Effects  
The ideal way to control the data within these Effects is to extend upon the `JoystickForceFeedbackEffectComponent` (or `JoystickMultiForceFeedbackComponent` for scenarios where you have multiple effects being controlled by the one component)  

These Components have pre-defined functions that handle the Spawning, Initialisation and Starting of your Effect(s)

Alternatively Effect objects are Blueprintable and have their own Tick - such that you can extend the Effect to control its own data

# Create Force Feedback Effect

1. Within your Content Browser, click Add/Import
2. Then click Blueprint Class  
![](https://user-images.githubusercontent.com/7008565/148008963-d6343579-20d9-4592-8d0e-0f947b398d06.png)
3. In the search bar, type `ForceFeedback` and choose your Effect type  
![](https://user-images.githubusercontent.com/7008565/148009077-abf673e0-ccbe-40e5-8fdc-753b9afbdc5f.png)
4. Name your Asset and Save
5. From here you can override the class Defaults and Effect Data - as well as override some functions exposed to the Effect itself  
![](https://user-images.githubusercontent.com/7008565/148010442-97b887f6-1fa0-4d0a-95f3-791a701a4ef0.png)

# Spawn Force Feedback Effect

> ℹ️ **If you're using a Force Feedback Component, this is already handled by the Component**

Sometimes during Gameplay you may want to spawn an effect from an Event  
You can achieve this within the Joystick Plugin by calling `Create Effect`  
![](https://user-images.githubusercontent.com/7008565/148010300-975e6632-ca54-4105-ad68-24e42178d236.png)