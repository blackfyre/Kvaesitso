# Proposal

## Why

Launching an app from an open folder leaves the folder open behind the app. On return to the home screen the folder is still showing, and the owner has to close it by hand.

## What Changes

- The folder popup closes when the launcher leaves the screen. Launching an item from the popup is the main case. Turning the screen off and switching apps from Recents close it too.
- A tap on an item that launches nothing (it opens the item's own popup) leaves the folder open, as now.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `favorites-folders`: the folder popup closes when an item launches from it.

## Impact

- `app/ui` fork-owned `TagFolder.kt` (`TagItemGridPopup`): one lifecycle effect. No upstream file changes.
