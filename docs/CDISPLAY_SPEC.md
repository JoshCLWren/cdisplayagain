# CDisplay behavior spec

This file describes how the original CDisplay 1.8.1 (David Ayton, Windows, 2004) behaves, so cdisplayagain can match it. It describes behavior only, in our own words. It holds no code, text, images or other material from the original program.

## How this was studied

The original installer (MD5 `9979f29947c17f346297a3c78214e054`) was unpacked without running it. The behavior below comes from its menus, dialogs and settings screen (form resources), its help file, its readme, its saved-setting names and the first-run default for each setting. Disassembly was used only to read those defaults.

## How to read this spec

Each item has an ID, the behavior, where it comes from, cdisplayagain's status and acceptance criteria (AC) that a test can check.

Source marks:

- **[B]** confirmed from the original program (menus, dialogs, help file, defaults).
- **[W:x]** from a written source listed at the end.
- **[P]** from this project's notes (`docs/PARITY.md`).
- **[U]** unconfirmed.
- **[A]** an addition in the clone. It adds to the original and changes nothing the original did.

The clone follows the original wherever they differ.

Status: **done** means cdisplayagain does it today. An issue number means the work is planned there.

Keys: a letter alone is a main action, Shift gives a second related action, Ctrl changes a setting, and Ctrl+Shift changes a second related setting. [B] Letter keys work in either case unless Shift is named.

## 1. Window and screen

- **WIN-1 No window chrome.** No title bar, menu bar, toolbar or status bar. The page fills the screen. Commands come from keys or from a popup menu that opens only on a right-click or `F10`. [B] Status: done (Tk); Qt rule in #97.
  - AC: after start, no menu bar, toolbar or status bar exists, and the page view fills the window.
- **WIN-2 Starts full screen.** Windowed mode is off on first run. [B] Status: done.
  - AC: on a first run, the window is full screen.
- **WIN-3 `W` toggles full screen and windowed mode.** The mode, and the windowed position and size, are kept for the next run. [B] Status: toggle done; keeping it is #106.
  - AC: press `W`, move the window, quit, start again: the window opens windowed at the same place and size.
- **WIN-4 Small cursor, on by default.** The pointer is reduced to a dot so it does not distract. Ctrl+`C` toggles it. [B] Status: cdisplayagain hides the pointer in full screen; the small cursor is #111 and #106.
  - AC: with the setting on, the pointer is a small dot; with it off, the normal arrow shows.
- **WIN-5 Background colour:** automatic (default), black, white, grey, or a custom colour. It fills the screen around the page. [B] Status: done; the automatic choice and saving it are #106.
  - AC: each choice paints the area around a small page in that colour.
- **WIN-6 Tooltips on every control, on by default, with a setting to turn them off.** [B] Status: #92.
  - AC: resting the pointer on a settings control shows its tip; with tips off, none shows.
- **WIN-7 `F1` opens help for what is on screen.** [B] Status: help dialog done; help per screen is open (low priority).
  - AC: `F1` opens help; `F1` in the settings dialog opens help on settings.
- **WIN-8 `M` minimises, `X` quits.** [B] Status: done. `Esc` and `q` also quit in the clone [A]; `Esc` first closes any open dialog or picker, as in the original.
  - AC: `M` minimises; `X` quits after saving the reading position.
- **WIN-9 `F5` redraws the current page from its source image.** [B] Status: #111.
- **WIN-10 Page number overlay** at the bottom right after each page turn, hidden after 3 seconds. [B: a page label and a 3-second timer on the main screen; its exact text is U] Status: #113 (also fixes #58).
  - AC: the overlay shows after a page turn, is readable on white and black pages, and is gone after 3 seconds.
- **WIN-11 `I` shows the page's details** (file name and size) at the bottom left for a few seconds. Ctrl+`I` makes this happen on every page turn (off by default). [B] Status: #113.

## 2. Files and loading

- **FILE-1 Page images: JPEG, PNG, static GIF and BMP.** [B] Status: done, plus WEBP and TIFF.
  - AC: each format shows as a page; an animated GIF shows its first frame.
- **FILE-2 Archives: ZIP, RAR, ACE and TAR, also named `.cbz`, `.cbr`, `.cba` and `.cbt`.** Pages are read without unpacking the archive to disk. [B] Status: ZIP, RAR, TAR done; `.cbt`, `.cba` and `.ace` are #86.
  - AC: a fixture of each type opens and pages; no extracted files remain on disk after close.
- **FILE-3 The program never changes the comic files.** It saves only its own settings. [B] Status: done; settings file is #106.
  - AC: file checksums are unchanged after reading.
- **FILE-4 Pages are sorted in plain alphabetical order by name.** [B] Whether capital letters sort with lower case is [U]; the clone ignores case, as Windows file lists did. Status: cdisplayagain sorts in natural order today; #118 changes it.
  - AC: `p2.jpg`, `p10.jpg`, `p1.jpg` show as `p1`, `p10`, `p2`.
- **FILE-5 Info files (`.nfo`, `.txt`) show over the first page,** on by default, and a double-click or any key dismisses them without turning the page. The info text's font and colours can be set. [B] Status: display done; the setting and font are #113.
  - AC: an archive with `info.nfo` shows its text over page 1; any key removes it and page 1 stays.
- **FILE-6 `L` opens the load dialog.** It lists only files the program can open, preselects every page file in the folder, allows multi-select, and accepts archives directly. [B] Status: dialog done; folder preselection [U] for the clone. The original also had a setting for a plainer dialog. The clone uses the system dialog, which already is the plain one, so that setting has nothing to switch; it is listed in section 11.
  - AC: `L` opens the dialog; picking a folder's images opens them as one comic in name order.
- **FILE-7 Drag files or archives onto the window to open them.** [B] Status: #105.
- **FILE-8 Opening a comic file from the file manager starts the app with it loaded,** through associations for `.cbz`, `.cbr`, `.cbt` and `.cba`. [B] Status: done on macOS; Windows is #103.
- **FILE-9 Shift+`L` loads the next comic, Shift+`K` the previous one:** the next archive by name, or the next folder of images, in the folder tree. [B] Status: done on `n` and `p`; moving to the original keys is #104 and #111 (`n` stays as an extra key).
  - AC: with `a.cbz`, `b.cbz` and `c.cbz` in a folder and `b.cbz` open, Shift+`L` opens `c.cbz` and Shift+`K` opens `a.cbz`.
- **FILE-10 `R` resumes reading:** on close the program remembers the loaded files and page; `R` reloads them at that page. [B] Status: #105.
  - AC: open comic A, go to page 5, quit, start, press `R`: comic A opens at page 5.
- **FILE-11 Checksum files (`.sfv`, `.md5`, `.par`) are used when present** to check each file as it loads and that none is missing. [B] What the original showed on a mismatch [U]. Status: #109.
- **FILE-12 Recent folders, favourite folders and bookmarks.** Recent folders are remembered (a setting, off by default, drops the last folder level). Twelve favourite folders open the load dialog on Shift+`F1` to Shift+`F12`. Bookmarks save a comic and page; Shift+`B` saves to the newest slot and drops the oldest. A manage dialog edits favourites and clears history. [B] Status: #116.

## 3. Keyboard

- **KEY-1 `Space` reads the whole comic:** it steps through the current page a screen at a time, then turns the page. Shift+`Space` steps backwards. [B] Status: forward done; backward is #111.
  - AC: on a page twice the screen height, `Space` scrolls once, then turns the page; Shift+`Space` at the top of page 3 shows the bottom of page 2.
- **KEY-2 Arrow keys scroll the page in that direction,** Left and Right included. Shift with an arrow scrolls to that edge. [B] Status: Up and Down scroll; Left and Right turn pages today. #111 makes Left and Right scroll.
  - AC: Left and Right scroll a page wider than the window and do not turn the page.
- **KEY-3 `Page Down` and `Page Up` turn one page; with Shift, two pages.** [B] Status: one page done; Shift is #111.
- **KEY-4 `Home` and `End` go to the first and last page.** [B] Status: done.
- **KEY-5 `e`, `o`, `u` and `s` scroll left, up, down and right.** [B] Status: #111.
- **KEY-6 `P` opens a thumbnail page picker;** a click goes to that page; `Esc` cancels. [B] Status: #104.
- **KEY-7 Shift+`P` opens a Go To Page slider** where the page number can also be typed. [B] Status: #90.
  - AC: Shift+`P`, type `12`, `Enter`: page 12 shows.
- **KEY-8 `C` opens the settings dialog.** [B] Status: #111 (`F2` stays as an extra key).
- **KEY-9 `F10` opens the popup menu.** [B] Status: #111.
- **KEY-10 `A` starts and stops the slideshow; number-pad `+` and `-` change its speed.** [B] Status: #108.
- **KEY-11 `Z` turns zoom on or off for the current page.** [B] Status: #117.
- **KEY-12 Ctrl keys toggle settings:** Ctrl+`F`, `W` and `H` fit screen, width and height, and with Shift the "only when too big" versions; Ctrl+`S` fixed height; Ctrl+`T` two pages; Ctrl+`L` and `R` rotate; Ctrl+Shift+`L` or `R` makes scrolling follow the rotation; Ctrl+`B` colour balance; Ctrl+`G` gamma; Ctrl+`Y` yellow reduction; Ctrl+`I` page details; Ctrl+`C` small cursor; Ctrl+`Z` zooming; Ctrl+`J` manga order. [B] The help file lists Ctrl+`M` for manga order and the settings screen lists Ctrl+`J`; the clone takes both. Status: #111.
  - AC: each key changes the setting as the settings dialog would, and the change is saved.

## 4. Mouse

- **MOUSE-1 Every button has an action for a single, double and triple click,** and the wheel and plain pointer movement have actions too. [B] Status: #112.
- **MOUSE-2 Actions:** drag, next page, previous page, skip ahead two pages, next or previous by which half was clicked, zoom while held, swap the wheel's axis while held, follow the pointer, popup menu, step through the page, step back, load files, load next files, minimise, Go To Page slider, thumbnails, scroll, none. Drag, zoom and wheel-axis only on a single click; follow only on pointer movement; scroll only on the wheel; the popup only on the right button. [B] Status: #112.
- **MOUSE-3 Defaults:** left drags on a single click and goes to the next or previous page on a double click; middle swaps the wheel's axis while held; right opens the popup menu; the wheel scrolls the page and moves on to the next or previous page at the end; pointer movement zooms when zooming is on. Nothing else is set. [B: first-run values; their mapping to action names is read from the help file's description of the defaults] Status: drag, wheel and right-click done; the rest is #105 and #112.
  - AC: a left double click at 75% of the width goes forward and at 25% goes back.
- **MOUSE-4 A click fires at once when nothing is set for the next click count;** it waits for the double-click time only when a double or triple click has an action. [B] Status: #112.

## 5. Popup menu

- **MENU-1 Items, in order:** Load Files; Load Next Files; Load Previous Files; Resume Reading; a Favourites, Bookmarks and History submenu; Exit, Minimise, Windowed Mode; a Page Movement submenu (next, previous, first, last, thumbnails, slider, slideshow); Configure; a Rotate submenu; a Save Page submenu; Help and About. Each item shows its key. [B] Status: load, next, previous, settings, minimise and quit done; the rest come with their issues.
  - AC: the menu lists each item in this order, and each does what its key does.

## 6. Page sizing and layout

- **SIZE-1 Sizing modes:** fit screen, fit screen only when too big, fit width, fit width only when too wide, fit height, fit height only when too tall, fixed height, and none (own size). All keep the page's proportions. Turning one on turns off conflicting ones. [B] Status: fit screen done; the rest is #91.
- **SIZE-2 Default: fit width only when too wide, with fit width skipped for double-width pages.** Fixed height defaults to 1200 pixels (range 1 to 4096). [B] Status: #91 and #106.
  - AC: on first run, a page narrower than the window shows at its own size, a wider page fits the width, and a double-width spread is not shrunk to the width.
- **SIZE-3 Two pages side by side** (Ctrl+`T`, off by default). Forward two and back two are separate settings, both off. [B] Status: #89.
  - AC: with only forward-two on, `Page Down` moves 2 and `Page Up` moves 1.
- **SIZE-4 Manga order** (off by default): in two-page mode the lower page is on the right, and a large page starts at its top right. Page order is unchanged. [B] Status: #114.
- **SIZE-5 Rotate.** From the popup menu, This Page or All Pages, each Normal, Left, Right or Upside Down, reset on the next load. Saved settings rotate every page left or right. Scrolling follows the rotation by default. [B] Status: #107.
- **SIZE-6 Zoom.** With zooming on, a magnifier follows the pointer on a page that fits the screen (hidden at the screen edge), and on a larger page the zoom action shows the whole page. [B] Status: #117. Free zoom keys are an addition in #91 [A].
- **SIZE-7 Resizing quality** matches the Lanczos quality of the current app. [W:B] Status: done.

## 7. Colour

- **COLOR-1 Colour balance, on by default,** stretches each page so its lightest point is white and darkest is black, ignoring the 5 most extreme pixels in 1000. [B] Status: #92.
- **COLOR-2 Gamma correction, off by default,** value 2.2 when on (range 0.01 to 7.00). [B] Status: #92.
- **COLOR-3 Yellow reduction, on by default,** raises blue (by 20) and green (by 10) in pale-yellow pixels, using thresholds red 235, green 220, blue 127. It is skipped on pages that already have plenty of white. It runs after colour balance. [B] The original could leave orange patches on heavily yellowed pages [W:A]; the clone must not. Status: #92.
  - AC: a heavily yellowed test page gains no orange patches.
- **COLOR-5 Both only change old, yellowed scans.** The original already had a check for this: yellow reduction is skipped on a page that has plenty of white, and colour balance does nothing to a page that already runs from black to white. [B] The clone makes this a firm rule: each page is first checked for signs of an aged scan (no true-white paper, a yellow cast). A page that fails the check is shown exactly as decoded. Status: #92.
  - AC: a yellowed-paper test page comes out with whiter paper and no yellow cast.
  - AC: a clean modern digital page comes out unchanged, pixel for pixel, with both settings on.
  - AC: a heavily yellowed test page gains no orange patches.
- **COLOR-4 Edge whitening and a colour-inspector window.** The original had a hidden, experimental option that whitens page edges and speech balloons (shown with Ctrl+Shift+`Z`), and a window showing the colour value under the pointer (Ctrl+Shift+`C`). [B] Status: no issue yet; see section 11.

## 8. Performance and memory

- **PERF-1 Page buffer: 3 pages by default** (two ahead and one behind), range 1 to 8. [B] Status: #92 and #96.
  - AC: with a buffer of N, N pages around the current one are prepared.
- **PERF-2 Thumbnails are made in the background as soon as a comic loads,** on by default. [B] Status: #104.
- **PERF-3 File buffer and tablet arrow keys.** A setting (off by default) pre-loads up to 100 files into memory to save laptop battery, and another (off by default) gives the arrow keys tablet functions: step through the page, step back, popup menu and load next. [B] Status: no issue yet; see section 11.

## 9. Slideshow

- **AUTO-1 `A` starts a slideshow** that steps like `Space`, every 2 seconds by default; `A` again stops it; number-pad `+` and `-` change the speed. [B] Status: #108.

## 10. Settings

- **SET-1 Settings dialog** with pages for sizing, colour, yellow reduction, program settings and mouse, and OK, Cancel, Apply, Default and Help buttons. Default resets every value. [B] Status: #106 (saving) and the issues above (each setting).
- **SET-2 Every setting is saved between runs,** with the first-run values listed in this spec. [B] Status: #106.
- **SET-3 Save Page** puts the current page on the clipboard or in an image file whose extension matches its format. [B] Status: #115.

## 11. Additions and items not yet planned

Additions [A], which change nothing the original did:

- Extra keys: `n` loads the next comic, `q` and `Esc` quit, `F2` opens settings. None of them is used by the original's key map.
- More page formats (WEBP, TIFF), manual zoom keys (#91), and a wider slideshow speed range (#108).

In the original, with no issue yet (lowest priority): edge whitening and the colour inspector (COLOR-4), the file buffer and tablet arrow keys (PERF-3), and the plain-dialog setting (FILE-6).

## 12. Open questions

- **Q1** What the page number overlay showed (page only, or page of total). The clone shows `page / total`.
- **Q2** What the original showed when a checksum did not match. The clone shows a short notice naming the file (#109).
- **Q3** The comparison direction of each yellow-reduction threshold. #92 decides it against a test page.

## Written sources

- **W:A** Readme from the installer, mirrored at <https://support.moonpoint.com/downloads/windows/comics/CDisplay_Comic_Reader_Utility.txt>
- **W:B** The author's 2004 feature list, reposted at <https://www.pcreview.co.uk/threads/cdisplay-v1-8-sequential-image-viewer.1973249/>
- **W:C** Review, 2011: <https://www.instantfundas.com/2011/09/6-digital-comic-book-readers-or-image.html>
- **W:D** A user's settings list: <https://www.retromags.com/forums/topic/2529-recommended-cdisplay-settings/>
- **W:F** wikiHow "Use CDisplay", copy at <https://tipsmake.com/how-to-use-cdisplay>
- **W:G** Review, 2008: <https://www.ghacks.net/2008/01/28/view-comic-books-with-cdisplay/>
