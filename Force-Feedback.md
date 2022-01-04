# Introduction

Force Feedback Effects are exposed as UObjects to allow Developers to easily define Effects  
The ideal way to control the data within these Effects is to extend upon the `JoystickForceFeedbackEffectComponent` (or `JoystickMultiForceFeedbackComponent` for scenarios where you have multiple effects being controlled by the one component)  

These Components have pre-defined functions that handle the Spawning, Initialisation and Starting of your Effect(s)

Alternatively Effect objects are Blueprintable and have their own Tick - such that you can extend the Effect to control its own data