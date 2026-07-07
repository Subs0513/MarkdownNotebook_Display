# Phase 14 Test Report

| Item | Value |
| --- | --- |
| App Version | 0.14.5 |
| Phase | Iteration 14: Official visual sample alignment, mobile interaction and file association fixes |
| Date | 2026-07-08 |
| Status | Complete for 0.14.x development |

## Scope

- Home sidebar official expand/collapse icon behavior in light and dark mode.
- Phone sidebar drawer width, content push animation, scrim close behavior and search readability.
- Editor page directory button matching the home sidebar control.
- Phone directory panel bottom-sheet position and top-aligned content.
- Phone settings overlay hiding the sidebar control button.
- Recycle bin read-only prompt and batch management button layout.
- Editor menu view switch for source and preview on phone.
- Markdown preview code block wrapping on narrow screens.
- Tablet source page bottom immersive spacing.
- Split view live editing with synchronized preview refresh.
- Markdown/text file association declarations for system file manager.
- Phone landscape profile and Ability auto-rotation configuration.
- Project version metadata and record files.

## Result

- Code changes completed for the 0.14.x iteration.
- DevEco `assembleApp` passed for 0.14.5.
- Contrast colors and file-association switch colors updated for Huawei automated test feedback.
- Home and editor system bar safe-area handling connected.
- Phone sidebar, long-press action popups and search bar readability connected.
- Preview code block wrapping and split-mode editable source connected.
- `EntryAbility` now declares `orientation: auto_rotation`.

## Build Verification

```text
Version metadata: 0.14.5
DevEco assembleApp: Passed
Known warnings: Existing showToast deprecated warnings and possible exception warnings remain.
```

## Recommended Manual Checks Before Release

- Phone portrait: directory opens from the bottom and does not cover the typed content at the top.
- Phone portrait: settings page back button is not blocked by the sidebar control.
- Phone portrait: recycle bin "批量管理" text is fully visible.
- Phone portrait: sidebar scrim closes with animation after tapping the content area.
- Phone landscape: app rotates after installing 0.14.5 and enabling system auto-rotation.
- Dark mode: sidebar open/close icons remain visible.
- File manager: `.md`, `.markdown` and `.txt` files can select MarkdownNotebook from "Open with" when the system exposes a matching FileOpen intent.
