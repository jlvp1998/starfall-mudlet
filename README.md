# Starfall MUD Mudlet

Starfall MUD Mudlet is the Mudlet client made ready for Starfall Frontier
(adultlife.chrisduffley.com, port 4000). It is set up for screen readers
from the first start, has Starfall Frontier ready in its games list, and
installs the Starfall Frontier soundpack by itself.

This repository only holds the downloads. Starfall Mudlet is built from
Mudlet (https://www.mudlet.org) and, like Mudlet, is free software under
the GNU General Public License, version 2 or later.

## Version

The newest version is 1.0.1, built from Mudlet 5.1.0.

## Downloads

Always the newest version:

- Windows installer: https://github.com/jlvp1998/starfall-mudlet/releases/latest/download/Starfall-Mudlet-Setup.exe
- Mac with Apple silicon (M1 and later): https://github.com/jlvp1998/starfall-mudlet/releases/latest/download/Starfall-Mudlet-macOS-arm64.dmg
- Mac with Intel processor: https://github.com/jlvp1998/starfall-mudlet/releases/latest/download/Starfall-Mudlet-macOS-x86_64.dmg
- Linux AppImage (64-bit PC): https://github.com/jlvp1998/starfall-mudlet/releases/latest/download/Starfall-Mudlet-x86_64.AppImage

All versions: https://github.com/jlvp1998/starfall-mudlet/releases

## Installing on Windows

Run Starfall-Mudlet-Setup.exe. It installs for your Windows user only, so
it does not ask for an administrator. Windows may warn that the file is
from an unknown publisher: choose More info, then Run anyway.

## Installing on a Mac

1. Open the dmg file.
2. Copy Starfall Mudlet into the Applications folder (drag it onto the
   Applications shortcut, or select it, press Command C, open
   Applications and press Command V).
3. The app is not signed by Apple, so the first time macOS refuses to
   open it. Open it once anyway, close the warning, then go to System
   Settings, Privacy and Security, and choose Open Anyway next to the
   Starfall Mudlet message. Confirm with Open.
4. Or, in Terminal, run this one line, then open the app normally:
   xattr -dr com.apple.quarantine "/Applications/Starfall Mudlet.app"

Start it from Applications, not from inside the dmg, or it can't update
itself.

## Installing on Linux

Save the AppImage, make it executable (chmod +x
Starfall-Mudlet-x86_64.AppImage) and run it. Some systems need the
libfuse2 package for AppImages.

## First start

- Starfall Frontier is selected in the games list. Press Enter, or
  choose Connect.
- The soundpack installs itself into the profile and downloads its
  sounds while you play.
- Screen reader settings are on already: the game is told a screen
  reader is in use, new text is announced, Alt reaches the menus, Tab
  reaches buttons, Ctrl+Tab moves between the input line and the
  output, and the input line clears after each command.

## Updates

- Starfall Mudlet: it checks for a new version each time it starts, and
  from the Help menu, Check for updates. When there is one it asks Yes
  or No. Yes downloads and installs it, then starts it again.
- Soundpack: type spupdate in the game. It gets the newest soundpack and
  sounds. If the soundpack was removed from the profile, spupdate (or
  connecting) installs it again.
