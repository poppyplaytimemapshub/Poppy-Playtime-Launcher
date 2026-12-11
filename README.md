# Poppy Playtime Launcher Recreation (Unreal Engine 5)

A clean, beginner-friendly **Unreal Engine 5** recreation of the official *Poppy Playtime* launcher. Built with a lightweight C++ backend and Blueprint integration, this project includes a ready-to-use launcher widget (`UW_LauncherScreen`) that lets you easily launch external `.exe` files directly from your UI.

> **Disclaimer:** This is an unofficial fan-made recreation and is **not** developed, endorsed, or affiliated with **Mob Entertainment**. All original UI textures, sounds, and visual assets belong to Mob Entertainment.

---

## ✨ Features

* **Ready-to-Use Launcher Widget (`UW_LauncherScreen`):** Comes with a complete, pre-built UMG launcher screen that is ready to use out of the box.
* **Authentic UI Recreation:** Recreates the look and feel of the *Poppy Playtime* launcher using original assets and textures.
* **Plug & Play Blueprint Node:** Launch any external `.exe` on the user's system using a single custom Blueprint node—no complex setup required.
* **Automatic Executable Search:** Simply enter the target `.exe` file name (e.g., `Poppy_Playtime.exe`), and the underlying C++ logic automatically locates and launches it on the PC.
* **Beginner-Friendly & Easy to Use:** Designed to be intuitive for newcomers to Unreal Engine, with pre-configured examples showing how the widget buttons and C++ Blueprint nodes connect.
* **One-Click Project Setup:** Includes a `GenerateProjectFiles.bat` helper script for users whose Windows context menu is missing the *"Generate Visual Studio project files"* option.

---

## 📋 Prerequisites

Before getting started, make sure you have the following installed:
* **Unreal Engine 5** (matching the version specified in `LauncherProject.uproject`)
* **Visual Studio 2022** with the **Game development with C++** workload installed (required to compile the C++ source code)

---

## 🚀 Installation & Setup

Because this repository excludes generated cache and binary files to keep the download lightweight, you will need to generate the Visual Studio project files and compile the C++ code before opening the project in Unreal Engine:

### Step 1: Clone or Download the Repository
Download this repository as a `.zip` file and extract it, or clone it using Git:
```bash
git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
Step 2: Generate Visual Studio Project Files
Right-click on LauncherProject.uproject and select Generate Visual Studio project files.

(Windows 11 / Missing Context Menu Option): If the option does not appear in your right-click menu, simply double-click the included GenerateProjectFiles.bat file in the root directory. It will automatically detect your installed UE5 version and generate the .sln file for you.

Step 3: Compile the C++ Code
Open the newly generated LauncherProject.sln in Visual Studio.

Set the Solution Configuration to Development Editor and the platform to Win64.

Press Ctrl + Shift + B (or right-click the project in the Solution Explorer and select Build) to compile the C++ code.

Once the build succeeds, you can launch LauncherProject.uproject directly or press F5 in Visual Studio.

🛠️ How to Use
The project already includes a finished launcher widget called UW_LauncherScreen, which you should use as your main launcher UI:

Locate and open UW_LauncherScreen in the Content folder (Widget Blueprint).

Inside the Graph tab, inspect or customize the button events—such as a button's On Clicked event—which are already set up as examples.

Connect the event's execution pin to the custom C++ Blueprint node (from ChaptersSelect).

Enter the exact name of the executable you want to start (including .exe) into the node's input field.

Make sure UW_LauncherScreen is added to the viewport in your Level Blueprint or GameMode, hit Play, and clicking the button will automatically search the PC for the .exe and launch it.

🤝 Credits & Acknowledgments
If you use this project or build upon it, please make sure to give proper credit to everyone involved:

Zyronixs – Creator of this Unreal Engine 5 launcher recreation, UW_LauncherScreen, and the C++ executable-finder system.

Jstici – Special thanks for support and contributions to the project.

Mob Entertainment – Original creators of Poppy Playtime and owners of all original launcher assets, textures, and branding used in this recreation.

⚖️ Legal Notice
All Poppy Playtime assets, logos, and textures included in this project are the intellectual property of Mob Entertainment. This project is intended strictly for educational, non-commercial, and fan purposes.
