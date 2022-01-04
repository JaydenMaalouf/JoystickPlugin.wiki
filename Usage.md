# Binding Inputs

All joysticks are exposed to the built in Input Mappings system within Unreal Engine  
This means you can bind to your joystick easily within the Editor itself  
![](https://user-images.githubusercontent.com/7008565/148001879-f4c98e61-8c40-48f9-94a4-45d3683511f9.png)

> ℹ️ **If your input doesn't show up**:  
You may need to close the Project Settings tab and reopen it!

# Remapping Input Ranges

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