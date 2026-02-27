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

Currently, Windhawk doesn't have built-in functionality for running mods as standalone tools. However, there is a code snippet that can be added to a mod to make it run as part of a separate `windhawk.exe` process instead of being injected into `explorer.exe`.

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
    bool isExcluded = false;
    bool isToolModProcess = false;
    bool isCurrentToolModProcess = false;
    int argc;
    LPWSTR* argv = CommandLineToArgvW(GetCommandLine(), &argc);
    if (!argv) {
        Wh_Log(L"CommandLineToArgvW failed");
        return FALSE;
    }

    const PCWSTR excludeFlags[] = {
        L"-service",
        L"-service-start",
        L"-service-stop",
        L"-run-ui",
        L"-run-ui-as-admin",
        L"-run-ui-in-safe-mode",
        L"-service-start-and-run-ui",
        L"-check-for-updates",
        L"-new-updates-found",
        L"-app-settings-changed",
        L"-exit",
        L"-restart",
        L"-restart-bg",
    };

    for (int i = 1; !isExcluded && i < argc; i++) {
        for (const auto& flag : excludeFlags) {
            if (wcscmp(argv[i], flag) == 0) {
                isExcluded = true;
                break;
            }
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

**Note:** In some cases, the target can be changed from `windhawk.exe` to `explorer.exe` or another process, in case running in a specific process is required, for example for special capabilities.

## Future Plans

In the future, such functionality might become part of Windhawk itself, providing a cleaner first-class solution for "tool mods" that don't require injection capabilities.

## References

- [Original discussion (PR #1916)](https://github.com/ramensoftware/windhawk-mods/pull/1916#issuecomment-2889149966)
