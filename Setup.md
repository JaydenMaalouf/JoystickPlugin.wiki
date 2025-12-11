# Setup

This guide will walk you through downloading, installing, and enabling the Joystick Plugin in your Unreal Engine project.

## Download

> 📘 **Note**  
> For blueprint only projects, the plugin will work during development but does not work in a shipping build due to the way Unreal Engine compiles a blueprint only project. If you need to ship your project, simply add a dummy C++ file to the project. More information can be found [here](https://forums.unrealengine.com/t/plugin-failed-to-load-because-module-could-not-be-found/472360/2).

### Prerelease

#### 4.0.0-rc.182

- [UE5 5.6](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/4.0.0-rc.182/JoystickPlugin-5.6.zip)
- [UE5 5.5](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/4.0.0-rc.182/JoystickPlugin-5.5.zip)
- [UE5 5.4](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/4.0.0-rc.182/JoystickPlugin-5.4.zip)

### Latest Stable

#### 3.8.0

- [UE5 5.6](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/3.8.0/JoystickPlugin-5.6.zip)
- [UE5 5.5](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/3.8.0/JoystickPlugin-5.5.zip)
- [UE5 5.4](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/3.8.0/JoystickPlugin-5.4.zip)

## Installation

1. Download the appropriate version for your Unreal Engine version
2. Extract the contents of the ZIP file into your project's `Plugins/JoystickPlugin` folder
3. The folder structure should look like this:

![](https://user-images.githubusercontent.com/7008565/148001240-f5ba676e-d615-4cd6-83a1-4f741201ad64.png)

## Compiling the Plugin

After installation, you'll need to compile the plugin. The process differs slightly between platforms.

### Linux

1. **Generate Project Files**

   - Right-click your project file (`.uproject`)
   - Click `Open With Other Application`
   - Select `Unreal Engine Generate Project Files`

2. **Compile Project**
   - Open a terminal from your project root directory
   - Run `make`

### Windows

1. **Generate Project Files**

   - Right-click your project file (`.uproject`)
   - Click `Generate Project Files`

2. **Compile Project**
   - Open the generated `.sln` file in Visual Studio
   - Build the solution

## Enabling the Plugin

1. Open your Unreal Project
2. Navigate to the **Plugins Browser** (under **Edit → Plugins**)
3. Under the **Project** section, find the category called **Input Devices**

![](https://user-images.githubusercontent.com/7008565/148001503-027f1438-fcc4-437d-866f-29160ec04c3a.png)

4. Enable the **Joystick Plugin** (you may need to restart your editor)

![image](https://github.com/user-attachments/assets/eafb842b-a106-43ac-8fc8-19cd06084262)

> ℹ️ **Restart Required**  
> After enabling the plugin, you may need to restart the Unreal Editor for the changes to take effect.
