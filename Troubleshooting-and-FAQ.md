# Troubleshooting and FAQ

[Português (Brasil)](PT-Problemas-e-Perguntas) · [Home](Home)

## Why is the icon red? Why is nothing being recorded?

The icon is green **only** when recording is really active. The tooltip and the window say why it is not:

| Reason | What to do |
|---|---|
| Paused manually (the app also **starts paused**) | Click **Resume recording** in the tray menu or the window |
| A protected application is in front (browser, password manager) | It resumes by itself shortly after you leave it |
| The session is locked, or the foreground cannot be determined | Resumes when the context is clear again (after a short stability window) |
| A failure in collection or recording | Open the window; the reason is shown |

## A program I excluded or protected is still being recorded

Rules only take effect after you click **Apply**. If a bar says there are unsaved privacy changes, apply or discard them. Check the
**Privacy rules in effect** card on the Overview to see what is really in force and how many times each rule left something out.

For apps built on WebView2 or Electron (a chat app, for example), tick **Also leave out the programs it starts** on the rule, otherwise
only the main program is left out. See [Privacy Rules](Privacy-Rules).

## A Microsoft Store app is not in the list

Store apps installed for your user are listed even when not running. If one is missing, use **Detect the app in front** (bring it to the
front during the countdown) or **Browse for a file...**.

## Windows warns "Windows protected your PC"

Expected: the installer is not signed with a Windows code-signing certificate. Compare the hash with `SHA256SUMS.txt` (see
[Getting Started](Getting-Started)) and choose **More info > Run anyway** if it matches.

## Old icon after updating

Windows keeps program icons in a cache. If, after updating from an old version, the taskbar button or shortcuts still show an old icon,
restart Windows first. If it persists, rebuild the icon cache (nothing is lost; the taskbar flashes for a few seconds), in PowerShell:

```powershell
taskkill /f /im explorer.exe
Remove-Item "$env:LOCALAPPDATA\Microsoft\Windows\Explorer\iconcache*" -Force
Start-Process explorer.exe
```

Updating from a very old version may offer to restart Windows Explorer for you at the end of the installation; it is optional.

## A health source shows "unavailable"

That is not an error: the source does not exist on this machine (for example, no battery) or its last reading failed. See
[System Health](System-Health).

## I forgot the password of an exported file

It cannot be recovered. The app never keeps the password. Export the incident again from the app, with a new password.

## How do I delete everything?

Storage tab > **Delete everything**, then pause or uninstall. Or delete `%LOCALAPPDATA%\DeveloperBlackBox` while the app is closed.

## The disk is filling up

The app has ceilings for everything it writes (see [Storage and Limits](Storage-and-Limits)). If you build the project, the Rust `target`
folder is the usual cause: run `npm run space` and `npm run clean`.

## Where do I report a problem?

Open an [issue](https://github.com/GabrielVianaNunes/Developer-Black-Box/issues). In an incident, **Copy summary** gives you a short text
that is safe to paste: it has no notes, names or paths. **Please use made-up data only** in anything you post: the repository is public.
