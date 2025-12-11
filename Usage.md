# Usage

This guide covers the essential features and workflows for using the Joystick Plugin in your Unreal Engine project.

## Inputs

### Binding Inputs

All joysticks are exposed to the built-in Input Mappings system within Unreal Engine. This means you can bind to your joystick easily within the Editor itself.

![](https://user-images.githubusercontent.com/7008565/148001879-f4c98e61-8c40-48f9-94a4-45d3683511f9.png)

> ℹ️ **If your input doesn't show up**  
> You may need to close the Project Settings tab and reopen it!

### Remapping Input Ranges

The Joystick Plugin comes with a pre-built mapping remapping system. This allows developers to tell the Engine that a specific Axis mapping should read the values produced by the controller in a specific way. This is handy for devices that don't map the values between 0 and 1 (or -1 and 1).

For example:

- On the Thrustmaster T300RS, the Accelerator is mapped between 1 and 0 (1 being not pressed)
- However, the Logitech wheel may map the Accelerator as 0 and 1 (0 being not pressed)

> 💡 **Device Profiles**  
> Many popular devices already have pre-configured profiles that automatically apply optimal settings. Check the [Profiles](Profiles) guide to see if your device is supported, or learn how to create your own profile.

#### Configuring Input Remapping

1. In the **Project Settings**, navigate to the **Plugins** section (near the bottom)
2. Find the **Joystick Input** category
3. You'll see the **Devices** list that the plugin has detected

![](https://user-images.githubusercontent.com/7008565/148002420-982dd927-f4ee-43fd-83af-2dc4edbbef0e.png)

4. Below that, you'll see the **Device Configurations** section

![](https://user-images.githubusercontent.com/7008565/148002486-89967102-edc4-437d-866f-29160ec04c3a.png)

5. Under the **Axis Properties**, you can add remappings to adjust how Unreal reads your inputs

![image](https://user-images.githubusercontent.com/7008565/187138923-5fe58be0-e9ca-491f-8a09-37dfe0263e7f.png)

> ℹ️ **Note:** User-configured Device Configurations take precedence over profile settings. If a profile exists for your device but you've manually configured it, your manual settings will be used instead.
