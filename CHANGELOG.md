# Changelog

All notable changes to MSO Replay Analyzer are documented in this file.

Entries are grouped by the type of change and listed in reverse chronological order, following the general structure of [Keep a Changelog](https://keepachangelog.com/).

The original version numbering is preserved.

## [V24.2]

### Fixed

- Improved dark-theme empty-cell recognition by checking the uniform open-cell interior before relying on raised-edge contrast. This prevents some already-open zero cells from being reported as closed, including false safe-move suggestions caused by misclassified cells.

## [V24.1]

### Fixed

- Replaced FormSubmit with a Google Apps Script feedback service after DNS access failures.
- Added server-side message and screenshot validation, a fixed receiving address, and shared sending quotas to reduce abuse.
- Kept the feedback form and current analyzer state intact and show the actual sending result in a separate tab.

No recognition or probability behavior has changed.

## [V24]

### Added

- A compact in-page feedback dialog with bug report, suggestion, and other categories, an optional reply email, and optional screenshot attachments.
- FormSubmit integration for email delivery without opening a mail app, with a separate submission tab to preserve the current board.

### Changed

- The Contact me link now opens the feedback form.
- Updated privacy and support documentation to distinguish local analyzer processing from explicitly submitted feedback.

No recognition, probability, decision, or board-editing behavior has changed.

## [V23.5]

### Added

- A custom pastel grid-and-magnifier favicon for browser tabs, bookmarks, and an Apple touch icon for home screen shortcuts.

No analyzer behavior has changed.

## [V23.4]

### Fixed

- Preserve row and column metadata on every accepted fixed-size Auto Grid candidate, including the light-frame retry and retained prior candidates, so valid boards are no longer rejected by the dimension check introduced in V23.1.
- Keep exact board dimensions and cell-count validation active across Beg, Int, Exp, Cus, and manual alignment.

## [V23.3]

### Changed

- Replaced the large support card with a compact, transparent, centered contact line. The email link and prefilled subject are unchanged.

No analyzer behavior has changed.

## [V23.2]

### Added

- A responsive Feedback & Support footer with a direct email link and a prefilled subject.
- A support section in the README.

No recognition, probability, decision, or board-editing behavior has changed.

## [V23.1]

### Fixed

- Prevent redundant same-value edits from invalidating a valid result, while allowing explicit confirmation of uncertain cells.
- Keep the manual Edit selector independent of the Guided Review correction selector.
- Correct singular conflict messages and restart review at the first outstanding item when returning from Risk Map.
- Reject incomplete or wrong-size recognition results and out-of-bounds or distorted manual alignments.

### Changed

- Run manual Scan and Align off the main UI thread through the existing recognition worker, with the existing compatibility fallback.
- Skip zero-count terms and check the existing computation budget during exact-model weighting; preserve exact probability semantics.
- Avoid repeated writes of equivalent probability background colors.
- Extend regression coverage for correction history, 100 x 100 board rendering, worker cancellation, and existing recognition and solver behavior.

## [V23]

### Added

- Undo and Redo for manual corrections and bulk unknown-to-closed edits, with up to 100 actions per scan.
- Desktop keyboard shortcuts for correction history, without interfering with text entry.

### Changed

- Reuse existing cell elements and update their changed properties rather than rebuilding the entire board on correction or view changes.
- Invalidate outdated probability and decision results after undo or redo, and preserve the original recognition confidence on undo.
- Retain the V21 visual theme, V22 validation, all board modes, and existing Risk Map semantics.

## [V22]

### Added

- Advisory recognition-confidence hints for borderline digit, empty-cell, covered-cell, skin-template and adaptive recognition results.
- Cell-level validation for clue bounds, overlapping clue constraints and the total mine budget.
- Guided review with previous/next navigation, source-cell highlighting and direct correction controls.

### Changed

- Block solving when a definite local or mine-budget conflict is present, while keeping advisory confidence hints non-blocking.
- Report exact-solver contradictions that cannot be localized without attributing blame to a specific cell.
- Keep the V21 palette, existing manual editing, all board modes and the Risk Map probability colours.
- Preserve recognition labels, the exact probability engine and Decision Engine.

## [V21]

### Added

- Watercolor pastel background with a gradient fallback.
- Visual Risk Map legend in the README with matching PNG cell samples.

### Changed

- Refreshed the interface with translucent panels, soft blue and lavender controls, and a coordinated pastel cell palette.
- Refined risk colors and borders while preserving distinct flags, guaranteed safe cells, and confirmed mines.
- Centered the board mode and skin tables, and reorganized documentation into a concise README and a dedicated changelog.
- Preserved existing recognition, solving, and decision engine behavior across Beg, Int, Exp, and Cus.

## [V20.1]

### Fixed

- Corrected grid placement on full-size replay screenshots, particularly those using Letters and other alternate skins.
- Reduced the risk of accepting shifted grids with missing rows or columns.

### Changed

- Added independent row and column continuity checks to grid validation.
- Added fixed-dimension fallback alignment for preset board modes.
- Improved crop selection using cell consistency and skin evidence.
- Improved Theme and Skin detection for resized screenshots; ambiguous labels remain displayed as `-`.

## [V20]

### Added

- Recognition support for Classic (light), Classic (night shift), Low resolution, Low resolution (Pixelated), Letters, and No numbers, in addition to Classic.
- Automatic detection and display of Theme and Skin, with `-` for ambiguous appearances.
- Recognition of revealed mines as `M`.

### Changed

- Prevented probability calculations on replay frames containing revealed mines.
- Preserved Smart Update, difficulty modes, and the exact probability solver.

## [V19]

### Fixed

- Cleared stale recognition results and risk maps when images change or manual alignment begins.
- Prevented outdated exports and callbacks from restoring stale results.
- Improved light-theme recognition on low-resolution screenshots.

### Changed

- Increased board number contrast for readability.
- Preserved Smart Scan and the exact probability engine.

## [V18]

### Changed

- Localized the entire interface to concise English labels.
- Renamed the Custom mode selector to Cus.
- Introduced a soft pastel-blue interface with distinct certainty borders and more readable risk cells.
- Kept existing recognition and solver behavior unchanged.

## [V17]

### Added

- Clear Image functionality for Beg, Int, Exp, and Custom modes.

### Changed

- Clear removes the input image, grid, recognized cells, probabilities, move evaluation, and Smart Update cache.
- Pending processing is cancelled when clearing the board.
- Selected difficulty and saved Custom settings are preserved.

## [V16]

### Added

- Smart Update for consecutive screenshots with matching grid geometry.
- Reuse of the last valid grid and pixel-identical cells, with reclassification of changed cells.
- Local storage of the latest valid Custom configuration.

### Changed

- Fallback to full recognition when alignment, dimensions, theme, or board consistency changes.
- Reduced redundant board rendering.
- Added checks of recognized clues and mine totals before solving.

## [V15]

### Changed

- Required Width, Height, and the initial Total mines before Custom recognition.
- Retained automatic alignment for the manually entered dimensions.
- Moved grid detection to a background worker to reduce interface freezes.
- Rejected candidates corresponding to implausibly small grids.
- Kept Beg, Int, and Exp unchanged.

### Removed

- Automatic inference of Custom board dimensions.

## [V14]

### Added

- Custom mode with independent board dimensions up to 100 × 100 (10,000 cells).
- Automatic grid detection with manual width and height fallback.
- Manual entry of the initial mine count, including totals above 999.
- Scrollable and zoomable result grids for large boards.

### Changed

- Added memory-aware handling of large screenshots.
- Bounded exact probability calculations for larger boards.

## [V13]

### Added

- Beginner (9 × 9, 10 mines), Intermediate (16 × 16, 40 mines), and Expert (30 × 16, 99 mines) modes.

### Changed

- Grid detection, calibration, probability calculations, Decision Engine, and JSON export now use the selected difficulty.

## [V12]

### Added

- Direct clipboard image insertion using Ctrl + V on laptops.
- A Paste Image button for mobile devices, with a manual fallback when clipboard access is restricted.

### Changed

- Automatically recognizes the board and calculates probabilities after pasting an image.

## [V11]

### Fixed

- Improved automatic Expert board detection for mobile screenshots and images with white margins, cropping, or resizing.

### Changed

- Preserved probability solver behavior.

## [V10]

### Added

- Recognition of blue-highlighted covered cells and flags in both Light and Dark Mode.
- Website deployment through GitHub Pages.

## [V9]

### Fixed

- Improved recognition of digits 7 and 8 in both themes using real screenshot samples.

## [V8]

### Added

- Light Mode screenshot support.

### Fixed

- Improved recognition of covered cells, numbers, and flags in light-theme and mobile screenshots.

## [V7]

### Added

- No Flag (NF) support for replay analysis and Safest Move evaluation.

### Changed

- Prioritized safe cells before guess evaluation.
- Treated 100% probability mine cells as confirmed mines internally, without requiring manual flags.

## [V6]

### Added

- Automatic detection of the 30 × 16 Expert board grid.
- Optional manual two-point grid calibration.

## [V5]

### Added

- Guess evaluation through the Decision Engine / Safest Move feature.

### Changed

- Improved the risk map with subtle borders for intermediate-probability cells.

## [V4]

### Changed

- Highlighted flagged cells (`F`), safe cells (0% mine probability), and confirmed mines (100%) with bright borders.
- Hid the numeric 100 label on red confirmed-mine cells.

## [V3]

### Added

- Mine probability calculations and visualization for Expert boards.
- Review of unidentified cells before probability calculations.

## [V2]

### Changed

- Simplified the recognition interface by removing unnecessary secondary information.

## [V1]

### Added

- Initial Expert replay screenshot recognizer for a 30 × 16 board with 480 cells and 99 mines.
- Recognition of covered cells, flags, and numbers.
- Manual cell editing and JSON export.
