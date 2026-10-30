# Installation

## Download

There are two ways to get the plugin.

### Fab

Install the plugin from [Fab](https://www.fab.com/listings/a6c3f544-3b9d-4fc7-8568-ea12b2bb7288) through the Epic Games Launcher. The Fab release includes versions for Windows, Linux and Mac.

### GitHub release

Download the zip for your engine version from the [latest release](https://github.com/JaydenMaalouf/JoystickPlugin/releases/latest):

| Engine | Download                                                                                                                  |
| ------ | ------------------------------------------------------------------------------------------------------------------------- |
| 5.8    | [JoystickPlugin-5.8.zip](https://github.com/JaydenMaalouf/JoystickPlugin/releases/latest/download/JoystickPlugin-5.8.zip) |
| 5.7    | [JoystickPlugin-5.7.zip](https://github.com/JaydenMaalouf/JoystickPlugin/releases/latest/download/JoystickPlugin-5.7.zip) |
| 5.6    | [JoystickPlugin-5.6.zip](https://github.com/JaydenMaalouf/JoystickPlugin/releases/latest/download/JoystickPlugin-5.6.zip) |
| 5.5    | [JoystickPlugin-5.5.zip](https://github.com/JaydenMaalouf/JoystickPlugin/releases/latest/download/JoystickPlugin-5.5.zip) |
| 5.4    | [JoystickPlugin-5.4.zip](https://github.com/JaydenMaalouf/JoystickPlugin/releases/latest/download/JoystickPlugin-5.4.zip) |

The release zips are prebuilt for **Windows (Win64)** only.

## Install into a project

1. Close the Unreal Editor.
2. Create a `Plugins` folder in your project root if it doesn't exist.
3. Extract the zip into `Plugins/JoystickPlugin`:

```
MyProject/
├── MyProject.uproject
└── Plugins/
    └── JoystickPlugin/
        ├── Binaries/
        ├── Config/
        ├── Profiles/
        ├── Resources/
        ├── Source/
        └── JoystickPlugin.uplugin
```

Make sure `JoystickPlugin.uplugin` is directly inside `Plugins/JoystickPlugin`, not in a nested folder like `Plugins/JoystickPlugin/JoystickPlugin-5.7/`.

## Enable the plugin

1. Open your project.
2. Go to **Edit → Plugins**.
3. Find **Joystick Plugin** under **Input Devices**. That's in the **Project** section if you installed it into your project's `Plugins` folder, or the **Installed** section if you installed it from Fab. You can also search for "Joystick".
4. Tick **Joystick Plugin** and restart the editor when prompted.

<!-- IMG: installation-plugins-browser.png — Plugins browser, Project → Input Devices, Joystick Plugin enabled -->

## Build from source

You only need to build the plugin yourself if you're using a C++ project, or if the editor reports that the plugin's modules are missing or were built with a different engine version.

### Windows

1. Right-click your `.uproject` file and choose **Generate Visual Studio project files**.
2. Open the generated `.sln` and build the **Development Editor** configuration.

### Linux

1. Generate the project files from your project root:
   ```bash
   "<EnginePath>/Engine/Build/BatchFiles/Linux/GenerateProjectFiles.sh" -project="$(pwd)/MyProject.uproject" -game
   ```
2. Build the editor target:
   ```bash
   make MyProjectEditor
   ```

### Mac

1. Right-click your `.uproject` file and choose **Services → Generate Xcode Project**.
2. Open the generated `.xcworkspace` and build the **MyProjectEditor** scheme.

## Blueprint-only projects

> [!IMPORTANT]
> Code plugins in a Blueprint-only project work in the editor but aren't included in a packaged build. To ship, convert the project to a C++ project: in the editor, go to **Tools → New C++ Class**, add any class (the default **None** parent is fine), and let Unreal compile it. You don't need to write any C++. See this [forum thread](https://forums.unrealengine.com/t/plugin-failed-to-load-because-module-could-not-be-found/472360/2) for more information.

## Next steps

Continue to [Getting Started](Getting-Started) to read your first joystick input.
