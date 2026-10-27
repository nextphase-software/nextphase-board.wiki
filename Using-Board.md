<!-- SPDX-License-Identifier: Apache-2.0 -->
# Using Board

This guide describes the development build on `main`. Start with [Getting started](https://github.com/nextphase-software/nextphase-board/wiki/Getting-started), and use made-up ideas while trying it.

## Capture and edit ideas

Choose Sticky or Text and place an object on the canvas. You can also use the Objects panel to add, select and edit objects through native controls. Enter on the focused canvas places an armed tool; Enter inside a text field inserts a newline.

Stickies start square and grow taller as their text grows. Select an object to change its colour, text size or alignment. Bold, italic and strikethrough can apply to the whole object, or to selected characters while editing. Use Cmd/Ctrl+B, Cmd/Ctrl+I and Cmd/Ctrl+Shift+X for those styles.

## Navigate and arrange

| Action | How |
| --- | --- |
| Pan | Two-finger scroll, mouse wheel, or Space + drag |
| Zoom | Pinch or Ctrl/Cmd + wheel; canvas zoom ranges from 50% to 200% |
| Select several objects | Drag a box on empty canvas, Shift-click, or Cmd/Ctrl+A while the canvas is focused |
| Move a selection | Drag one selected object or use the Objects controls |
| Resize | Drag a corner handle; hold Shift to keep proportions; Escape cancels a drag |
| Align, distribute or change stacking order | Use Arrange or the Objects controls |
| Group or ungroup | Use Arrange; groups move together, while double-click can still edit a member |
| Copy, cut or paste objects | Cmd/Ctrl+C, X or V while the canvas is focused |

Object copy/paste uses Board's per-tab clipboard. The objects' text is also written to the system clipboard as plain text. Text fields retain their normal typing and text-editing behaviour.

Undo and Redo reverse board edits. Navigating the canvas does not change the board's objects.

## Organize and connect

- **Sections:** create a named section by drawing, placing, using Add section or choosing Section from selection. Ideas can join or leave sections through placement, dragging or the Section control in Objects. Moving a section moves its members.
- **Shapes:** use Shapes to create a square or circle containing text. Change its kind, fill and border through the controls. If text is clipped, use the control to grow the shape to fit.
- **Connectors:** drag a selected idea's connection dot onto another idea, or use Connect in Objects. Connectors can join stickies, text and shapes, follow their movement and carry an optional label. Deleting an idea removes its connectors.

## Save and reopen

Give the board a valid name, click **Save**, and wait for the saved status. Reloading opens the saved board in the same browser profile and address. Unsaved edits are not a backup.

Only one tab edits this board at a time. A second tab opens read-only; close the writer and choose **Retry editing** to continue there.

There are no accounts, cloud sync, shared editing or file export/import in the current build. See [Project status](https://github.com/nextphase-software/nextphase-board/wiki/Project-status) and the [versioned feature briefs](https://github.com/nextphase-software/nextphase-board/blob/main/docs/briefs/README.md) for scope and detailed behaviour.
