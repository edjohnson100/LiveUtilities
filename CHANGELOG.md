# LiveUtilities Changelog

---
## ✨ What's New in v1.6.4

* **New unique manifest GUID:** Assigned a fresh unique add-in ID in `LiveUtilities.manifest` so it can never collide with older prototypes.
* **Updated installation documentation:** Standardized README installation instructions with Latest Release ZIP downloads and Windows/macOS hidden-folder navigation notes.

---
## ✨ What's New in v1.6.3

* **Fixed a crash when editing items with special characters in their name or comment:** A parameter comment, `CFG_` feature/visibility name, or linked script name containing a straight apostrophe, a line break in a multi-line comment, or a literal double quote could silently fail to open its Edit/Rename/Unlink dialog — clicking the button did nothing, with a `SyntaxError` visible only in DevTools. All free-text fields embedded in the palette's click handlers now go through a single, consistent encode/decode pattern that handles any character safely.

---
## ✨ What's New in v1.6.2

* **Refreshed app icon and tool clip:** Replaced the placeholder toolClip image and updated the add-in's app icon.
* **Clearer command tooltip:** The Scripts and Add-ins button description now spells out what LiveUtilities actually manages (User Parameters, Configuration Snapshots, Design Changelogs, Macro Scripts, and UI Themes) instead of a shorter generic blurb.

---
## ✨ What's New in v1.6.1

* **Fixed font controls not reaching every element:** The Themes tab's Font Family / Base Font Size selectors could write the correct CSS variables and still visibly do nothing for buttons, dropdowns, and text inputs — a browser default where form controls don't inherit `font-family`/`font-size` from the page like other elements do. All three bundled stylesheets (`liveutils_style.css`, `style.css`, `style-ej.css`) now explicitly inherit both properties on `button`, `select`, `input`, and `textarea`.

---
## ✨ What's New in v1.6.0

* **Palette geometry persistence:** The palette now remembers its width, height, position, and docking state between sessions instead of always reopening at a fixed 360x500.
* **Host-side theme storage:** Imported and edited themes now persist to disk (not just browser `localStorage`), so custom themes survive a palette reload. Added a **Remove Selected Theme** button and a **Factory Reset** that wipes both the local and host-side theme stores.
* **Six bundled theme presets:** Classic Light, Classic Dark, Gruvbox Light, Hacker, Hot Pink, and EdJ Dark now ship ready to import from the Themes tab.
* **Fleet UI standardization:** Header now shows the title with the version tag and design name stacked underneath (previously the version tag lived inline inside the title and was silently destroyed by the first tab switch — parameters/configs could fail to render as a result). Added a persistent footer showing the add-in name and version on every tab.
* **Accessibility pass:** Every themed button now defines its own readable foreground color instead of assuming white text, all interactive controls (buttons, inputs, collapsible sections, the info icons) show a visible keyboard focus ring, and error/danger-styled text and modal overlays go through themeable tokens instead of hardcoded colors. Applies to all 9 built-in themes and the sample custom theme.
* **Fixed a stale-CSS regression:** The theme stylesheet fetched at runtime had drifted from the linked base stylesheet and was silently reintroducing a section-clipping bug that had already been fixed in a prior release. Both files are back in sync.

---
## ✨ What's New in v1.5.0

* **Tracked Visibility (CFG_):** Bodies, sketches, and component occurrences named with the `CFG_` prefix now appear in a new Tracked Visibility section in the Config tab. Their browser visibility states are saved with each snapshot and restored when you load one — the same way Fusion's native Configurations work. CFG_ sketches appear in both sections since timeline suppress and browser visibility are independent controls.
* **Batch Export overhaul:** Choose your export scope — All, Active, Checked (per-row checkboxes persisted across sessions), or Filtered (currently visible rows). Exports run in alphabetical order. A completion modal shows file count and output folder. Checked-scope exports prompt to clear selections afterwards.
* **Remembered export folder:** The last-used folder is saved locally in `preferences.json` and reused automatically. A 📁 button lets you change it at any time.
* **Active snapshot pinned to top:** The currently loaded configuration always floats to the top of the snapshot list.
* **Config tab reorganized:** Section order is now Snapshots → Tracked Features → Tracked Visibility → Regroup Features → Batch Export.
* **Expanded auto-refresh triggers:** Palette now auto-syncs on browser visibility toggles and manual timeline suppress/unsuppress actions.

---
## ✨ What's New in v1.4.5

* **Text Parameter Support:** Creating and editing `Text` type parameters now works correctly end-to-end. LiveUtilities automatically handles the single-quote wrapping that Fusion requires — just type your value. Simple literals, parameter references, concatenation expressions, and conditional expressions all work directly from the palette.
* **Batch Export moved to Config tab:** The Batch Export Configs utility has been relocated from the Changelog tab to the bottom of the Config tab, where it logically belongs alongside your saved snapshots.
* **Theme accent border:** All built-in and custom themes now render a subtle primary-color border around the palette body. Legacy `style.css` files are automatically upgraded when exported from ThemeDesigner.

---
## ✨ What's New in v1.4.4

* **Regroup Features:** Clean up your timeline! You can now select a contiguous block of `CFG_` timeline groups and merge them into a single, consolidated group directly from the Live Config tab.
* **Silent Timeline Sync:** Upgraded the background event listener to detect and auto-sync timeline additions generated by silent third-party add-ins (like FingerJointsLive) without requiring a manual refresh.
* **Native-Looking UI Modals:** Replaced standard browser `confirm()` and `prompt()` popups with custom HTML modals that perfectly match your active theme and keep your workspace looking professional.

---
## ✨ What's New in v1.4.3

* **Theme Manager Tab:** Added a dedicated 5th tab to manage UI themes dynamically without leaving Fusion.
* **Custom Fonts & Scaling:** Instantly tweak the base font size and font family directly from the palette—no CSS coding required! Perfect for high-resolution monitors or accessibility needs.
* **Import/Export Engine:** Export your customized themes as individual `.json` files or batch export all custom themes as a `style.css` master override.
* **Responsive Tabs:** The UI tabs now neatly wrap and scale to accommodate the new features without crowding the interface.

---
## ✨ What's New in v1.4.2

* **Telepathic Auto-Sync:** LiveUtilities now actively listens to Fusion's native command stream. Whether you `Undo`, `Redo`, alter a parameter through Fusion's native dialog, rename a timeline feature, or delete/expand a group, the palette instantly and silently updates to match your workspace. 
* **Sketch Environment Integration:** You no longer need to exit a sketch to manage your parameters! The Live Utilities launcher has been added directly to the `Sketch > Modify` panel for seamless access while dimensioning.
* **Stop Sketch & Compute Sweeps:** The add-in automatically sweeps for background parameter changes the exact second you finish a sketch or force a global recalculation (`Compute All`), keeping your math perfectly in sync.

---
## ✨ What's New in v1.4.1

* **The Macro Sandbox (Protected Execution):** Complex native scripts (like Fusion's sample `SpurGear`) often contain `adsk.terminate()` commands that accidentally kill the entire LiveUtilities dashboard when they finish. v1.4.1 introduces a system-level sandbox that intercepts and neutralizes these commands, keeping your palette alive.
* **Package Spoofing:** We added dynamic namespace spoofing to the `importlib` executor. This allows you to link complex scripts that rely on relative imports (`from . import`) without throwing package errors.
* **UI Polish & Auto-Sorting:** Your linked macros now automatically sort themselves alphabetically (A-Z) in both the launcher and the script manager. The launcher buttons have also been tightened up for a sleeker profile.
* **Cleaner Version History:** The `C-log:` prefix has been removed from standard design saves to free up screen real estate in Fusion's Data Panel. Milestones are now cleanly marked with a `🚩` emoji so you can visually spot them instantly when scrolling through dozens of saved versions.

---
## ✨ What's New in v1.4.0

* **The Macro Board (Scripts Tab):** LiveUtilities is now a true command center. You can link your favorite standalone Python scripts (like Gridfinity generators or Canvas Greyscale tools) and launch them directly from the new "Scripts" tab. 
* **Smart Directory Picker:** When linking a new script, the add-in automatically resolves Fusion's deeply hidden system paths. With one click, you can jump directly to your personal Scripts folder, Add-ins folder, or even the dynamically hashed native Fusion Sample Scripts folder.
* **Global Plugin Registry:** Your linked scripts are saved globally, meaning your favorite macros are always available in the palette regardless of which Fusion file you have open.

---
## ✨ What's New in v1.3.1

* **Expanded Theme Engine:** We ditched the basic Light/Dark switch for a persistent, multi-theme selector. Customizations include Ocean Blue, Hacker Green, Warm Sepia, Solarized (Light & Dark), and Gruvbox Light.
* **Persistent UI Memory:** Your selected theme and active tab are now saved locally.
* **Auto-Sorting UI:** Parameters and Configuration Snapshots now automatically sort themselves alphabetically (A-Z).