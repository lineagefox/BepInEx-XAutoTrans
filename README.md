# BepInEx + XAutoTrans for OverField

# OverField - BepInEx 6 & XUnity.AutoTranslator Installation Guide

This guide explains how to install **BepInEx 6 IL2CPP** and **XUnity.AutoTranslator** for OverField.

## Requirements

Make sure you have downloaded the following packages:

**1. BepInEx 6 IL2CPP**

```text
BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793+dbc82f0
```

**2. XUnity.AutoTranslator**

```text
XUnity.AutoTranslator-BepInEx-IL2CPP-5.6.4
```

**Platform:** Windows x64

---

## Part 1: Installing BepInEx 6

### 1. Extract BepInEx

Extract the downloaded archive:

`BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793+dbc82f0`

### 2. Locate the OverField Launcher

Open your OverField installation directory and locate:

```text
of/launcher.exe
```

### 3. Copy BepInEx Files

Copy all files and folders from the extracted BepInEx archive into the same directory as `launcher.exe`.

Your directory should look similar to this:

```text
OverField/
└── of/
    ├── launcher.exe
    ├── BepInEx/
    ├── dotnet/
    ├── doorstop_config.ini
    ├── winhttp.dll
    └── ...
```

**Important:**
- Copy the contents of the extracted archive, not the archive's parent folder.
- Do not create an additional nested directory.
- Do not rename the BepInEx files.

### 4. Initialize BepInEx

Run OverField using:

```text
of/launcher.exe
```

Allow the game to start so BepInEx can initialize and generate its configuration files.

Once initialization is complete, close the game before proceeding.

---

## Part 2: Installing XUnity.AutoTranslator

### 1. Extract XUnity.AutoTranslator

Extract the downloaded archive:

`XUnity.AutoTranslator-BepInEx-IL2CPP-5.6.4`

Inside the extracted archive, locate the `BepInEx` folder.

### 2. Copy the BepInEx Folder

Copy the entire `BepInEx` folder from the XUnity.AutoTranslator archive into the OverField `of` directory.

**Destination:**

```text
OverField/of/
```

When Windows asks whether to merge or replace existing folders and files, select:

**Merge folders / Replace files in the destination.**

This allows XUnity.AutoTranslator files to be added to the existing BepInEx installation.

**Important:**
- Do not delete the existing BepInEx folder.
- Do not replace the entire installation with an incomplete folder.
- Allow the files from XUnity.AutoTranslator to merge into the existing BepInEx directory.

### 3. Verify the Folder Structure

After installation, your directory should look similar to this:

```text
OverField/
└── of/
    ├── launcher.exe
    ├── BepInEx/
    │   ├── config/
    │   ├── core/
    │   ├── plugins/
    │   └── ...
    ├── dotnet/
    ├── doorstop_config.ini
    ├── winhttp.dll
    └── ...
```

The exact contents may vary depending on the package versions.

---

## Part 3: Launch and Verify

### 1. Launch OverField

Run the game using:

```text
of/launcher.exe
```

BepInEx should initialize and load XUnity.AutoTranslator automatically if both installations are successful.

### 2. Check the Log

Navigate to:

```text
BepInEx/LogOutput.log
```

Check the log for:
- Successful BepInEx initialization.
- XUnity.AutoTranslator loading information.
- Any plugin loading errors.

### 3. Check Configuration Files

After the first successful launch, XUnity.AutoTranslator should generate its configuration and translation files.

These files can be used to customize translation settings and manually edit translated text.

---

## Troubleshooting

| Problem | Possible solution |
|---|---|
| BepInEx does not load | Check the installation directory and Doorstop files. |
| XUnity.AutoTranslator does not load | Verify that its files were merged into the existing `BepInEx` folder. |
| No translation files generated | Check the BepInEx log and plugin initialization. |
| Game fails to launch | Restore the original files and check plugin compatibility. |

## Notes

- Use the exact BepInEx and XUnity.AutoTranslator versions listed above.
- This guide is intended for Windows x64.
- Always back up your original game files before installation.
- Do not delete existing BepInEx files when installing XUnity.AutoTranslator.
- BepInEx and XUnity.AutoTranslator compatibility may depend on the game's Unity version and IL2CPP implementation.

---

**Installation completed!**

OverField is now ready for BepInEx plugins and XUnity.AutoTranslator, provided both components initialize successfully.
