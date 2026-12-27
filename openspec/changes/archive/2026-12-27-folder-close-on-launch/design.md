## Context

- `TagItemGridPopup` (`TagFolder.kt`) shows the tag's items through upstream's `SearchResultGrid` and `GridItem`. `GridItem` launches the item itself and has no callback that tells its container a launch happened.
- The popup closes through its `onDismiss`, which `ItemPopup` (`GridItem.kt`) supplies.

## Goals / Non-Goals

**Goals:**
- Close the folder after an item from it launches.
- No new upstream seam.

**Non-Goals:**
- No change to the popups of other item types.

## Decisions

1. **Close on `Lifecycle.Event.ON_STOP`.** `TagItemGridPopup` calls `onDismiss()` when the launcher activity stops, through `LifecycleEventEffect`. A launched app covers the launcher and stops it, so the folder is closed when the user comes back.
   *Alternative:* a fork CompositionLocal that `GridItem.onClick` calls after a successful `viewModel.launch`. It is more precise (only launches from the folder), but it adds a seam in upstream's `GridItem.kt`, which merges often. Rejected.

## Risks / Trade-offs

- The folder also closes when the screen turns off or the user switches apps from Recents. This is acceptable for a launcher.
- An app opened in split-screen or a freeform window does not stop the launcher, so the folder stays open.
- The home-screen return animation aims at the launched icon, which is no longer on screen once the folder has closed. It is expected to fall back to the default animation. This is unverified.
