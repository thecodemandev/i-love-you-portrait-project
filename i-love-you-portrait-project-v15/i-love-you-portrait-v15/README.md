# I Love You Portrait Studio V15

## Run
1. Extract this folder.
2. Open it in VS Code.
3. Run `npm.cmd start` in PowerShell.
4. Open http://localhost:5173.

## V15 updates
- Removed the Mosaic colour filter control completely.
- Moved Text glow intensity and Text visibility into the Text portrait section.
- Added rose-pink, violet, rose-gold, cyan, aurora and warm-photo lens glow tones.
- Added a selectable text-outline colour and an outline lens mode.
- The magnifier now samples the cached portrait instead of rendering a second full-size text scene on every lens update, reducing repeated work.
- Fixed redraw scheduling so a pending render is not lost while another render is in progress.
- Original photo remains analysis-only; artwork/export are text-only.

The project uses the same simple static-server workflow as previous versions.
