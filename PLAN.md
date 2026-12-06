# WSL Manager — PowerShell WPF GUI

## Context
User wants a desktop GUI to manage WSL instances whose VHDX files live in `D:\WSL`. Current state (verified):
- WSL 2.6.3, Windows PowerShell 5.1, one distro `Ubuntu-24.04` (BasePath `D:\WSL`, `D:\WSL\ext4.vhdx`, ~108 GB).
- `%USERPROFILE%\.wslconfig` has `[wsl2] networkingMode=mirrored, memory=24GB, swap=8GB`.
- Project folder `C:\Users\simon\Documents\VSCode\WSLManagement` is empty.

Decisions from user:
- **Resources**: profile switching — CPU/RAM/swap stored per instance; on start, `.wslconfig` is rewritten and the WSL VM restarted if the profile differs (WSL2 has one shared VM). Per-instance VHDX max size also manageable.
- **Naming**: show `Display Name (real-name)`; support both a friendly display name + description (metadata) and an actual distro rename.
- **Create from**: online distro list, clone existing instance, import existing `.vhdx` in place.

## Files
```
WSLManagement\
  PLAN.md                 # copy of this plan (first step of implementation)
  WSLManager.ps1          # entry point: loads modules, XAML, wires events (STA check / relaunch with -STA)
  WSLManager.xaml         # WPF window layout
  lib\Wsl.psm1            # wsl.exe + registry wrappers
  lib\Metadata.psm1       # D:\WSL\wslmanager.json read/write
  lib\WslConfig.psm1      # .wslconfig INI parse/write (preserves unknown keys/sections)
  Start-WSLManager.cmd    # double-click launcher: powershell -STA -ExecutionPolicy Bypass -File WSLManager.ps1
```

## lib\Wsl.psm1 (core)
- `Invoke-Wsl` — runs `wsl.exe` with `$env:WSL_UTF8=1` (fixes the UTF-16 output seen above), returns stdout/exit code; throws on nonzero.
- `Get-WslInstance` — enumerate `HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss\{GUID}` (DistributionName, BasePath, Version, DefaultUid, default distro from parent key `DefaultDistribution`) merged with state from `wsl -l -v`. Key = GUID (stable across renames). VHDX path = `BasePath\ext4.vhdx`; size via `Get-Item`.
- `Get-WslOsInfo` — `wsl -d X -- cat /etc/os-release`, parse `PRETTY_NAME`, `ID`, `VERSION_ID`; also `uname -r`. Only called for running instances or on explicit "Refresh OS"; result cached in metadata so stopped instances still show OS without booting them.
- `Start-WslInstance` — background keep-alive: `Start-Process wsl.exe -ArgumentList '-d',X,'--exec','sleep','infinity' -WindowStyle Hidden` (prevents idle shutdown). Separate "Open terminal" button: `wt.exe -p`/fallback `wsl.exe -d X` in new console.
- `Stop-WslInstance` — `wsl --terminate X` (also kills keep-alive process). `Restart-WslInstance` = stop + start.
- `New-WslFromOnline` — `wsl --install <Distro> --name <Name> --location D:\WSL\<Name> --no-launch`; then first-launch for user creation in a visible console.
- `New-WslClone` — `wsl --export Src <tmp>.vhdx --format vhd` → `wsl --import <Name> D:\WSL\<Name> <tmp>.vhdx --vhd`; copy source DefaultUid to new registry entry; delete tmp.
- `Register-WslVhdx` — `wsl --import-in-place <Name> <path.vhdx>`.
- `Remove-WslInstance` — `wsl --unregister X` (deletes VHDX — confirmation dialog requiring typing the name); remove metadata entry and empty folder.
- `Rename-WslInstance` — only when stopped: set `DistributionName` in the GUID registry key; update Windows Terminal is out of scope (warn in dialog).
- `Resize-WslDisk` — `wsl --manage X --resize <size>` (stopped only).
- `Get-WslOnlineList` — `wsl --list --online` parsed.
- Long operations (install/export/import) run via a runspace/`Start-Job` with a progress indicator so the UI doesn't freeze; UI updates via `Dispatcher.Invoke`.

## lib\Metadata.psm1
`D:\WSL\wslmanager.json`, keyed by distro GUID:
```json
{ "{guid}": { "displayName": "...", "description": "...", "os": {"pretty":"Ubuntu 24.04.1 LTS","kernel":"..."},
  "resources": { "processors": 4, "memory": "8GB", "swap": "4GB" }, "created": "..." } }
```
Missing entries default to displayName = real name, resources = null (= "use current global").

## lib\WslConfig.psm1 + profile switching
- Parse `.wslconfig` into ordered sections/keys; write back preserving everything (e.g. `networkingMode=mirrored`), only touching `processors`, `memory`, `swap` under `[wsl2]`.
- Also store a "Default" profile (snapshot of the current values on first run) used for instances without a profile.
- On Start/Restart: if the instance's profile ≠ effective values → if other instances are running, prompt ("Applying profile X restarts WSL and stops: A, B. Continue?") → write `.wslconfig` → `wsl --shutdown` → start instance. Status bar shows the currently active profile + which instance set it.
- Validate input: processors ≤ `[Environment]::ProcessorCount`, memory ≤ physical RAM (`Get-CimInstance Win32_ComputerSystem`).

## GUI (WSLManager.xaml)
- **Left**: DataGrid — Name column `Display Name (real-name)`, State (colored), OS, WSL ver, VHDX size, profile summary (e.g. `4 CPU / 8GB`), default-distro star.
- **Toolbar**: New ▾ (Online / Clone / Import VHDX), Start, Stop, Restart, Open Terminal, Delete, Refresh, Shutdown all.
- **Right detail panel** for selection: editable Display name, Description, Real name (Rename button, enabled when stopped), OS info + "Refresh OS", Resources (CPU, Memory, Swap, Disk max size + Apply), Set as default, Open folder.
- **Status bar**: active resource profile, last operation result/errors.
- Auto refresh state every 5 s via `DispatcherTimer` (`wsl -l -v` only — cheap).
- Create dialogs: small XAML windows — online list picker + name; clone source picker + name; VHDX file picker + name. Default target folder `D:\WSL\<Name>`; validate name (`^[A-Za-z0-9._-]+$`, unique).

## Notes / caveats
- Existing Ubuntu lives at `D:\WSL\ext4.vhdx` root — left as-is; new instances get subfolders.
- No admin rights required for any of these operations.
- Profile switching necessarily stops all running instances when it changes values — surfaced clearly in the UI.

## Verification
1. Launch via `Start-WSLManager.cmd`; Ubuntu-24.04 appears with state, VHDX size, OS (after Refresh OS).
2. Set display name/description → restart app → persisted in `D:\WSL\wslmanager.json`.
3. Start/Stop/Restart Ubuntu; confirm with `wsl -l -v`; confirm keep-alive keeps it Running.
4. Set a profile (e.g. 4 CPU / 8GB) and start → `.wslconfig` updated with `networkingMode` preserved; inside distro `nproc` = 4, `free -g` ≈ 8.
5. Create from online (e.g. Debian) into `D:\WSL\Debian-test`; clone Ubuntu to `Ubuntu-clone`; rename clone while stopped; delete both → folders/registry/metadata cleaned.
6. Import-in-place a VHDX (use exported clone vhdx) and verify it runs.
7. Back up `.wslconfig` before testing (app also writes `.wslconfig.bak` before each change).
