# Overview

Razor has a specific pattern implementing its various objects (filters, counters, dress lists, hotkeys, etc):

- Each entity's class also has a static interface that manages a collection of its instances
- The static manager interface also manages UI representation — mostly by way of filling the lists in UI
- If the need arises, parts of MainWindow are called directly via a global reference

For Phase I, the goal is to remove the UI code from the core entities and place it somewhere closer to actual UI code.

Unit tests are non-existent due to the UI tangle and the pervasive use of everything-is-a-global-static-manager-of-itself pattern.
Therefore, for Phase I any refactoring aside from relocating UI code is out of the scope for the sake of reduced review & testing effort.

Things to clean out in Phase I:

- Agents
- Macros
- Core (except for Main.cs and ScreenCapture.cs, see core section on why)
- Network
- HotKeys
- Scripts
- Gumps
- Filters

Most issues in those usually boil down to a mix of these:

- UI management in object's static manager code
- MessageBox calls
- Some direct calls to MainWindow to invoke some UI logic
- WinForms clipboard (that's the most harmless one)

# Issues by part

## Core

### Issues encountered in Core (Phase I)

- UI list management (4x)
- Hotkey management at runtime (HotKey is not thread-safe atm, gotta be split first)
- Show Razor window calls (usually come on targeting callbacks)
- MapWindow notifications in Player/Mobile
- MessageBox.Show in a few places
- Engine initialization is heavily intermixed with UI code (see Main.cs)


### By-file breakdown

- FriendsManager.cs
    - UI list management (2x, groups + members in each)
    - HotKey at runtime
    - Show razor window thing
- DressList.cs
    - UI list management (2x, lists + items in each)
    - HotKey management at runtime
- Player.cs
    - Notify MapWindow: OnMapChange
    - Notify MW in OnPositionChanging
- ScreenCapture.cs
    - UI list management (screenshot files)
    - Sufficiently self-contained
    - Has dead code
    - Ideally -- fence off and expose by interface
    - Ignore for now as it doesn't leak
- Main.cs
    - Lots of UI code -- splash, welcome, client init
    - Lots of domain code -- configs, assembly initialization, whatever
    - Ignore for now, this file should be one of the last
- Mobile.cs
    - MapWindow notification
- Counters.cs
    - UI list management
    - MessageBox
- Spells.cs
    - MessageBox
- Utility.cs
    - MessageBox