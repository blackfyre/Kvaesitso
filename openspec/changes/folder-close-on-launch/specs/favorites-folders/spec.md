## MODIFIED Requirements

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
