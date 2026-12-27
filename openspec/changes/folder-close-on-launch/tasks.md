## 1. Implementation

- [x] 1.1 In `TagItemGridPopup` (`TagFolder.kt`), call `onDismiss()` on `Lifecycle.Event.ON_STOP` through `LifecycleEventEffect`. Verify `mise run build` succeeds.

## 2. Verification

- [x] 2.1 Run `mise run test`. Verify it passes.
- [x] 2.2 Device check, on the installed debug build, of the spec scenarios:
  - launching Calendar from the open Work folder, then returning home, shows the folder closed;
  - Back still closes the folder without launching anything.
