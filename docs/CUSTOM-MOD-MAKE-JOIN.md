# Custom mods: make/join compatibility

Automatic learning can locate and focus lobby fields even when your mod does not automatically focus the game-name field. The following QoL changes are optional improvements for faster keyboard navigation and initial field focus; preserve your other customizations when merging them into `data/global/ui/layouts`. The separate Original keyboard script still expects its established field-focus behavior.

* `creategamepanelhd.json`: in the root `CreateGamePanel.fields`, set `"defaultWidget": "GameNameInput"` (current QoL reference: line 6).
* `joingamepanelhd.json`: in the root `JoinGamePanel.fields`, set `"defaultWidget": "NameInput"` (line 9). This is the game-name input, not the game-list search input.
* `pauselayouthd.json`: root `PauseLayout.fields.defaultWidget` is `"SaveAndExit"` (line 6).
* `pauselayoutgardenhd.json`: root `PauseLayoutGarden.fields.defaultWidget` is `"Exit"` (line 7). Within `PauseTable` (line 116), retain `"generateFocusLinks": true` (line 136) and put all five rows in that same table, in order: `RowOptions`, `RowSaveAndExitGame`, `RowReturnToGame`, `RowLootFilter`, `RowChronicle` (lines 140, 161, 186, 211, 232). The original separate `PauseTableExtra` must be merged into this focus group. The Exit button retains `PausePanelMessage:ExitGame`. Simply setting generateFocusLinks does not fix the split focus groups.

Line numbers refer to the current QoL files and will change as the mod evolves. The relevant changes are root defaults and menu focus grouping; the party widgets and other QoL additions are not required for navigation.

The exit sequence uses Escape, Up four times, Down, Enter. Automatic learning checks field focus and can click Name when needed; autofocus reduces that recovery work. Without the QoL menu navigation changes, avoid leaving either of the bottom two menu entries highlighted before Make/Join. Plain direct mode remains subject to live testing. Failed-join dialogs must be dismissed with Escape. QoL's bare lobby also avoids expensive background scenes; preserve that fast transition if you substitute a custom lobby.

Calibration creates a separate selectable profile without changing Default. It records small visual references and field locations, not game passwords or full screenshots. All accounts using a profile need the same resolution and lobby layout. Character-select and Join-tab clicks are grouped into separate phases; aligned windows share one cursor position per phase. The cursor is restored after each phase. Offset windows require movement between their respective button positions.
