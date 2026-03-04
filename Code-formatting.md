For this we are using clang format version 18. All the config for this is in the .clang-format file.

## Formatting the whole project

Pre-built clang-format 18 binaries are provided for all platforms. To indent the entire project, run the appropriate script from the root of the repository:

**Linux/Mac (bash):**
```bash
./format-code.sh
```

**Windows (PowerShell):**
```powershell
.\format-code.ps1
```

> ⚠️ **Before pushing**, always run the provided script above. IDE-integrated clang-format (VS Code, CLion, etc.) may produce different formatting results even at the same version and with the same `.clang-format` file, which can cause the GitHub format-check pipeline to fail.

## VS Code
Make sure you have C/C++ extension by Microsoft installed and it should automatically pick up your .clang-format file. You can use the IDE's auto-indent while developing, **but do not rely on it as a substitute for the provided script before committing.**

## CLion
CLion has built in clang-format, just press Ctrl + Shift + L (Windows and Linux) to auto-indent while developing with the `.clang-format` configure file within project directory. **However, **do not rely on it as a substitute for the provided script before committing.**
Note: KDE default keymap is Alt + Shift + L