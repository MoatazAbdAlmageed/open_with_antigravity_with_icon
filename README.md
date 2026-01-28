Open with Antigravity - Context Menu Integration for Windows
-------------------------------------------------------------

This package adds "Open with Antigravity" to the Windows right-click
context menu for both files and directories.

What it does:
1. Adds a context menu entry "Open with Antigravity" for all files.
2. Adds a context menu entry "Open with Antigravity" for all folders.
3. Displays the Antigravity icon next to the menu entry (requires the icon in the EXE).

How to install:
1. Double-click the 'open_with_antigravity_with_icon.reg' file.
2. Accept any UAC / Registry prompts.
3. Right-click any file or folder to see "Open with Antigravity".

How it works:
- The registry keys are added under:
    HKEY_CLASSES_ROOT\*\shell\Open with Antigravity
    HKEY_CLASSES_ROOT\Directory\shell\Open with Antigravity
- The command runs:
    "C:\Users\HP\AppData\Local\Programs\Antigravity\Antigravity.exe" "%1"
  where %1 is the selected file or folder path.

Uninstallation:
- Open Registry Editor (regedit)
- Delete the keys:
    HKEY_CLASSES_ROOT\*\shell\Open with Antigravity
    HKEY_CLASSES_ROOT\Directory\shell\Open with Antigravity

Notes:
- You can change the icon by modifying the "Icon" value in the .reg file.
- This works on Windows 10/11.
- Always backup your registry before making changes.
