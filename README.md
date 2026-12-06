# BepInEx + XAutoTrans for OverField

Installing BepInEx for OverField
1. Overview

This guide explains how to install BepInEx into the of folder of OverField using the following release:

text
BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793+dbc82f0


This build is intended for Unity IL2CPP games running on Windows 64-bit.

2. Requirements

Before starting, make sure you have:

OverField installed on your computer.
The BepInEx ZIP archive downloaded.
7-Zip or WinRAR installed.
3. Locate the OverField Game Folder
Navigate to your OverField installation directory.
Find and open the folder named of.
Locate launcher.exe inside the folder.

Your directory should look similar to this:

text
OverField/
└── of/
    ├── launcher.exe
    ├── Game_Data/
    └── ...


Important: BepInEx must be installed directly into the of folder, where launcher.exe is located.

4. Install BepInEx
Locate the downloaded ZIP archive:

BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793+dbc82f0

Open the archive using 7-Zip or WinRAR.
Extract all files and folders from the archive.
Copy the extracted contents into the OverField of folder.
Make sure the files are placed alongside launcher.exe.

Do not extract BepInEx into Game_Data or create an unnecessary nested folder.

5. Verify the Installation

After extraction, your directory should look similar to this:

text
OverField/
└── of/
    ├── launcher.exe
    ├── Game_Data/
    ├── BepInEx/
    │   ├── core/
    │   ├── config/
    │   └── plugins/
    ├── doorstop_config.ini
    ├── winhttp.dll
    └── ...


The exact files and folder structure may vary depending on the BepInEx release.

6. Launch OverField
Open the of folder.
Run launcher.exe.
Wait for OverField to start.
Check whether BepInEx has generated its configuration and log files.

The log file is normally located at:

text
of/BepInEx/LogOutput.log

7. Installing Plugins / Mods

Once BepInEx is working:

Download a plugin compatible with OverField and BepInEx IL2CPP.
Extract the plugin if necessary.
Place the plugin's .dll files into:
text
of/BepInEx/plugins
