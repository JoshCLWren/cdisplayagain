# CDisplay behavior spec

This file describes how the original CDisplay 1.8.1 (David Ayton, Windows, last release 2004) behaves, so cdisplayagain can match it. It describes behavior only. It holds no code, text, images or other material from the original program.

## How to read this spec

Each item has an ID, the behavior, where the behavior comes from, cdisplayagain's status, and acceptance criteria (AC) that a test can check.

Source marks:

- **[B]** confirmed from the original program's resources (help file, key table, menus, dialogs, defaults). None yet: the installer could not be downloaded from this environment. This mark gets filled in when it is studied.
- **[W]** confirmed by a written source listed at the end. The letter after it names the source.
- **[P]** from this project's own notes (`docs/PARITY.md`), written from memory of using the original.
- **[U]** unconfirmed. Do not build it to match the original until it is confirmed.

Status: **done** means cdisplayagain does it today. An issue number means the work is planned there.

## 1. Window and screen

- **WIN-1 No window chrome.** There is no toolbar and no menu bar. The page fills the screen. Menus appear only from the right mouse button. [W:A] [P] Status: done (Tk). Qt rule in #97.
  - AC: after start, no menu bar, toolbar or status bar exists, and the page view fills the window.
- **WIN-2 Starts full screen.** [P] [W:A says the program fills the whole screen] Status: done.
  - AC: on start with no saved setting, the window is full screen.
- **WIN-3 `W` toggles full screen and windowed mode, and the choice is kept for the next run.** [W:D] Status: toggle done; keeping it is #106.
  - AC: press `W`, quit, start again: the window mode is the one in use at quit.
- **WIN-4 The mouse pointer is hidden in full screen.** [P] Status: done.
  - AC: in full screen the cursor is hidden; in windowed mode it shows.
- **WIN-5 Small cursor setting.** [W:D] Status: setting exists (`set_small_cursor`); its exact look in the original is [U].
  - AC: with the setting on, the pointer uses a small cursor shape.
- **WIN-6 Background colour setting.** Users set it to black. [W:D] Default value [U]. Status: done.
  - AC: the area around the page uses the chosen colour, and the colour is kept between runs (#106).
- **WIN-7 Popup hints on the settings screen,** shown when the pointer rests on a control, and a setting to turn them off ("Disable hints"). [W:A, W:D] Status: #92.
  - AC: resting the pointer on a settings control shows its hint; with hints disabled, none shows.
- **WIN-8 `F1` shows help for what is on screen (context-sensitive).** [W:A] Status: help dialog done; context sensitivity [U].
  - AC: `F1` opens help; `F1` inside the settings dialog opens help for settings.
- **WIN-9 `m` minimises.** [W:A] Status: done.
  - AC: `m` minimises the window.
- **WIN-10 `x` and `Esc` exit.** [W:A, W:F, W:D] Status: done.
  - AC: `x` or `Esc` quits after saving the resume position.

## 2. Files and loading

- **FILE-1 Page images: JPEG, PNG and static GIF,** in folders or archives. [W:A, W:B] Status: done, plus WEBP, BMP and TIFF.
  - AC: each of these formats shows as a page; an animated GIF shows its first frame.
- **FILE-2 Archives: ZIP, RAR, ACE and TAR, with the comic names `.cbz`, `.cbr`, `.cba` and `.cbt`.** Pages are read without unpacking the archive to disk. [W:A, W:B, W:E, W:F] Status: ZIP, RAR, TAR done; `.cbt`, `.cba` and `.ace` are #86.
  - AC: a fixture of each type opens and pages; the disk holds no extracted files after close.
- **FILE-3 Pages show in alphabetical order.** [W:A, W:B] Status: done (natural sort; see open question Q5).
  - AC: pages named `a.jpg`, `b.jpg`, `c.jpg` show in that order.
- **FILE-4 `.nfo` and `.txt` files show first, at the same time as the first page, and a double-click or any key dismisses them.** [W:A] Status: done.
  - AC: an archive with `info.nfo` shows its text over the first page; any key removes it without turning the page.
- **FILE-5 Load dialog (`L`, or Load Files in the right-click menu).** All files in the chosen folder are preselected; the user can pick pages with click, Shift-click and Ctrl+A; an archive can be picked directly. [W:A, W:F] Status: dialog done; folder preselection [U] for cdisplayagain.
  - AC: `L` opens the dialog; picking a folder's images opens them as one comic in name order.
- **FILE-6 Drag a comic file onto the window to open it.** [W:F] Status: #105.
  - AC: dropping a fixture comic opens it.
- **FILE-7 Opening a comic file from the desktop starts the app with it loaded,** through file associations for `.cbz` and `.cbr`. [W:B, W:F] Status: done on macOS; Windows is #103.
  - AC: the app started with a file path opens that file.
- **FILE-8 Load next files and load previous files** open the next or previous comic in the same folder (right-click menu). [W:F] Status: done (`n` and `p` today). Key in the original [U]; #104 moves previous comic to `b`.
  - AC: with `a.cbz`, `b.cbz` and `c.cbz` in a folder and `b.cbz` open, next opens `c.cbz` and previous opens `a.cbz`.
- **FILE-9 `R` resumes reading:** with no comic loaded, it opens the last comic at its last page. It does nothing when a comic is loaded. [W:F] Status: #105. cdisplayagain already resumes each file at its saved page [P].
  - AC: open comic A, go to page 5, quit, start empty, press `R`: comic A opens at page 5.
- **FILE-10 The program never writes to comic files.** It keeps its settings in the Windows registry. [W:B] Status: done (settings file is #106).
  - AC: file checksums are unchanged after reading.
- **FILE-11 `.sfv` checksum files are recognised.** [U: one weak source and project notes only] Status: #109, which waits on confirmation.
  - AC: see #109.

## 3. Keyboard

- **KEY-1 `Space` reads the whole comic:** it scrolls through the current page in screen-sized steps, then turns the page. [W:A, W:F] Status: done.
  - AC: on a page twice the screen height, `Space` scrolls once, then the next `Space` turns the page.
- **KEY-2 Arrow keys scroll the page in any direction.** [W:F, W:C] Status: Up and Down scroll; Left and Right turn pages. See open question Q1.
  - AC (original): Left and Right scroll a page that is wider than the screen.
- **KEY-3 `Page Down` and `Page Up` turn to the next and previous page.** [W:A, W:F, W:C] Status: done.
  - AC: `Page Down` on page 3 shows page 4.
- **KEY-4 `Home` and `End` go to the first and last page.** [W:F] Status: done.
  - AC: `End` shows the last page; `Home` shows the first.
- **KEY-5 `P` shows thumbnails of every page; clicking one goes to it.** [W:F, W:G] Status: #104.
  - AC: see #104.
- **KEY-6 `L` opens the load dialog.** [W:F] Status: done.
- **KEY-7 `R` resumes reading.** See FILE-9.
- **KEY-8 Go To Page takes a typed page number, confirmed with `Enter`.** [W:D] Key that opens it [U]. Status: #90.
  - AC: open Go To Page, type `12`, press `Enter`: page 12 shows.
- **KEY-9 `F2` opens the settings dialog; `q` also quits.** [P] Key in the original [U]. Status: done.

## 4. Mouse

- **MOUSE-1 Right-click anywhere opens the popup menu.** [W:A, W:F] Status: done.
  - AC: a right-click shows the menu at the pointer; Escape closes it.
- **MOUSE-2 Left-drag pans the page.** [W:A, W:F] Status: done.
  - AC: dragging up on a tall page scrolls it down by the drag distance.
- **MOUSE-3 The wheel scrolls the page, then moves on to the next pages.** [W:A, W:F] Status: done (trackpad handling is #100).
  - AC: on a tall page, wheel-down scrolls first, and at the bottom the next wheel-down turns the page.
- **MOUSE-4 Double-click on the right side goes to the next page; on the left side, to the previous page.** [W:F] Status: #105.
  - AC: double-clicks at 75% and 25% of the width turn the page forward and back.
- **MOUSE-5 Mouse buttons can be assigned actions in the settings,** for example the middle button to Go To Page. [W:D, W:G] Full action list [U]. Status: #90.
  - AC: set the middle button to Go To Page; a middle-click opens Go To Page.

## 5. Popup menu

- **MENU-1 Items:** Load Files, Resume Reading, Load Next Files, Load Previous Files [W:F], Minimise and Exit [W:A]. Settings in the menu [P]. Exact order and any other items [U]. Status: Load files, Next comic, Previous comic, Configuration, Minimize, Quit are done; Resume Reading is #105.
  - AC: the menu lists each item, and each does what its key does.

## 6. Page sizing and layout

- **SIZE-1 Sizing modes:** no resizing, fit to screen, fit to width, fit to width only when the page is wider than the screen, and a fixed height. [W:B] Default [U]. Status: fit to screen done; the rest is #91.
  - AC: see #91.
- **SIZE-2 Two pages side by side** ("Display two pages"). [W:B, W:D, W:G] Status: #89.
- **SIZE-3 Forward two pages and backward two pages are separate settings.** [W:D] Status: #89.
  - AC: with only forward-two on, Page Down moves 2 and Page Up moves 1.
- **SIZE-4 In two-page mode, jumping to an even page keeps spreads aligned.** [W:D] Status: #89.
- **SIZE-5 Resizing uses Lanczos quality.** [W:B] Status: done.
- **SIZE-6 Zooming setting.** [W:D] What it does [U]. Status: #91.
- **SIZE-7 Rotate a page.** [W:G] Key [U]. Status: #107.

## 7. Colour

- **COLOR-1 Automatic colour balance.** [W:B, W:C, W:D] Status: #92.
- **COLOR-2 Yellow reduction for aged scans, separate from colour balance.** [W:B, W:D] The original could leave orange blotches on heavily yellowed pages [W:A]; the clone should not. Status: #92.
  - AC: a heavily yellowed test page gains no orange patches.

## 8. Performance and memory

- **PERF-1 Page buffer setting:** how many pages are prepared ahead. One user set 8. [W:D] Default and range [U]. Status: #92 and #96.
  - AC: with a buffer of N, N pages around the current one are prepared.

## 9. Automatic reading

- **AUTO-1 An automatic scrolling mode.** Its rate was fixed and, per a review, too fast. [W:C] Key [U]. Status: #108, with an adjustable rate.

## 10. Not in the original as far as the sources show

These come only from one unreliable summary and match CDisplay Ex, a later rewrite by another author. They are not part of the clone unless the original's help file confirms them: right-to-left (manga) mode, a magnifier, gamma correction, `F11` full screen, `Ctrl+S` settings, `F6` and `F7` fit keys, `Ctrl+R` rotate.

## 11. Open questions to settle from the original program

- **Q1** Do Left and Right scroll (written sources) or turn pages (project notes and today's app)?
- **Q2** Which keys open Go To Page, settings, automatic reading, rotate, next files and previous files?
- **Q3** Default values for every setting, including sizing mode, background colour and page buffer.
- **Q4** The full popup menu, in order.
- **Q5** Plain alphabetical order or natural order (`2` before `10`)?
- **Q6** Is `.sfv` checking real, and what does it show on a mismatch?
- **Q7** What the Zooming setting and the small cursor do.
- **Q8** Did the original draw a page counter?

## Sources

- **A** Readme from the installer, mirrored at <https://support.moonpoint.com/downloads/windows/comics/CDisplay_Comic_Reader_Utility.txt>
- **B** The author's 2004 feature list, reposted at <https://www.pcreview.co.uk/threads/cdisplay-v1-8-sequential-image-viewer.1973249/>
- **C** Review, 2011: <https://www.instantfundas.com/2011/09/6-digital-comic-book-readers-or-image.html>
- **D** A user's settings list: <https://www.retromags.com/forums/topic/2529-recommended-cdisplay-settings/>
- **E** Download mirror notes: <https://support.moonpoint.com/downloads/windows/comics/CDisplay.php>
- **F** wikiHow "Use CDisplay", copy at <https://tipsmake.com/how-to-use-cdisplay>
- **G** Review, 2008: <https://www.ghacks.net/2008/01/28/view-comic-books-with-cdisplay/>
