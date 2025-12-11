# Download

> 📘 **NOTE**  
> For blueprint only projects, the plugin will work during development but does not work in a shipping build due to the way Unreal Engine compiles a blueprint only project. If you need to ship your project, simply add a dummy C++ file to the project. More information can be found [here](https://forums.unrealengine.com/t/plugin-failed-to-load-because-module-could-not-be-found/472360/2).

### Prerelease

#### 4.0.0-rc.182

[UE5 5.4](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/4.0.0-rc.182/JoystickPlugin-5.4.zip) - [UE5 5.5](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/4.0.0-rc.182/JoystickPlugin-5.5.zip) - [UE5 5.6](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/4.0.0-rc.182/JoystickPlugin-5.6.zip)

### Latest stable

#### 3.8.0

[UE5 5.4](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/3.8.0/JoystickPlugin-5.4.zip) - [UE5 5.5](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/3.8.0/JoystickPlugin-5.5.zip) - [UE5 5.6](https://github.com/JaydenMaalouf/JoystickPlugin/releases/download/3.8.0/JoystickPlugin-5.6.zip)

# Installation

In your Project directory, extract the contents on the ZIP file in your project `Plugins/JoystickPlugin` folder  
It should look like so:  
![](https://user-images.githubusercontent.com/7008565/148001240-f5ba676e-d615-4cd6-83a1-4f741201ad64.png)

# Compile the Plugin

## Linux

1. Generate Project Files
   1. Right Click Project file (`.uproject`)
   2. Click `Open With Other Application`
   3. Open with `Unreal Engine Generate Project Files`
2. Compile Project
   1. Open terminal from your project root
   2. Run `make`

## Windows

1. Generate Project Files
   1. Right Click Project file (`.uproject`)
   2. Click `Generate Project Files`
2. Compile Project
   1. Open the generated `.sln` file
   2. Build Solution

# Enabling the Plugin

1. Open your Unreal Project then navigate to the Plugins Browser (under the Edit -> Plugins sub-menu)
2. Under the Project section, you'll find a category called `Input Devices`  
   ![](https://user-images.githubusercontent.com/7008565/148001503-027f1438-fcc4-437d-866f-29160ec04c3a.png)
3. Enable the Joystick Plugin (you may need to restart your editor)  
   ![image](https://github.com/user-attachments/assets/eafb842b-a106-43ac-8fc8-19cd06084262)