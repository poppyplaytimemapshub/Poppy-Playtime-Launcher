# Poppy Playtime Launcher Recreation

An **unofficial, fan-made recreation** of the Poppy Playtime launcher interface, built with Unreal Engine 5.1. The project is intended as a beginner-friendly Unreal Engine example and includes a small C++ Blueprint node for locating and launching an executable and dont forget to change Mobs logo to your own studio Logo.

> This project was not created, published, sponsored, or endorsed by MOB Entertainment. It is not an official Poppy Playtime product.

## Features

- Recreated launcher-style interface built with Unreal Motion Graphics (UMG).
- A working example widget at `Content/Widgets/UW_LauncherScreen` and a `MainMenu` map.
- VHS-style UI materials and chapter artwork included in the project content.
- A Blueprint-callable C++ function named **`ChapterSelect`**. Give it an executable name or path, then use its Boolean return value to decide what the Blueprint should do next.
- `GenerateProjectFiles.bat` for generating Visual Studio project files on PCs where the Unreal context-menu command is unavailable.

## Requirements

- Windows 10 or Windows 11.
- Unreal Engine **5.1**.
- Visual Studio 2022 with the **Desktop development with C++** workload and a Windows SDK installed.

The project is configured for UE 5.1. Opening it in a different Unreal Engine version may require regenerating project files and rebuilding the C++ targets.

## Getting Started

### 1. Get the project files

Download or clone this repository, then keep the project structure intact. The `.uproject` file and `GenerateProjectFiles.bat` should remain in the project root.

### 2. Generate Visual Studio project files

If the Unreal Engine context-menu option is available:

1. Right-click `LauncherProject.uproject` in File Explorer.
2. Select **Generate Visual Studio project files**.
3. Wait for UnrealBuildTool to finish.

If that option is missing, double-click **`GenerateProjectFiles.bat`** in the project root. The script reads the engine association from the `.uproject` file, looks up the Unreal Engine installation, and asks UnrealBuildTool to generate the solution. Make sure UE 5.1 is installed and registered on your PC.

After generation, the project root should contain `LauncherProject.sln`.

### 3. Compile the C++ code

The Blueprint node is implemented in C++, so compile the project before opening or using it:

1. Open `LauncherProject.sln` in Visual Studio 2022.
2. Select **Development Editor** as the configuration and **Win64** as the platform.
3. Build the `LauncherProjectEditor` target (or build the solution).
4. When the build succeeds, open `LauncherProject.uproject` in Unreal Engine 5.1.

If Unreal asks to rebuild the project modules, choose **Yes**. After changing C++ files, regenerate project files if needed and compile again.

To build the standalone game target instead of the editor target, select the `LauncherProject` target with the **Development / Win64** configuration.

### 4. Open the example

Open the `MainMenu` map and inspect `Content/Widgets/UW_LauncherScreen` to see the launcher UI and the example chapter-button setup.

## Using the `ChapterSelect` Blueprint Node

`ChapterSelect` is a regular Blueprint function node with an execution input, an `ExeName` string input, and a Boolean **Return Value**.

1. Open a Widget Blueprint and select a chapter button.
2. In the button's **OnClicked** event, add the **`ChapterSelect`** node.
3. Connect the event's execution pin to `ChapterSelect`.
4. Supply the executable name, such as `MyFanGame.exe`. The `.exe` extension is optional.
5. Connect **Return Value** to a **Branch** node.
6. Use **True** for the success path and **False** to display an error or ask the user to check the executable name.

You can also provide a full path, for example `D:\\FanGames\\MyFanGame\\MyFanGame.exe`. A full path is the most direct option when you already know where the executable is installed. Only launch executables you trust.

### Search order

For a bare executable name, the node checks:

1. A previously cached path, if it still exists.
2. The supplied path or a path relative to the project, then the project's `Executables` folder.
3. Steam game folders, including additional libraries listed by Steam.
4. The current user's Documents, Downloads, Videos, Pictures, Music, and Desktop folders.
5. The Windows `PATH`.
6. Other connected local fixed, removable, and RAM drives.

The broad drive search runs in parallel and skips Windows protected system-volume and Recycle Bin folders. A successful result is saved in the game's config so later launches of the same executable can use the cached path without searching again. If the executable is not in the earlier search locations, the first full-drive search can take longer. The Boolean return value means Windows accepted the process launch; it does not guarantee that the game finished loading successfully.

## Project Layout

```text
LauncherProject/
├── Config/                         Unreal project configuration
├── Content/                        Maps, widgets, materials, textures, and fonts
├── Source/LauncherProject/
│   ├── Public/                      Public C++ headers
│   └── Private/                     C++ implementations
├── GenerateProjectFiles.bat        Project-file generation helper
└── LauncherProject.uproject         Unreal project descriptor
```

## Credits and Intellectual Property

- **Zyronixs** — fan project recreation and project development.
- **Jstici** — thanks for support and Materials.
- **MOB Entertainment** — creator and rights holder of Poppy Playtime and its original characters, branding, artwork, textures, and other game assets used or referenced by this fan project.

Poppy Playtime and associated intellectual property belong to MOB Entertainment. MOB Entertainment is credited as the original source of its material and is not affiliated with this project. Crediting the rights holder does not grant permission to redistribute its assets. Check that you have permission to publish any game-derived assets before making a public release.

No separate license for this repository's original code is included yet. Do not assume that the project code or third-party assets are licensed for reuse unless a license or permission explicitly says so.

## Troubleshooting

**The `Generate Project Files` command is missing**  
Run `GenerateProjectFiles.bat` from the project root. If it cannot find UnrealBuildTool, check that UE 5.1 is installed and that the engine association in `LauncherProject.uproject` is registered on your PC.

**The project asks to rebuild modules or fails to load C++ classes**  
Regenerate the Visual Studio files, then build `LauncherProjectEditor` using Visual Studio 2022 and UE 5.1. Confirm that the C++ workload and Windows SDK are installed.

**`ChapterSelect` returns `False`**  
Check that the spelling matches the executable's filename, that it ends in `.exe` (or is a full path), and that the file is accessible. If several games use the same executable name, pass the full path to select the intended one.

**The first lookup pauses the UI**  
The node is synchronous because it returns a Boolean directly to a Blueprint Branch. Keep executables in a Steam library or one of the checked user folders, or provide a full path to avoid the broad drive search. Later calls use the saved cache when the path remains valid.
