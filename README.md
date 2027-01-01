# mso-replay-analyzer
Minesweeper replay screenshot analyzer (Beginner, Intermediate, Expert, and Custom) — local image processing and mine probability calculations.

**Website:** [Replay Board Recognizer](https://socjellyuna.github.io/mso-replay-analyzer/)  
**Current version:** V20.1

## Changelog

| Version | Updates |
| --- | --- |
| **V20.1** | Fixed incorrect grid placement on full-size replay screenshots, particularly Letters and other alternate skins. Adds independent row/column continuity checks, fixed-dimension fallback alignment for all preset modes, and crop selection using both cell consistency and skin evidence. Improves Theme/Skin detection on resized screenshots; ambiguous labels remain `-`. |
| **V20** | Expanded screenshot recognition to Classic (light), Classic (night shift), Low resolution, Low resolution (Pixelated), Letters, and No numbers, in addition to Classic. Adds automatic Theme and Skin labels, using `-` for ambiguous appearances, and recognizes revealed mines as `M` without running the probability engine on completed or lost replay frames. Keeps Smart Update, board modes, and the exact solver. |
| **V19** | Stability update: clears stale recognition and risk maps when images change or alignment starts, prevents outdated exports and callbacks, improves light-theme recognition on low-resolution screenshots, and increases number contrast. Preserves Smart Scan and the exact probability engine. |
| **V18** | Localized the entire interface to concise English labels, renamed the Custom selector to Cus, and introduced a soft pastel-blue theme with distinct certainty borders and readable risk cells. Recognition and solver behavior are unchanged. |
| **V17** | Added a Clear Image button in Beg, Int, Exp, and Custom. Clears the input image, grid, recognition and probability results, move evaluation, and Smart Update cache, and cancels pending processing. Keeps the selected difficulty and saved Custom configuration. |
| **V16** | Added Smart Update: reuses the last valid grid and pixel-identical cells for matching screenshots, reclassifies changed cells, and falls back to full recognition when alignment, dimensions, theme, or board consistency changes. Reduced redundant board rendering, stores the last valid Custom configuration locally, and checks recognized clues and mine totals before solving. |
| **V15** | Custom now requires Width, Height, and initial Total mines before recognition; automatic dimension inference has been removed. Automatic grid alignment remains available for the entered dimensions. Grid detection runs in a background worker to reduce UI freezes, and rejects tiny false grid candidates. Beg, Int, and Exp are unchanged. |
| **V14** | Added Custom mode for independent board dimensions up to 100 × 100 (10,000 cells), with automatic grid detection and manual width/height fallback. Enter the initial total mine count once per board, including counts above 999. Added scrollable, zoomable Custom results, memory-aware handling of large screenshots, and bounded exact probability calculations for larger boards. |
| **V13** | Added Beg (9 × 9, 10 mines), Int (16 × 16, 40 mines), and Exp (30 × 16, 99 mines) selection. Grid detection, calibration, probability calculations, Decision Engine, and JSON export now use the selected difficulty. |
| **V12** | Added direct image pasting with `Ctrl + V` on laptops and a **Paste Image** button on mobile devices. Automatically recognizes the board and calculates mine probabilities after pasting. Includes a manual paste fallback when clipboard access is restricted. |
| **V11** | Improved automatic Expert board detection on mobile devices and for screenshots with white margins, cropping, or resizing. Preserved the probability solver. |
| **V10** | Added recognition of blue-highlighted covered cells and flags in both Light Mode and Dark Mode. Published the website through GitHub Pages. |
| **V9** | Improved recognition of digits 7 and 8 in both themes using real screenshot samples. |
| **V8** | Added Light Mode support and improved recognition of covered cells, numbers, and flags in light-theme and mobile screenshots. |
| **V7** | Added No Flag (NF) support: prioritizes safe cells, treats 100% mine cells as internally confirmed mines, and allows move evaluation without placing every flag. |
| **V6** | Added automatic detection of the 30 × 16 Expert board grid, with optional manual two-point calibration. |
| **V5** | Improved the probability heatmap with subtle borders for intermediate-risk cells and added guess evaluation through the Decision Engine / Safest Move feature. |
| **V4** | Highlighted flagged cells (F), safe cells (0% mine probability), and confirmed mines (100%) with bright borders. Hid the 100 label on red mine cells. |
| **V3** | Added mine probability calculations and visualized the results on the Expert board. Added support for reviewing unidentified cells before calculation. |
| **V2** | Simplified the recognition interface by removing unnecessary secondary information for better readability. |
| **V1** | Initial Expert replay screenshot recognizer for a 30 × 16 board (480 cells, 99 mines), including covered cells, flags, and numbers, with manual cell editing and JSON export. |

## How to Use

- Select **Beg**, **Int**, **Exp**, or **Cus** at the top of the page before loading or pasting the screenshot. Changing the difficulty reanalyzes the current image.
- **Cus:** Before recognition, enter **Width** (columns, 1–100), **Height** (rows, 1–100), and the initial **Total mines** (not the remaining count). The app automatically finds the grid at these dimensions, without inferring its size. The latest valid Custom configuration is remembered in your browser. Update it when starting a different board. Use the zoom buttons and scroll the result grid for large boards. If exact analysis exceeds the computation limit, the app reports that instead of presenting guessed probabilities.

- **Laptop:** Capture or copy a screenshot of the board, open the website, and press `Ctrl + V` (or `⌘ + V` on Mac).
- **Mobile:** Copy an image, open the website, and tap **Paste**. If necessary, long-press the paste area and select **Paste**.
- Use **Upload** to select an image from your device. Use screenshots without existing mine-probability overlays. For successive screenshots with the same framed grid and image dimensions, Smart Update automatically reuses unchanged tiles. Use **Auto Grid** to force a complete scan. If automatic grid detection fails, check the dimensions or use **Align** (two-point calibration).
- Click **Clear** to remove the current screenshot and all analysis results while keeping your selected board settings.
- **Theme and Skin:** Automatically detected below the results heading. A dash (`-`) means the screenshot does not provide enough evidence. Forced Classic palettes can hide the underlying Light/Dark setting, and low-resolution variants may be indistinguishable after resizing. Random colours and Random letters are not supported. Review uncertain cells or use Align if needed.
- Review any cells marked `?` before calculating probabilities. The solver assumes existing flags are correct; results depend on accurate image recognition and board data.
- Images are processed locally in your browser and are not uploaded to a server. The tool is intended for replay analysis and practice.
