# Komorebi Ultrawide Setup - Implementation Guide

## Overview

This guide configures Komorebi for an ultrawide monitor with:
- **3 named workspaces** created automatically on launch
- **UltrawideVerticalStack layout** on all 3 workspaces
- **Win-key hotkeys** via `whkd` (no AutoHotkey)
- **Clickable desktop shortcut** to launch the entire stack

---

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Komorebi | latest | `winget install LGUG2Z.komorebi` |
| whkd | >= 0.2.4 | `winget install LGUG2Z.whkd` |
| PowerShell | 5.1+ | Built-in |

> **Critical:** `whkd` must be >= 0.2.4 to support the `win` modifier. Check with: `whkd --version`

---

## Step 1: Registry Fix for `Win + L`

The `win` modifier in `whkd` intercepts key events before Windows sees them, **but** `Win + L` is handled at a lower level by Windows (session lock). You have two choices:

### Option A: Disable `Win + L` lock (recommended if you want `win + l` for "focus right")

```powershell
# Run as Administrator
$regPath = "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System"
if (!(Test-Path $regPath)) { New-Item -Path $regPath -Force | Out-Null }
Set-ItemProperty -Path $regPath -Name "DisableLockWorkstation" -Value 1
```

To re-enable later:
```powershell
Remove-ItemProperty -Path "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" -Name "DisableLockWorkstation"
```

### Option B: Avoid `win + l` entirely

Use `win + ;` (semicolon) or `win + '` (apostrophe) for "focus right" instead. See the `whkdrc` below.

---

## Step 2: Configure `komorebi.json`

Create/edit: `%USERPROFILE%\komorebi.json`

```json
{
  "$schema": "https://raw.githubusercontent.com/LGUG2Z/komorebi/master/schema.json",
  "app_specific_configuration_path": "$Env:USERPROFILE\applications.yaml",
  "window_hiding_behaviour": "Cloak",
  "cross_monitor_move_behaviour": "Insert",
  "default_workspace_padding": 10,
  "default_container_padding": 10,
  "border": true,
  "border_width": 4,
  "border_offset": -1,
  "border_colours": {
    "single": "#42a5f5",
    "stack": "#00a542",
    "monocle": "#ff3399",
    "unfocused": "#808080"
  },
  "monitors": [
    {
      "workspaces": [
        {
          "name": "main",
          "layout": "UltrawideVerticalStack",
          "layout_rules": [],
          "workspace_padding": 10,
          "container_padding": 10
        },
        {
          "name": "code",
          "layout": "UltrawideVerticalStack",
          "layout_rules": [],
          "workspace_padding": 10,
          "container_padding": 10
        },
        {
          "name": "comms",
          "layout": "UltrawideVerticalStack",
          "layout_rules": [],
          "workspace_padding": 10,
          "container_padding": 10
        }
      ]
    }
  ]
}
```

> **Note:** `UltrawideVerticalStack` is the exact layout name. It creates a main vertical pane on the left (or center) with stacked windows on the right - ideal for 21:9/32:9 monitors.

---

## Step 3: Configure `whkdrc`

Create/edit: `%USERPROFILE%\.config\whkdrc`

```bash
.shell pwsh

# ============================================
# NAVIGATION
# ============================================

# Focus directions
win + h         : komorebic focus left
win + j         : komorebic focus down
win + k         : komorebic focus up
win + l         : komorebic focus right

# Move windows
win + shift + h : komorebic move left
win + shift + j : komorebic move down
win + shift + k : komorebic move up
win + shift + l : komorebic move right

# ============================================
# WORKSPACES (named -- matches komorebi.json)
# ============================================

win + 1         : komorebic focus-workspace main
win + 2         : komorebic focus-workspace code
win + 3         : komorebic focus-workspace comms

# Move window to workspace
win + shift + 1 : komorebic move-to-workspace main
win + shift + 2 : komorebic move-to-workspace code
win + shift + 3 : komorebic move-to-workspace comms

# Move window to workspace AND follow it
win + ctrl + 1  : komorebic move-to-workspace main; komorebic focus-workspace main
win + ctrl + 2  : komorebic move-to-workspace code; komorebic focus-workspace code
win + ctrl + 3  : komorebic move-to-workspace comms; komorebic focus-workspace comms

# ============================================
# LAYOUT & WINDOW MANAGEMENT
# ============================================

# Layout toggles
win + m         : komorebic toggle-monocle
win + f         : komorebic toggle-float
win + t         : komorebic toggle-transparency
win + p         : komorebic toggle-pause

# Resize main axis
win + alt + h   : komorebic resize-axis horizontal decrease
win + alt + l   : komorebic resize-axis horizontal increase
win + alt + j   : komorebic resize-axis vertical decrease
win + alt + k   : komorebic resize-axis vertical increase

# Stack operations
win + s         : komorebic cycle-stack next
win + shift + s : komorebic cycle-stack previous
win + a         : komorebic stack-all
win + shift + a : komorebic unstack-all

# Promote window to main pane
win + enter     : komorebic promote

# Retile workspace
win + r         : komorebic retile

# ============================================
# WORKSPACE-SPECIFIC ACTIONS
# ============================================

# Change layout (if you ever want to deviate from UltrawideVerticalStack)
win + shift + b : komorebic change-layout bsp
win + shift + c : komorebic change-layout columns
win + shift + u : komorebic change-layout ultrawideverticalstack

# ============================================
# MISC
# ============================================

# Minimize / Close
win + shift + q : komorebic close
win + shift + m : komorebic minimize

# Reload whkd config
win + shift + r : taskkill /f /im whkd.exe; Start-Process whkd

# Quit komorebi
win + shift + e : komorebic stop
```

---

## Step 4: Create the Launcher Script

Create: `%USERPROFILE%\start-komorebi.ps1`

```powershell
<#
.SYNOPSIS
    Launches Komorebi with whkd, yasb (optional), and ensures 3 named workspaces.
.DESCRIPTION
    - Starts komorebi daemon
    - Starts whkd (reads whkdrc for Win-key bindings)
    - Starts yasb status bar (optional -- remove if not using)
    - Ensures all 3 named workspaces from komorebi.json are active
.NOTES
    Run this script once per session. Safe to re-run (idempotent-ish).
#>

$ErrorActionPreference = "Stop"

# PATHS
$KomorebiConfig = "$Env:USERPROFILE\komorebi.json"
$WhkdConfig     = "$Env:USERPROFILE\.config\whkdrc"

# FUNCTIONS
function Test-ProcessRunning($name) {
    return [bool](Get-Process -Name $name -ErrorAction SilentlyContinue)
}

function Start-IfNotRunning($name, $argList, $windowStyle = "Hidden") {
    if (Test-ProcessRunning $name) {
        Write-Host "  [SKIP] $name already running" -ForegroundColor DarkGray
        return
    }
    Write-Host "  [START] $name" -ForegroundColor Green
    Start-Process -FilePath $name -ArgumentList $argList -WindowStyle $windowStyle
    Start-Sleep -Milliseconds 500
}

# MAIN
Write-Host "`n==========================================" -ForegroundColor Cyan
Write-Host "   Komorebi Ultrawide Launcher" -ForegroundColor Cyan
Write-Host "==========================================`n" -ForegroundColor Cyan

# Validate configs exist
if (!(Test-Path $KomorebiConfig)) {
    throw "komorebi.json not found at: $KomorebiConfig"
}
if (!(Test-Path $WhkdConfig)) {
    throw "whkdrc not found at: $WhkdConfig"
}

# 1. Start komorebi daemon
Start-IfNotRunning "komorebi" "--config `"$KomorebiConfig`"" "Hidden"

# 2. Start whkd (Win-key daemon)
Start-IfNotRunning "whkd" "" "Hidden"

# 3. Start yasb status bar (optional -- remove these 2 lines if not using)
# Start-IfNotRunning "yasb" "" "Hidden"

# 4. Wait for komorebi to initialize
Write-Host "`n  [WAIT] Initializing komorebi..." -ForegroundColor Yellow
Start-Sleep -Seconds 2

# 5. Ensure all 3 named workspaces exist by focusing them
#    (komorebi.json defines them; this just activates them)
Write-Host "`n  [SETUP] Ensuring 3 named workspaces..." -ForegroundColor Yellow
$workspaces = @("main", "code", "comms")
foreach ($ws in $workspaces) {
    komorebic focus-workspace $ws 2>$null | Out-Null
    Start-Sleep -Milliseconds 200
    Write-Host "    OK Workspace '$ws' ready" -ForegroundColor DarkGreen
}

# Return to main workspace
komorebic focus-workspace main | Out-Null

# 6. Summary
Write-Host "`n==========================================" -ForegroundColor Green
Write-Host "   Komorebi is ready!" -ForegroundColor Green
Write-Host "==========================================" -ForegroundColor Green
Write-Host "  Win+1  -> main   (UltrawideVStack)" -ForegroundColor Green
Write-Host "  Win+2  -> code   (UltrawideVStack)" -ForegroundColor Green
Write-Host "  Win+3  -> comms  (UltrawideVStack)" -ForegroundColor Green
Write-Host "  Win+HJKL -> navigate" -ForegroundColor Green
Write-Host "  Win+Shift+HJKL -> move windows" -ForegroundColor Green
Write-Host "==========================================`n" -ForegroundColor Green

# Keep window open briefly so user sees status
Start-Sleep -Seconds 3
```

### Make the script executable without policy issues

```powershell
# Run once in PowerShell (as Admin) to allow local scripts:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

## Step 5: Create the Clickable Desktop Icon

### 5A. Create a `.vbs` wrapper (hides PowerShell window)

Create: `%USERPROFILE%\start-komorebi.vbs`

```vbscript
' Launch Komorebi silently via PowerShell
Set WshShell = CreateObject("WScript.Shell")
profile = WshShell.ExpandEnvironmentStrings("%USERPROFILE%")
WshShell.Run "powershell.exe -ExecutionPolicy Bypass -WindowStyle Hidden -File """ & profile & "\start-komorebi.ps1"""", 0, False
Set WshShell = Nothing
```

### 5B. Create the Desktop Shortcut

Run this PowerShell snippet to create the shortcut automatically:

```powershell
$WshShell = New-Object -ComObject WScript.Shell

$Shortcut = $WshShell.CreateShortcut("$Env:USERPROFILE\Desktop\Komorebi Ultrawide.lnk")
$Shortcut.TargetPath = "wscript.exe"
$Shortcut.Arguments = '"' + "$Env:USERPROFILE\start-komorebi.vbs" + '"'
$Shortcut.WorkingDirectory = "$Env:USERPROFILE"
$Shortcut.IconLocation = "C:\Windows\System32\shell32.dll,160"
$Shortcut.Description = "Launch Komorebi with 3 UltrawideVerticalStack workspaces"
$Shortcut.WindowStyle = 7
$Shortcut.Save()

Write-Host "Shortcut created on Desktop!" -ForegroundColor Green
```

### 5C. Optional: Pin to Taskbar

1. Right-click the new desktop shortcut
2. Click **"Pin to taskbar"**
3. (Or drag the shortcut to the taskbar)

---

## Step 6: First-Time Setup Checklist

```
[ ] Install/Update Komorebi    -> winget install LGUG2Z.komorebi
[ ] Install/Update whkd        -> winget install LGUG2Z.whkd
[ ] Verify whkd >= 0.2.4        -> whkd --version
[ ] Apply Win+L registry fix   -> See Step 1 (if using win+l)
[ ] Create komorebi.json       -> See Step 2
[ ] Create whkdrc              -> See Step 3
[ ] Create start-komorebi.ps1  -> See Step 4
[ ] Set execution policy       -> Set-ExecutionPolicy RemoteSigned
[ ] Create VBS wrapper         -> See Step 5A
[ ] Create desktop shortcut    -> See Step 5B
[ ] Double-click shortcut to test
```

---

## Daily Workflow

| Action | Hotkey |
|--------|--------|
| Launch everything | **Double-click** "Komorebi Ultrawide" on Desktop |
| Switch to main workspace | `Win + 1` |
| Switch to code workspace | `Win + 2` |
| Switch to comms workspace | `Win + 3` |
| Move window to workspace | `Win + Shift + 1/2/3` |
| Move window + follow it | `Win + Ctrl + 1/2/3` |
| Focus left/down/up/right | `Win + H/J/K/L` |
| Move window direction | `Win + Shift + H/J/K/L` |
| Toggle float | `Win + F` |
| Toggle monocle (fullscreen) | `Win + M` |
| Promote to main pane | `Win + Enter` |
| Retile workspace | `Win + R` |
| Reload whkd config | `Win + Shift + R` |
| Stop komorebi | `Win + Shift + E` |

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `win` key not working in whkd | Upgrade whkd to >= 0.2.4; verify with `whkd --version` |
| `Win + L` still locks PC | Registry fix not applied; reboot after regedit, or avoid `win+l` binding |
| Workspaces not named | Check `komorebi.json` syntax; run `komorebic focus-workspace main` manually to test |
| Layout not UltrawideVerticalStack | Verify exact spelling: `UltrawideVerticalStack` (case-sensitive in some versions) |
| Shortcut doesn't launch | Check `start-komorebi.ps1` path in VBS; ensure execution policy is `RemoteSigned` |
| whkd not starting | Check `~/.config/whkdrc` exists; run `whkd` manually in terminal to see errors |
| Black screen / windows invisible | Check `window_hiding_behaviour` in `komorebi.json` -- try `"Minimize"` instead of `"Cloak"` |

---

## File Map

```
%USERPROFILE%/
|-- komorebi.json              <- Workspace & layout config
|-- .config/
|   |-- whkdrc                 <- Win-key hotkey definitions
|-- start-komorebi.ps1         <- Launcher script
|-- start-komorebi.vbs         <- Silent wrapper (no PS window)
|-- Desktop/
    |-- Komorebi Ultrawide.lnk <- Your clickable icon
```

---

Last updated: 2026-07-27