## The Problem

Some mods are injected into `explorer.exe` and run as part of it simply because it's convenient, even though they don't actually need Windhawk's injection and hooking capabilities. This approach is suboptimal for several reasons:

1. **Multiple explorer.exe processes**: There can be more than one `explorer.exe` process when the "launch folder windows in separate process" option is enabled, or for other reasons.
2. **Shell stability risk**: A mistake or instability in the mod affects the entire Windows shell.
3. **Unnecessary coupling**: These mods could function as separate standalone tools.

## Examples of Such Mods

The following mods fall into this category:

- [Auto Theme Switcher](https://windhawk.net/mods/auto-theme-switcher) - Automatically switches between light and dark appearance/wallpapers/themes based on custom hours or sunset to sunrise
- [Internet Status Indicator](https://windhawk.net/mods/internet-status-indicator) - Real-time network connectivity monitoring with visual indicators as a system tray icon
- [Virtual Desktop Helper](https://windhawk.net/mods/virtual-desktop-helper) - Go to a specific virtual desktop and move the active window to a specific virtual desktop
- [Taskbar Music Lounge](https://windhawk.net/mods/taskbar-music-lounge) - A native-style music ticker with media controls

All of these mods could be separate tools - they don't use and don't need Windhawk's injection and hooking capabilities.

## The Solution

Windhawk 1.7.3, the current release, doesn't have built-in functionality for running mods as standalone tools. However, there is a code snippet that can be added to a mod to make it run as part of a separate `windhawk.exe` process instead of being injected into `explorer.exe`.

This is the way to write a tool mod today. Windhawk 2.0, currently in alpha, has the functionality built in and keeps mods written this way working - see [Windhawk 2.0 (alpha)](#windhawk-20-alpha) below.

### How to Implement

1. **Add the code below** at the end of your mod code
2. **Rename your callbacks**: Replace `Wh_ModInit`, `Wh_ModSettingsChanged`, `Wh_ModUninit` in your code with `WhTool_*` equivalents:
   - `Wh_ModInit` to `WhTool_ModInit`
   - `Wh_ModSettingsChanged` to `WhTool_ModSettingsChanged`
   - `Wh_ModUninit` to `WhTool_ModUninit`
3. **Change the target process**: Update from `explorer.exe` to `windhawk.exe`

<details>
<summary><b>Code Snippet</b> (click to expand)</summary>

```cpp
////////////////////////////////////////////////////////////////////////////////
// Windhawk tool mod implementation for mods which don't need to inject to other
// processes or hook other functions. Context:
// https://github.com/ramensoftware/windhawk/wiki/Mods-as-tools:-Running-mods-in-a-dedicated-process
//
// The mod will load and run in a dedicated windhawk.exe process.
//
// Paste the code below as part of the mod code, and use these callbacks:
// * WhTool_ModInit
// * WhTool_ModSettingsChanged
// * WhTool_ModUninit
//
// Currently, other callbacks are not supported.

bool g_isToolModProcessLauncher;
HANDLE g_toolModProcessMutex;

void WINAPI EntryPoint_Hook() {
    Wh_Log(L">");
    ExitThread(0);
}

BOOL Wh_ModInit() {
    DWORD sessionId;
    if (ProcessIdToSessionId(GetCurrentProcessId(), &sessionId) &&
        sessionId == 0) {
        return FALSE;
    }

    bool isExcluded = false;
    bool isToolModProcess = false;
    bool isCurrentToolModProcess = false;
    int argc;
    LPWSTR* argv = CommandLineToArgvW(GetCommandLine(), &argc);
    if (!argv) {
        Wh_Log(L"CommandLineToArgvW failed");
        return FALSE;
    }

    for (int i = 1; i < argc; i++) {
        if (wcscmp(argv[i], L"-service") == 0 ||
            wcscmp(argv[i], L"-service-start") == 0 ||
            wcscmp(argv[i], L"-service-stop") == 0) {
            isExcluded = true;
            break;
        }
    }

    for (int i = 1; i < argc - 1; i++) {
        if (wcscmp(argv[i], L"-tool-mod") == 0) {
            isToolModProcess = true;
            if (wcscmp(argv[i + 1], WH_MOD_ID) == 0) {
                isCurrentToolModProcess = true;
            }
            break;
        }
    }

    LocalFree(argv);

    if (isExcluded) {
        return FALSE;
    }

    if (isCurrentToolModProcess) {
        g_toolModProcessMutex =
            CreateMutex(nullptr, TRUE, L"windhawk-tool-mod_" WH_MOD_ID);
        if (!g_toolModProcessMutex) {
            Wh_Log(L"CreateMutex failed");
            ExitProcess(1);
        }

        if (GetLastError() == ERROR_ALREADY_EXISTS) {
            Wh_Log(L"Tool mod already running (%s)", WH_MOD_ID);
            ExitProcess(1);
        }

        if (!WhTool_ModInit()) {
            ExitProcess(1);
        }

        IMAGE_DOS_HEADER* dosHeader =
            (IMAGE_DOS_HEADER*)GetModuleHandle(nullptr);
        IMAGE_NT_HEADERS* ntHeaders =
            (IMAGE_NT_HEADERS*)((BYTE*)dosHeader + dosHeader->e_lfanew);

        DWORD entryPointRVA = ntHeaders->OptionalHeader.AddressOfEntryPoint;
        void* entryPoint = (BYTE*)dosHeader + entryPointRVA;

        Wh_SetFunctionHook(entryPoint, (void*)EntryPoint_Hook, nullptr);
        return TRUE;
    }

    if (isToolModProcess) {
        return FALSE;
    }

    g_isToolModProcessLauncher = true;
    return TRUE;
}

void Wh_ModAfterInit() {
    if (!g_isToolModProcessLauncher) {
        return;
    }

    WCHAR currentProcessPath[MAX_PATH];
    switch (GetModuleFileName(nullptr, currentProcessPath,
                              ARRAYSIZE(currentProcessPath))) {
        case 0:
        case ARRAYSIZE(currentProcessPath):
            Wh_Log(L"GetModuleFileName failed");
            return;
    }

    WCHAR
    commandLine[MAX_PATH + 2 +
                (sizeof(L" -tool-mod \"" WH_MOD_ID "\"") / sizeof(WCHAR)) - 1];
    swprintf_s(commandLine, L"\"%s\" -tool-mod \"%s\"", currentProcessPath,
               WH_MOD_ID);

    HMODULE kernelModule = GetModuleHandle(L"kernelbase.dll");
    if (!kernelModule) {
        kernelModule = GetModuleHandle(L"kernel32.dll");
        if (!kernelModule) {
            Wh_Log(L"No kernelbase.dll/kernel32.dll");
            return;
        }
    }

    using CreateProcessInternalW_t = BOOL(WINAPI*)(
        HANDLE hUserToken, LPCWSTR lpApplicationName, LPWSTR lpCommandLine,
        LPSECURITY_ATTRIBUTES lpProcessAttributes,
        LPSECURITY_ATTRIBUTES lpThreadAttributes, WINBOOL bInheritHandles,
        DWORD dwCreationFlags, LPVOID lpEnvironment, LPCWSTR lpCurrentDirectory,
        LPSTARTUPINFOW lpStartupInfo,
        LPPROCESS_INFORMATION lpProcessInformation,
        PHANDLE hRestrictedUserToken);
    CreateProcessInternalW_t pCreateProcessInternalW =
        (CreateProcessInternalW_t)GetProcAddress(kernelModule,
                                                 "CreateProcessInternalW");
    if (!pCreateProcessInternalW) {
        Wh_Log(L"No CreateProcessInternalW");
        return;
    }

    STARTUPINFO si{
        .cb = sizeof(STARTUPINFO),
        .dwFlags = STARTF_FORCEOFFFEEDBACK,
    };
    PROCESS_INFORMATION pi;
    if (!pCreateProcessInternalW(nullptr, currentProcessPath, commandLine,
                                 nullptr, nullptr, FALSE, NORMAL_PRIORITY_CLASS,
                                 nullptr, nullptr, &si, &pi, nullptr)) {
        Wh_Log(L"CreateProcess failed");
        return;
    }

    CloseHandle(pi.hProcess);
    CloseHandle(pi.hThread);
}

void Wh_ModSettingsChanged() {
    if (g_isToolModProcessLauncher) {
        return;
    }

    WhTool_ModSettingsChanged();
}

void Wh_ModUninit() {
    if (g_isToolModProcessLauncher) {
        return;
    }

    WhTool_ModUninit();
    ExitProcess(0);
}
```
</details>

### How It Works

1. When the mod is first loaded in `windhawk.exe`, it detects that it's the "launcher" instance
2. The launcher spawns a new `windhawk.exe` process with the `-tool-mod "mod-id"` argument
3. The new process runs the mod's logic via the `WhTool_*` callbacks
4. A mutex prevents multiple instances of the same tool mod from running
5. The tool process runs independently, isolating any potential issues from affecting the shell

Keeping the tool process alive is the mod's own job: the entry point of the new process is hooked and its main thread ends there, so create a thread, a window or a message loop in `WhTool_ModInit` and shut it down in `WhTool_ModUninit`.

**Note:** In some cases, the target can be changed from `windhawk.exe` to `explorer.exe` or another process, in case running in a specific process is required, for example for special capabilities.

## Windhawk 2.0 (alpha)

Windhawk 2.0 makes this a first-class feature: it recognizes a tool mod and launches a process for it itself, and it ships a header which replaces the snippet above.

**2.0 is still in alpha.** The sections below are for testing it. A mod meant for the current release should keep using the snippet above, which 2.0 goes on supporting.

<details>
<summary><b>Mods written for 1.7.3, running on 2.0 alpha</b> (click to expand)</summary>

*Windhawk 2.0 alpha 4.*

A mod which pastes the snippet above and targets `windhawk.exe` is recognized as a tool mod and Windhawk launches its process for it. No source change is needed, but the behavior differs in a few ways:

- The process is a dedicated **`windhawk-mod.exe`** host shipped beside `windhawk.exe`, not another `windhawk.exe`.
- Only the hosted mod and mods which take **every** process (a lone `*` among their include patterns) are loaded in the host. The same now applies to a mod which launches its own process, such as a second `explorer.exe`: Windhawk goes by the `-tool-mod` flag on the command line, so that process is a host too, and other `explorer.exe` mods no longer load in it.

</details>

<details>
<summary><b>The windhawk_tool_mod.h header</b> (click to expand)</summary>

*Windhawk 2.0 alpha 1.* The header ships with the compiler, so a mod which includes it doesn't compile on 1.7.3.

Instead of pasting the snippet:

1. **Include the header**: `#include <windhawk_tool_mod.h>`
2. **Rename your callbacks** to the `WhTool_*` equivalents, as above
3. **Target `windhawk.exe`** in `@include`

```cpp
// ==WindhawkMod==
// @id           my-tool-mod
// @name         My Tool Mod
// @description  Runs in a dedicated process
// @version      1.0
// @include      windhawk.exe
// ==/WindhawkMod==

#include <windhawk_tool_mod.h>

HANDLE g_thread;

BOOL WhTool_ModInit() {
    Wh_Log(L">");
    g_thread = CreateThread(nullptr, 0, ThreadProc, nullptr, 0, nullptr);
    return !!g_thread;
}

void WhTool_ModSettingsChanged() {
    Wh_Log(L">");
}

void WhTool_ModUninit() {
    Wh_Log(L">");
    // Stop the thread and wait for it.
}
```

**Callbacks**

Each callback is optional - define only the ones you need.

These run in the mod's own process:

| Callback | Runs |
| --- | --- |
| `BOOL WhTool_ModInit()` | When the mod is loaded in its process. Returning `FALSE` ends the process. |
| `void WhTool_ModAfterInit()` | After `WhTool_ModInit`, once the hooks it set are applied. |
| `void WhTool_ModBeforeUninit()` | When the mod is about to be unloaded, while its hooks are still applied. |
| `void WhTool_ModUninit()` | When the mod is unloaded. The process exits right after. |
| `void WhTool_ModSettingsChanged()` | When the mod's settings change. |
| `void WhTool_ModSettingsChanged(BOOL* bReload)` | The same, for a mod which needs a fresh start: setting `*bReload` to `TRUE` ends the process, and the one launched for the settings change starts with the new settings. |
| `void WhTool_ModEntryPoint()` | On the process's main thread, in place of the program's own entry point. The process exits when it returns. |

*Windhawk 2.0 beta 1:* `WhTool_ModAfterInit`, `WhTool_ModBeforeUninit`, the `bReload` overload, and hybrid tool mods.

Keeping the process alive is still the mod's job, as with the snippet. `WhTool_ModEntryPoint` is the extra option the header adds: a message loop can run there, on the process's main thread.

**Other processes the mod targets**

A tool mod can target other programs too, such as `explorer.exe`. In those, it launches its dedicated process as a copy of that program, when it's loaded there and on each settings change. That's for a mod which has to run as that program.

A *hybrid* tool mod runs code of its own in the other programs it targets. It defines `WH_TOOL_MOD_HYBRID` before including the header, and the `Wh_*` callbacks for those programs, as in any mod. In the mod's own process, the `WhTool_*` callbacks run instead.

```cpp
// ==WindhawkMod==
// @id           my-hybrid-tool-mod
// @name         My Hybrid Tool Mod
// @description  Runs in a dedicated process and in explorer.exe
// @version      1.0
// @include      windhawk.exe
// @include      explorer.exe
// ==/WindhawkMod==

#define WH_TOOL_MOD_HYBRID
#include <windhawk_tool_mod.h>

// The mod's own process.
BOOL WhTool_ModInit() {
    Wh_Log(L">");
    return TRUE;
}

// explorer.exe.
BOOL Wh_ModInit() {
    Wh_Log(L">");
    return TRUE;
}

void Wh_ModUninit() {
    Wh_Log(L">");
}
```

The other programs a hybrid tool mod targets launch nothing by themselves. To run the mod's process as a copy of one of them, call `WhTool_LaunchProcess()` from `Wh_ModAfterInit`, and from `Wh_ModSettingsChanged` to launch it again on a settings change. `WhTool_LaunchProcess` must not be run during `Wh_ModInit`, hooks aren't yet active at that point.

A mod which targets `windhawk.exe` or a `windhawk-mod*.exe` host together with other programs must be a hybrid tool mod. Windhawk launches its process, and without the define, each of the other programs would launch one too.

</details>

<details>
<summary><b>Host processes and privilege levels</b> (click to expand)</summary>

*Windhawk 2.0 alpha 4.*

Windhawk ships three host executables beside `windhawk.exe`. They differ only in the privileges Windhawk launches them with, and a mod picks one by naming it in its include patterns:

| Include pattern | Host process | Runs as |
| --- | --- | --- |
| `windhawk.exe` | `windhawk-mod.exe` | The desktop user |
| `windhawk-mod.exe` | `windhawk-mod.exe` | The desktop user |
| `windhawk-mod-uiaccess.exe` | `windhawk-mod-uiaccess.exe` | The desktop user, with UIAccess |
| `windhawk-mod-elevated.exe` | `windhawk-mod-elevated.exe` | Elevated |

[UIAccess](https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-securityoverview) lets the mod drive and observe windows of processes at a higher integrity level, which is what an accessibility tool needs, without the mod running elevated.

**Being recognized as a tool mod**

- The include entry has to name the executable outright: no path, no wildcards. An `@include *` is not a request for a host.

**Picking a level**

A mod may name several hosts, and gets the highest level the install can provide, falling to the next one it names when a launch fails. Naming `windhawk-mod-elevated.exe` together with `windhawk-mod.exe` asks for elevation and settles for a normal host where elevation isn't available.

What's available depends on the install:

- With the service (a regular install), the normal and UIAccess levels are always available. The elevated level needs a user who can elevate, so a standard user doesn't get one.
- In portable mode, the daemon provides the normal level always, and the UIAccess and elevated levels only if the daemon itself runs elevated.

A mod which names only levels the install can't provide gets no host, and the reason is written to the Windhawk log.

</details>

## References

- [Original discussion (PR #1916)](https://github.com/ramensoftware/windhawk-mods/pull/1916#issuecomment-2889149966)