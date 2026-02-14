# hello-xplane

X-Plane 12 plugin development starting template. Creates a floating window that displays "Hello World!" using the XPLM 3.0+ windowing API.

## Prerequisites

- **CMake 3.15+** — [cmake.org/download](https://cmake.org/download/)
- **Visual Studio 2019+ Build Tools** — install the "Desktop development with C++" workload via [Visual Studio Installer](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022)

## Build

Open a **Developer Command Prompt** (or x64 Native Tools prompt) and run:

```
cd hello-xplane
cmake -B build -A x64
cmake --build build --config Release
```

This produces `build/hello-xplane/win_x64/hello-xplane.xpl`.

## Install

Copy the `build/hello-xplane/` folder into your X-Plane plugins directory:

```
X-Plane 12/Resources/plugins/hello-xplane/
    win_x64/
        hello-xplane.xpl
```

## Test

1. Launch X-Plane 12.
2. A floating "Sample Window" should appear with the text "Hello world!".
3. Check `X-Plane 12/Log.txt` for plugin load/start messages.

## SDK

This repo includes the X-Plane SDK 4.2.0 headers and libraries in the `SDK/` directory. See `SDK/license.txt` for the SDK license terms.
