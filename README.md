# MSO Replay Analyzer

A lightweight, browser-based tool for recognizing [Minesweeper Online](https://minesweeper.online/) replay screenshots, calculating mine probabilities, and evaluating potential moves.

All image processing and calculations are performed locally in your browser, with no installation or server-side processing required.

**Current version:** V24.1

**Live website:** [Open Replay Analyzer](https://socjellyuna.github.io/mso-replay-analyzer/)

## Features

- Automatic board detection and cell recognition.
- Exact mine probability calculations within computational limits.
- Decision Engine and Safest Move evaluation.
- No Flag (NF) support.
- Automatic theme and skin detection.
- Smart Update for consecutive screenshots.
- Manual grid alignment, cell correction, and Undo/Redo.
- Recognition confidence hints, local conflict detection, and guided cell review.
- Clipboard image input and image upload.
- Interactive risk map, efficient large-board rendering, and JSON export.
- Desktop and mobile browser support.
- In-page feedback form with optional screenshot attachments.

## Supported Board Modes

| Mode | Dimensions | Total Mines |
| :---: | :---: | :---: |
| Beginner (Beg) | 9 × 9 | 10 |
| Intermediate (Int) | 16 × 16 | 40 |
| Expert (Exp) | 30 × 16 | 99 |
| Custom (Cus) | Up to 100 × 100 | Configurable |

Custom mode requires the board width (columns), height (rows), and the initial total mine count, not the remaining mine count. Dimensions can be entered independently from 1 to 100, and mine counts above 999 are supported.

## Supported Skins

| Skin | Light | Dark |
| :---: | :---: | :---: |
| Classic | ✓ | ✓ |
| Classic (light) | ✓ | ✓ |
| Classic (night shift) | ✓ | ✓ |
| Low resolution | ✓ | ✓ |
| Low resolution (Pixelated) | ✓ | ✓ |
| No numbers | ✓ | ✓ |
| Letters | ✓ | ✓ |
| Random colours | — | — |
| Random letters | — | — |

Theme and skin information is detected automatically. Unidentified appearances are displayed as `-`. Forced Classic palettes and resized low-resolution skins may be visually indistinguishable.

## Getting Started

1. Open the website.
2. Select a board mode. For Cus, enter Width, Height, and Total mines before loading an image.
3. Upload or paste a replay screenshot without an existing probability overlay.
4. Allow the recognition engine to detect and analyze the board.
5. Review unidentified cells if necessary. Use **Auto Grid** for a full scan, or **Align** to calibrate the grid using its two corners.
6. Explore the risk map and move evaluation.

### Image Input

- **Windows / Linux:** `Ctrl + V`
- **macOS:** `Cmd + V`
- **Mobile:** Use the **Paste** or **Upload** button. If clipboard access is restricted, long-press the paste area and select **Paste**.

Use **Clear** to remove the current image and analysis while preserving the selected board settings.

### Recognition & Validation

- **Amber outline:** a recognized cell has borderline visual evidence or was recovered by a fallback. These are advisory hints, not measured probabilities of recognition accuracy. They do not block solving on their own.
- **Red outline:** a clue conflicts with nearby flags, available unresolved cells, overlapping clue constraints, or the total mine budget. Red identifies a conflicting clue, not necessarily the incorrect cell.
- **Review:** select Review, then Prev or Next to inspect flagged cells. Compare the highlighted position with the source image, choose Correct, and select Apply to update the cell. Existing manual editing remains available.
- Unknown cells, revealed mines, contradictory clues, and inconsistent mine totals prevent solving. If the exact solver detects a more complex contradiction, the tool reports it without inventing a location.
- Review marks appear in Board State only; Risk Map colours retain their original probability meanings.

### Correction History

- Use **Undo** and **Redo** to reverse or reapply the last correction, including a bulk conversion of unknown cells. The history stores up to 100 actions for the current scan.
- Desktop shortcuts: **Ctrl/Cmd + Z** to undo, **Ctrl/Cmd + Shift + Z** or **Ctrl + Y** to redo. These shortcuts do not intercept normal text editing.
- Corrections and history actions invalidate old probabilities. Click **Solve** again to recalculate.
- A new image, rescan, mode change, or **Clear** resets the correction history.
- Manual Scan and Align use the background recognition worker where supported. The existing computation limits still apply.

### Risk Map

| Display | Meaning |
| :---: | :--- |
| <img src="assets/risk-map/flag.png" width="32" height="32" alt="F"> | Existing flag |
| <img src="assets/risk-map/safe.png" width="32" height="32" alt="0 with a green outline"> | Guaranteed safe cell (0%) |
| <img src="assets/risk-map/mine.png" width="32" height="32" alt="Solid red cell"> | Guaranteed mine (100%) |
| <img src="assets/risk-map/risk.png" width="32" height="32" alt="25"> | Intermediate mine probability (e.g. 25%) |
| <img src="assets/risk-map/unknown.png" width="32" height="32" alt="?"> | Unidentified cell requiring review |

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- Canvas API
- Clipboard API
- Web Workers
- GitHub Pages

## Privacy

Screenshots and board data used for analysis are processed entirely within the browser. Only feedback submissions and screenshots explicitly attached to them are sent to the [Google Apps Script](https://developers.google.com/apps-script) feedback service for delivery to the maintainer. The analyzer does not automatically attach your board or its data.

## Limitations

- Recognition accuracy depends on screenshot quality, resolution, and skin.
- Extremely small or compressed images may require manual correction.
- Probability calculations assume that existing flags are correct.
- Complex boards may exceed computational limits; the tool reports this instead of presenting guessed probabilities.

## Feedback & Support

Found a bug or have a suggestion? Select **Contact me** at the bottom of the analyzer to open the feedback form. Choose a category, write a message, and optionally provide a reply email and a PNG, JPG, or WebP screenshot (up to 9 MB). Select **Send Feedback** and check the delivery result in the new browser tab. Your current analysis remains in the original tab; no mail app or Google sign-in is required. The feedback service has a shared rate limit to reduce spam.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the complete version history, new features, improvements, and bug fixes.

## Disclaimer

This project is an independent tool intended for replay analysis and practice. It is not affiliated with Minesweeper Online.
