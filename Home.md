Welcome!

For a while, I'll be documenting the effort to disentangle Razor's core mechanics from UI in general, and from WinForms in particular.

The goal is to enable alternative frontend implementations (cross-platform framework? in-game gumps?).

In a more remote perspective, it would also be good to enable unit testing in order to make it easier to fix/add stuff without unknowingly breaking some other features.

The plan so far has three phases:

- [Phase I. Core](Phase-I.-Core)
  - Remove UI code from various core mechanics (scripts, counters, agents, etc)
  - Create test plans for each part refactored, however shoddy
- Phase II. Headless
  - Split out engine initialization from UI init
  - Fence calls to UI behind an interface
  - Move core into a separate assembly
  - Create a stub UI loadable as a CUO plugin
  - ???????
  - Running Razor headless!
- Phase III. Housekeeping
  - Unit testing in the core, coverage and all
  - Refactoring the constructs preventing UT
  - Long, terrible road to decent coverage
  - Eternal glory, rofl
