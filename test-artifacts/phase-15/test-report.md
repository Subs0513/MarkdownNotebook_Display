# Phase 15 Test Report

| Item | Value |
| --- | --- |
| App Version | 0.15.0 |
| Phase | Iteration 15: safe-area and overlay positioning fixes |
| Date | 2026-07-13 |
| Status | Initial layout fixes complete |

## Scope

- Phone settings home page top safe area.
- Settings detail pages top safe area.
- Create-folder dialog position while the phone sidebar is expanded.
- Create-subfolder and rename-folder dialog position and stacking.
- Version metadata consistency.

## Result

- Settings reuses the `systemSafeTopVp` value already collected for the home page.
- Compact settings layout applies the system top inset plus 14vp spacing.
- Phone folder input uses a centered rounded card with 16vp horizontal screen margins.
- Folder input overlays render above `SideBarContainer`; the sidebar remains expanded and visible behind the scrim.
- Create, create-subfolder and rename flows share the corrected overlay behavior.
- `APP_VERSION`, `versionName` and `versionCode` are synchronized to `0.15.0`, `0.15.0` and `1000040`.

## Build Verification

```text
Version metadata: 0.15.0
DevEco assembleHap: Passed
Known warnings: Existing showToast deprecated warnings and possible exception warnings remain.
```

## Recommended Device Checks

- Open settings on a phone with a status bar or display cutout and confirm the title and close button remain below the protected area.
- Open each settings detail page and confirm its back button and title remain below the protected area.
- Keep the phone sidebar expanded, tap create folder, and confirm the sidebar does not collapse.
- Confirm the scrim covers the whole screen and the folder card is centered over the sidebar and content area.
- Repeat the positioning check for create subfolder and rename folder.
