# the digital card: decided, not fully built

Moved out of the planners' rules on Dec 25, 2026, because these say what the app does. A line leaves this page once it is built and checked; the code is the truth from then on. Where the app and a line differ, the newest of his own words wins, and this project's planner settles it.

## The app does something else today

- Roster sync source is flag-selected via `ROSTER_SOURCE` on Railway: unset or `sheet` = Google Sheets (current), `core` = SpotOn Core keyed API. Cutover is an env-var flip plus an admin-dashboard sync run; rollback is deleting the var.
  - Today, checked Dec 25, 2026: Sync always uses SpotOn Core. ROSTER_SOURCE is never read, the Google Sheets path is gone, and deleting the variable rolls nothing back.
