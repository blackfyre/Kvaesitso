# favorites-folders Specification

## Purpose

Turns pinned tags into home-screen folders in the Favourites grid and the clock widget's dock: a folder icon that previews its contents, launches its first item on tap and opens on long-press.

## Requirements

### Requirement: Pinned tags appear as folders in the Favourites grid

When no tag filter is selected, the Favourites grid SHALL show every pinned tag as a folder icon, labelled with the tag's name (or its custom label), before the other favourites, in the order of the Favourites editor's Tags section. The tag chip row above the grid SHALL keep its current behaviour. When a tag filter is selected, the grid SHALL show that tag's items as it does today, without folder icons.

#### Scenario: Folders lead the grid

- **WHEN** tags Work and Games are pinned in that order in the Favourites editor and no tag filter is selected
- **THEN** the Favourites grid starts with the folders Work and Games, followed by the other favourites

#### Scenario: Chip row unchanged

- **WHEN** tag Work is pinned
- **THEN** the chip row above the grid still shows a Work chip, and tapping it filters the grid to Work's items

#### Scenario: Tag filter selected

- **WHEN** the user selects the Work chip
- **THEN** the grid shows Work's items and no folder icons

#### Scenario: Unpinned tag

- **WHEN** the user unpins tag Work in the Favourites editor
- **THEN** the Work folder no longer appears in the grid

### Requirement: Pinned tags appear as folders in the dock

The clock widget's dock SHALL show as a folder every pinned tag whose "Show in dock" option is on, before the other dock items, in the order of the Favourites editor's Tags section. Folders SHALL count towards the dock's capacity of grid columns × dock rows; when such folders fill it, the dock SHALL show only folders. A tag that is not pinned, or whose "Show in dock" option is off, SHALL NOT appear in the dock. An item that belongs to a tag shown in the dock SHALL NOT also appear in the dock on its own, whether it is frequently used or pinned; the next item takes its slot. Folders in the dock SHALL look and behave as folders in the Favourites grid do: the same icon, tap, long-press and drag behaviour. The dock SHALL keep showing no labels.

#### Scenario: Folder leads the dock

- **WHEN** tag Home is pinned with "Show in dock" on, Termux and Brave are pinned favourites, and the dock is enabled
- **THEN** the dock starts with the Home folder, followed by Termux and Brave

#### Scenario: Pinned folder without the option stays out

- **WHEN** tags Home and Work are pinned, only Home has "Show in dock" on, and the dock is enabled
- **THEN** the dock shows the Home folder and not the Work folder
- **AND** the Favourites grid shows both folders

#### Scenario: Dock capacity

- **WHEN** the grid has 5 columns, the dock has 1 row, tags Home and Work are pinned with "Show in dock" on, and 6 other items are pinned
- **THEN** the dock shows Home, Work and the first 3 of the other items

#### Scenario: Folder items are not repeated

- **WHEN** tag Home holds Home Assistant and Reolink, is shown in the dock, and Reolink is among the most used apps
- **THEN** the dock shows the Home folder and does not show Reolink on its own
- **AND** the slot Reolink would have taken goes to the next frequently used or pinned item

#### Scenario: Unpinned tag stays out

- **WHEN** tag Home has "Show in dock" on and the user unpins it in the Favourites editor
- **THEN** the Home folder no longer appears in the dock

#### Scenario: Re-pinned tag returns

- **WHEN** tag Home has "Show in dock" on, was unpinned, and the user pins it again
- **THEN** the Home folder appears in the dock again

#### Scenario: Tap in the dock

- **WHEN** tag Home holds Home Assistant, Reolink in that order, is shown in the dock, and the user taps the Home folder there
- **THEN** Home Assistant launches

### Requirement: Folder icon previews its contents

A folder's icon SHALL show a mini-grid of the icons of the first items in the tag's stored order, up to four, in the launcher's icon shape. It SHALL update when the tag's items or their order change. If the user has set a custom icon for the tag, the folder SHALL show that icon instead. A tag with no resolvable items SHALL show an empty folder.

The tag editor SHALL offer, per tag, an option to use the first item's icon. When it is on, the folder SHALL show the icon of the first resolvable item in the tag's stored order, as that item is shown elsewhere in the launcher (including its own custom icon and the icon pack), and SHALL follow changes to the order. If the tag has no resolvable items, the folder SHALL show an empty folder. The option and a custom icon are mutually exclusive: choosing an icon or an emoji SHALL turn the option off, and turning the option on SHALL replace the custom icon. Turning the option off SHALL return the folder to the mini-grid. The option SHALL survive backup and restore.

#### Scenario: Preview follows the order

- **WHEN** tag Work holds Mail, Calendar, Docs, Chat, Drive in that order
- **THEN** the Work folder icon shows Mail, Calendar, Docs and Chat

#### Scenario: Reorder updates the preview

- **WHEN** the user moves Drive to the first position of tag Work and saves
- **THEN** the Work folder icon shows Drive, Mail, Calendar and Docs

#### Scenario: Custom icon wins

- **WHEN** the user has chosen a custom icon for tag Work
- **THEN** the Work folder shows that icon, not the mini-grid

#### Scenario: First item's icon

- **WHEN** tag Work holds Mail, Calendar in that order and the user turns on the first item's icon option for Work and saves
- **THEN** the Work folder shows Mail's icon, and other folders still show their mini-grid or custom icon

#### Scenario: First item's icon follows reorders

- **WHEN** the first item's icon option is on for tag Work and the user moves Calendar to the first position and saves
- **THEN** the Work folder shows Calendar's icon

#### Scenario: Picking an icon replaces the option

- **WHEN** the first item's icon option is on for tag Work and the user picks an emoji as Work's icon and saves
- **THEN** the Work folder shows the emoji and the option is off

#### Scenario: Turning the option off

- **WHEN** the first item's icon option is on for tag Work and the user turns it off and saves
- **THEN** the Work folder shows the mini-grid

#### Scenario: Survives backup

- **WHEN** the first item's icon option is on for tag Work and the user backs up and restores the launcher
- **THEN** the Work folder still shows its first item's icon

### Requirement: Tap launches the first item

A tap on a folder SHALL launch the first item in the tag's stored order that launches successfully, and SHALL record that launch for that item as a launch from the Favourites grid would. If no item launches, the tap SHALL open the folder.

#### Scenario: Tap launches the first item

- **WHEN** tag Work holds Mail, Calendar and the user taps the Work folder
- **THEN** Mail launches

#### Scenario: Empty folder

- **WHEN** tag Work has no resolvable items and the user taps the Work folder
- **THEN** the Work folder opens

### Requirement: Long-press opens the folder

A long-press on a folder SHALL give haptic feedback and open the folder from the icon: a popup that shows the tag's name and its items as a grid in stored order. Tapping an item in the popup SHALL launch it. The popup SHALL offer an action that opens the tag editor for that tag. Back, or a tap outside the popup, SHALL close it. The popup SHALL close when the launcher leaves the screen, including when an item launches from it.

#### Scenario: Open and launch

- **WHEN** the user long-presses the Work folder and taps Calendar in the popup
- **THEN** Calendar launches

#### Scenario: Launch closes the folder

- **WHEN** the user launches Calendar from the open Work folder and returns to the home screen
- **THEN** the Work folder is closed

#### Scenario: Edit from the folder

- **WHEN** the user long-presses the Work folder and chooses the edit action
- **THEN** the tag editor opens for tag Work

#### Scenario: Close

- **WHEN** the folder popup is open and the user presses back
- **THEN** the popup closes and nothing launches

### Requirement: Folder gestures do not take over scrolling or scaffold gestures

A drag that starts on a folder icon SHALL behave exactly as a drag that starts on any other favourite does: it scrolls the widget column, and it triggers whatever the launcher does for that drag elsewhere in the grid. A folder SHALL NOT open on a drag.

#### Scenario: Vertical drag on a folder

- **WHEN** the user drags vertically starting on a folder icon
- **THEN** the widget column scrolls and no folder opens

#### Scenario: Horizontal drag on a folder

- **WHEN** the user swipes horizontally starting on a folder icon
- **THEN** the result is the same as for the same swipe starting on another favourite in the grid, and no folder opens

### Requirement: Per-folder "Show in dock" option

The tag editor SHALL offer, per tag, a "Show in dock" option. It SHALL be off for a tag that has never had it turned on. Turning it on or off SHALL take effect in the dock when the tag editor saves, without other changes to the tag. The option SHALL follow the tag when the tag is renamed. The option SHALL survive backup and restore; restoring a backup that holds no value for a tag SHALL leave that tag's option off.

#### Scenario: Turn the option on

- **WHEN** tag Work is pinned, its option is off, and the user turns "Show in dock" on in the tag editor and saves
- **THEN** the Work folder appears in the dock

#### Scenario: Turn the option off

- **WHEN** tag Home is shown in the dock and the user turns "Show in dock" off in the tag editor and saves
- **THEN** the Home folder no longer appears in the dock
- **AND** it still appears in the Favourites grid

#### Scenario: Rename keeps the option

- **WHEN** tag Home has "Show in dock" on and the user renames it to House
- **THEN** the House folder appears in the dock

#### Scenario: Backup round trip

- **WHEN** tag Home has "Show in dock" on, the user makes a backup, and restores it
- **THEN** tag Home still has "Show in dock" on

#### Scenario: Older backup

- **WHEN** the user restores a backup made before this option existed
- **THEN** every restored tag has "Show in dock" off

### Requirement: Deleting a tag clears its folder settings

Deleting a tag, from the tag editor or from the tags settings screen, SHALL clear its "Show in dock" option and its custom icon (including "Use first item's icon"). A tag created later with the same name SHALL start with the option off and no custom icon.

#### Scenario: Recreated tag starts clean

- **WHEN** tag Home has "Show in dock" on and a custom icon, the user deletes it, and later creates a new tag named Home
- **THEN** the new Home tag has "Show in dock" off and its folder shows the mini-grid preview
