# Getting Started

[Português (Brasil)](PT-Primeiros-Passos) · [Home](Home)

## Requirements

Windows 11. Nothing else: the installer needs **no administrator rights** and installs for your user only. (To build from source, see
[Contributing](Contributing).)

## Install

1. Download `Developer-Black-Box_<version>_x64-setup.exe` from the
   [latest Release](https://github.com/GabrielVianaNunes/Developer-Black-Box/releases/latest) (and `SHA256SUMS.txt` if you want to verify it).
2. Run it. **Keep the suggested folder**, `%LOCALAPPDATA%\Programs\Developer Black Box`: it is the default and the one known to work well,
   including the program icon.
3. You may choose another folder of your own (for example `C:\Users\<you>\Apps\Developer Black Box`). The installer refuses folders known
   not to work: Program Files (needs administrator rights) and folders directly inside `AppData\Local` or `AppData\Roaming` (Windows
   showed a generic icon there on a test PC). Updates keep using the folder you installed into.
4. The installer is **not signed with a Windows code-signing certificate**, so SmartScreen may warn "Windows protected your PC". That is
   expected for a personal project: choose **More info > Run anyway** if you trust the file. To confirm it is the same file as the
   Release, compare its hash:

```powershell
(Get-FileHash ".\Developer-Black-Box_<version>_x64-setup.exe" -Algorithm SHA256).Hash.ToLower()
```

The result must equal the line for that file in `SHA256SUMS.txt`. Each Release is also digitally signed, and the app checks that signature itself before installing an
update (see [Updates and Releases](Updates-and-Releases)).

## First run

- The app **starts paused**: nothing is recorded until you click **Resume recording** (or turn on **Start recording when the app opens**
  in the Privacy tab).
- A short guide opens on first launch (6 steps). It is skippable and can be reopened with the **?** button. The examples in it are inert
  and use made-up data.
- The language follows your Windows language and can be switched at any time at the top of the window.
- The icon sits in the tray. Closing the window does not stop the app: use **Exit** in the tray menu to quit.

## Open with Windows (optional)

In the Privacy tab, the app can start hidden in the tray when Windows starts. It always starts **paused** in that case.

## Update

Updating is optional and never automatic. See [Updates and Releases](Updates-and-Releases). After an update, a **What's new** window
appears once; you can turn it off or see it again in the Privacy tab.

## Uninstall

Use Windows **Installed apps**. Your recorded data is **not** deleted: use **Delete everything** in the Storage tab before uninstalling, or
delete the folder `%LOCALAPPDATA%\DeveloperBlackBox`.

## Next

- [Privacy Guard](Privacy-Guard): what it records and what it never does.
- [Privacy Rules](Privacy-Rules): choose which programs are left out.
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
