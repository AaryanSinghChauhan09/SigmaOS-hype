# SigmaOS-hype

Markdown-based presentation app for SigmaOS — visual editor, PDF and PowerPoint export

**Status:** Implemented · rust · GPL-3.0-or-later

## Component Contract

- **Depends on:** `SigmaOS-system`
- **Test evidence:** `GitHub Actions CI workflow present (.github/workflows)`

## Overview

Simple presentations, written in Markdown. Big headlines, images, video, and code—with a visual editor to put everything in order.

Hype is a native app for SigmaOS. Your presentation is a Markdown file with its media alongside it. Choose an installed SigmaOS theme, pick a font, and export to PDF or PowerPoint.

## Install

Install Hype from the [SigmaOS Package Repository (OPR)](https://github.com/AaryanSinghChauhan09/SigmaOS-pkgs):

```sh
sigmaos pkg add hype
```

Then open **Hype** from the app launcher, or run `hype` in a terminal.

## Make a presentation

Open Hype from your app launcher. It reopens your last presentation; use **Ctrl+N** to start a new one in your current SigmaOS theme, or **Ctrl+O** to choose a Markdown file.

In **Visual** mode, select a slide in the sidebar and write its Markdown below the preview. Changes appear as you type. Drag the divider to give the preview or editor more room. Two buttons in the top bar switch modes. The grid button, or **Ctrl+M**, turns the **Overview** on and off, returning to the mode you came from. The button beside it shows a slide in **Visual** mode and `#` in **Markdown** mode; click it, or press **Ctrl+.**, to switch between them. Markdown mode edits the whole presentation, with the same formatting bar on top.

**Overview** mode fills the window with a grid of every slide. Select, rearrange, duplicate, and delete slides there as you would in the sidebar; the up and down arrows move by a row. Double-click a slide or press **Enter** to open it in Visual mode.

The buttons above the editor apply bold, italic, underline, headlines, code blocks, and hidden comments to your selection. Hype reads `*asterisks*` as italic and `_underscores_` as underline. **Media** adds an image or video; **Layout** opens its layout and background options.

Use **Ctrl+Enter** or right-click a slide to add a slide after the selection. Drag slides to rearrange them—their Markdown moves with them. Hold a dragged slide near the top or bottom of the sidebar or overview to scroll further. Select several slides with **Shift+click** or **Shift+arrows** to move, duplicate, or delete them together.

Hype saves automatically after a one-second typing pause, or every five seconds while you keep typing. Use **Ctrl+S** to choose a file for a new presentation or save immediately. Hype remembers the last directory you opened or saved to.

Every saved version stays in `.hype-backups/` beside your presentation. Hype also keeps local recovery snapshots, including unfinished Markdown and unnamed presentations, and restores your latest draft when you reopen after a crash. Choose **Version history** from the file menu in the top bar to restore an earlier snapshot; your current version remains available there too. Recovery snapshots contain Markdown and slide boundaries, not copies of images or videos. Unfinished code fences are backed up without replacing the last valid presentation file. Finish them before exporting; Hype checks that every slide will be preserved.

Local recovery snapshots live in `~/.local/state/hype/recovery/` (under `$XDG_STATE_HOME` if set). You can also recover a `.hype-backups/` version manually: copy its `.bak` file to a new `.md` file and open it.

## Write your slides

Separate slides with `---`, with a blank line on either side:

````markdown
# A big idea

---

# Keep it simple

- Write in Markdown
- Put your slides in order
- Tell your story

---

> Make something wonderful.

— Your closing thought
```

*See `../README.md` for full documentation.*

## See Also

- [Repository](https://github.com/AaryanSinghChauhan09/SigmaOS-hype)
- [README](../README.md) · [AGENTS](../AGENTS.md) · [COMPONENT.toml](../COMPONENT.toml)
- [SigmaOS Fleet Registry](https://github.com/AaryanSinghChauhan09/SigmaOS)
- [SigmaOS Documentation](https://github.com/AaryanSinghChauhan09/SigmaOS/wiki)
