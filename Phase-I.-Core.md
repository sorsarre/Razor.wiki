# Overview

Razor has a specific pattern implementing its various objects (filters, counters, dress lists, hotkeys, etc):

- Each entity's class also has a static interface that manages a collection of its instances
- The static manager interface also manages UI representation — mostly by way of filling the lists in UI
- If the need arises, parts of MainWindow are called directly via a global reference

For Phase I, the goal is to remove the UI code from the core entities and place it somewhere closer to the actual UI code.

Unit tests are non-existent due to the UI tangle and the pervasive use of everything-is-a-global-static-manager-of-itself pattern.
Therefore, for Phase I any refactoring aside from relocating UI code is out of the scope for the sake of reduced review & testing effort.

Things to clean out in Phase I:

- [Agents](#agents)
- [Macros](#macros)
- [Core](#core) (except for Main.cs and ScreenCapture.cs, see core section on why)
- [Network](#network)
- [HotKeys](#hotkeys)
- [Scripts](#scripts)
- [Gumps](#gumps)
- [Filters](#filters)

Most issues in those usually boil down to a mix of these:

- UI management in object's static manager code
- MessageBox calls
- Some direct calls to MainWindow to invoke some UI logic
- WinForms clipboard (that's the most harmless one)

# DoD

- There should be no UI code in core features (macros, scripts, agents, counters, etc);
- Each part refactored should have a test plan written out and executed;
- All calls to UI should happen either as callbacks that the UI code subscribes to, or via some sort of frontend interface;
- Phase II will be focusing on cleaning up the remaining mess with Core initialization, end result — running headless.

# Issues by part

## Core

### Issues encountered in Core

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

## Macros

### Notes

There seems to be a targeting pattern -- if we request
targeting from UI, it is usually followed by a ShowMe()
in the callback. I wonder if that could be formalized
somehow?

### By-file breakdown

- Macro.cs
    - UI list management (display macro / current operation highlight)
    - UI wait timer management
    - MessageDialog
- Actions.cs
    - Much easier than it seems at a first glance o_O
    - Each action exposes it's own ToolStripMenuItem[] bunch
    - Some show main window stuff on re-targets
    - Possible solution:
        - Get rid of full stuff in actions themselves
        - For each action class, create a UI class that
            would do the stuff with window management and
            providing menu items. The 'after' stuff with UI
            could be done by way of a callback.
            Input boxes for editing go the same venue -- into
            UI class, which then modifies the underlying macro
            action.
- MacroManager.cs
    - UI TreeView management (macro dirs, macro variables, etc)
    - Some MainWindow.WaitDisplay management
    - MainWindow.PlayMacro
        - Change play button text to "Stop"
        - Disables "Record..." button
- MacroVariables.cs
    - One call to MainWindow.SaveMacroVariables()
        Which really just refreshes the macro variables list

## Agents

### Overview

All agent code follows a similar pattern informed by their UI implementation:
each agent has a combobox for picking agent instance and a set of buttons for
configuration and operation, as well as a list view to display a specific agent's
current configuration.

The only exception is Agents.cs -- it serves as the base class and also seems
to manage the combo box determining agent type currently displayed in the UI.

The biggest problem right now is that it's hard to isolate just one agent from the UI code. Gotta think of some solution that would let us do them one by one instead of the whole bunch.

### Typical problems

These are to some extent shared by all agents.

- UI list management (instance config)
- UI combo-box management (instance list)
- Configuring buttons
- Sending window management on targeting (showing MainWin on successful target)

### By-file breakdown

- UseOnceAgent.cs
- SellAgent.cs
- RestockAgent.cs
- BuyAgent.cs
- SearchExemptionAgent.cs
- OrganizerAgent.cs
- IgnoreAgent.cs
- ScavengerAgent.cs
- Agents.cs

## Network

### Overview

Mostly clean, but there are some MainWindow calls in Handlers.cs:

- CreateCharacter
    - MW.UpdateControlLocks()
- PlayCharacter
    - MW.UpdateControlLocks()
- SetSkillLock
    - MW.UpdateSkill(...)
- Skills
    - MW.RedrawSkills()
    - MW.UpdateSkill(...)
- LoginConfirm
    - MW.UpdateTitle() (shard & whatever)
- MobileStatus
    - MW.UpdateTitle() (player name)
- RunUOProtocolExtension
    - MW.MapWindow.UpdateMap() (custom party information)
    - MW.UpdateControlLocks() (feature negotiation)
- OnPartyMessage
    - MW.MapWindow.UpdateMap() (party stuff)

## HotKeys

### Overview

Each hotkey entry contains some UI stuff:

- It's tree node in UI tree view
- Label (that is a part of that tree node)

You can't create a hotkey without a tree node (or a label control
for that matter). These will have to be refactored somehow.

Current idea so far:

- Build tree on UI side
    - Load: iterate over all keys registered so far and feed them into the tree
    - Add/Remove/Update: via delegates

### By-file breakdown

- Misc.cs
    - MW.ToggleDamageTracker()
        - Changes checkbox state
        - Stops the tracker if World.Player == null
- HotKeys.cs
    - WinForms TreeNode
    - WinForms Keys
    - WinForms Label (part of the tree node?)

## Scripts

### Overview

TBD;

### By-file breakdown

- ScriptManager.cs
    - Script file tree
    - Script variables list
    - WinForms Clipboard calls
    - MW.LockScriptUI()
    - MW.RazorScriptEditorWindow?.LockScriptUI()
- Commands.cs
    - Unnecessary WinForms reference
    - ScriptManager.RedrawScriptVariables()
- ScriptVariables.cs
    - MW.SaveScriptVariables()
        - calls ScriptManager refresh script list
## Gumps

### Overview

These are almost clean — just a few calls to clipboard.
One of the easiest, really.

### By-file breakdown

- MobileInfoGump
    - Clipboard
- ItemInfoGump
    - Clipboard
- SystemMessagesGump
    - Clipboard

## Filters

Filters are done and in review as of writing. PR: https://github.com/markdwags/Razor/pull/175

**FIXME** Test plans for Filters