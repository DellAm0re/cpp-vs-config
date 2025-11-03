# C++ Code Style Configuration for **Visual Studio 2022**

This repo contains configuration files that enforce a consistent C++ code style in **Microsoft Visual Studio**.

## Files
- **.clang-format** — primary formatter (Google-based with tweaks)
- **.editorconfig** — whitespace/newline/tab normalization for VS

## How to use (Visual Studio 2022)
1. Install **Visual Studio 2022 Community**.
2. In *Visual Studio Installer*, add **Workload: Desktop development with C++**.
   - Recommended *Individual components*:
     - **MSVC v143 C++** toolset
     - **Windows 10/11 SDK**
     - **C++ CMake tools for Windows**
     - **Clang tools for Windows** (enables clang-format)
     - **AddressSanitizer** (optional)
3. Put `.clang-format` and `.editorconfig` in the **repository root** of your project.
4. Enable clang-format in VS: *Tools → Options → Text Editor → C/C++ → Code Style → Formatting* → **Use clang-format**.
5. Format code with **Ctrl+K, Ctrl+D** (format document).

## What to submit for the assignment
- **IDE:** Microsoft Visual Studio 2022 Community
- **Installed packages/components:**
  - Desktop development with C++ (workload)
  - MSVC v143 C++ toolset
  - Windows 10/11 SDK
  - C++ CMake tools for Windows
  - Clang tools for Windows (clang-format)
  - AddressSanitizer (optional)
- **Config file:** `.clang-format` (see this repo)
