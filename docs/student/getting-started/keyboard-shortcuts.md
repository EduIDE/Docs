---
title: Keyboard Shortcuts
description: Which shortcuts work in a browser tab, how to get the usual ones back, and how to change them.
---

# Keyboard Shortcuts

EduIDE runs in your browser, so a few shortcuts you know from other editors work differently.
This page lists the ones that differ and shows how to get the usual ones back.

## Why some shortcuts differ

In a browser tab, the browser keeps Ctrl/Cmd+W, Ctrl/Cmd+T, Ctrl/Cmd+N, Ctrl/Cmd+Shift+T, Ctrl/Cmd+Shift+N and Ctrl+Tab for itself.
The IDE never receives them, so it cannot react to them.

Ctrl/Cmd+W closes the browser tab, not a file.
Before it does, EduIDE asks "Leave site?", so you do not lose your session by accident.
This question is new in 3.2.0.
To ask only when you have unsaved changes, set `application.confirmExit` to `ifRequired` in **File > Preferences > Settings**.
If the tab closes anyway, open the session again from the landing page; it keeps running on the server.

The first time you open EduIDE in a browser, a tip about this appears for 15 seconds.

## In a browser tab

| Windows / Linux | macOS | Action |
|---|---|---|
| Alt+W | Option+W | Close file |
| Alt+Shift+W | Option+Shift+W | Close all files |
| Alt+N | Option+N | New file |
| Alt+Shift+T | Option+Shift+T | Reopen closed file |
| Ctrl+Alt+D | Cmd+Alt+D | Next file |
| Ctrl+Alt+A | Cmd+Alt+A | Previous file |
| Ctrl+P | Cmd+P | Go to file |
| Ctrl+Shift+P | Cmd+Shift+P | Command palette |
| Ctrl+\` | Ctrl+\` | Terminal |
| Ctrl+J | Cmd+J | Toggle bottom panel |

On a Mac, Cmd+Alt+D is the system shortcut that shows and hides the Dock, so it does not reach the browser by default.
Use Cmd+P (go to file) to switch files, or use the installed app or full screen, where Ctrl+Tab works.

## Get the usual shortcuts back

You have two options.

### Option 1: install EduIDE as an app

In Chrome or Edge, install EduIDE as an app.
Since 3.2.0, the landing page is installable.
On the landing page, click the install icon in the address bar.
You can also open the browser menu and choose **Install EduIDE**, or **Save and share > Install page as app**.
Sessions you start or open from the installed landing page open in the same app window.

In the app window, the usual shortcuts work:

| Windows / Linux | macOS | Action |
|---|---|---|
| Ctrl+W | Cmd+W | Close file |
| Ctrl+N | Cmd+N | New file |
| Ctrl+Shift+T | Cmd+Shift+T | Reopen closed file |
| Ctrl+Tab | Ctrl+Tab | Next file |
| Ctrl+Shift+Tab | Ctrl+Shift+Tab | Previous file |

### Option 2: full screen with all shortcuts

Click the full screen button (icon "screen full") at the right end of the menu bar, in the top right corner of the IDE.
Its tooltip explains the shortcuts.
Alternatively, choose **View > Appearance > Full Screen with All Shortcuts**, or run **Full Screen with All Shortcuts** from the command palette.
This works in Chrome and Edge only.
You get the same shortcuts as in the app.

Chrome and Edge may ask once for permission to use the keyboard (Keyboard Lock).
Allow it.
If you decline, full screen still works, but the browser keeps its shortcuts.

To leave full screen, click the same button again, or hold Esc.

## Terminal shortcuts on Linux and Windows

In a browser tab, the browser takes three shell shortcuts of the terminal:

- Ctrl+W (delete word)
- Ctrl+N (next history entry)
- Ctrl+T (swap characters)

In the installed app and in full screen, the shell gets Ctrl+W and Ctrl+N.
In a browser tab, use these instead:

| Instead of | Use |
|---|---|
| Ctrl+W | Alt+Backspace (Option+Backspace on macOS) |
| Ctrl+N | Down arrow |

## Change shortcuts yourself

Open **File > Preferences > Keyboard Shortcuts**.
There you can search for an action and assign your own keys.
