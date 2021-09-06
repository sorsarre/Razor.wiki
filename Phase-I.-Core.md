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