# Project Guide — Duplicate File Finder

Detailed usage instructions, architecture notes, testing coverage, and known limitations for **Duplicate File Finder**. For an overview and quick start, see [README.md](README.md).

## Contents

- [User guide](#user-guide)
- [How duplicate detection works](#how-duplicate-detection-works)
- [Architecture and project structure](#architecture-and-project-structure)
- [Testing](#testing)
- [Runtime files and settings](#runtime-files-and-settings)
- [Known limitations](#known-limitations)

---

## User guide

> **Safety warning:** Only test quarantine or permanent deletion on disposable copies. Never run destructive actions on the only copy of important files.

### Welcome screen

Running the project opens a welcome screen with two choices:

- **Launch GUI** opens the Swing graphical application in a maximized window.
- **Launch CLI** opens the interactive numbered menu in a separate Windows Command Prompt.

### GUI guide

#### 1. Select and scan a folder

1. Type a directory path or click **Browse**.
2. Select the folder to scan.
3. Click **Scan**, or select **File > Start Scan**.
4. Wait for the status line to report how many duplicate groups were found.

Large scans may take time; avoid closing the program while it is reading and hashing files.

#### 2. Read the results

Only confirmed duplicate files are shown. The results table contains:

| Column | Meaning |
|---|---|
| Select | Checkbox used to choose a file for an action |
| File Name | Name of the duplicate file |
| File Path | Full location of the file |
| Size (KB) | File size in kilobytes |
| Duplicate Group | Files with the same number contain matching content |

Tick the checkbox in the **Select** column. Highlighting a row does not select the file for quarantine or deletion.

#### 3. Export results

1. Scan a directory first.
2. Open **File > Export Results**.
3. Choose **CSV** or **JSON**.
4. Choose the output filename and location.

Export the current scan before quarantining or deleting files; otherwise, rescan before exporting.

#### 4. Quarantine duplicate copies

1. Tick the files to move.
2. Keep at least one file unchecked in every duplicate group.
3. Click **Quarantine** and confirm the action.

The application prevents quarantining every copy in a group (**Keep One Copy** rule). Files are moved into the configured quarantine folder and recorded in `quarantine/audit.log` so they can be restored.

#### 5. Restore quarantined files

1. Open **View > Quarantine**.
2. Click **Refresh** to load the current quarantined files.
3. Tick the required files.
4. Click **Restore Selected** and confirm.
5. Use the window's **Close** button to return to the main window.

Restoration will not overwrite another file already present at the original path.

#### 6. Permanently delete duplicate copies

1. Tick the duplicate files to remove.
2. Keep at least one file unchecked in every group.
3. Click **Delete Selected**.
4. Read the warning and confirm only if the files are disposable.

Permanent deletion cannot be undone and is only available in the GUI.

### Menu reference

| Menu | Available actions |
|---|---|
| File | Select Directory, Start Scan, Export Results, Exit |
| Edit | Display current Settings |
| View | Dashboard, Results, Quarantine |
| Help | How to Use, About |

### CLI guide

Start the CLI from the welcome screen or directly via:

```powershell
cd "Duplicate File Finder"
java -cp ".\dist\Duplicate_File_Finder.jar" duplicatefilefinder.MainApp --cli
```

Interactive menu options:

```text
1. Scan directory
2. View last scan result
3. Export results
4. Quarantine duplicates
5. Restore from quarantine
6. Settings
7. Exit
```

- Enter the directory path when prompted.
- Results show group count, wasted bytes, SHA-256 hashes, and full paths.
- CSV and JSON exports require a complete output path.
- File choices for quarantine and restore are entered as comma-separated numbers (e.g. `1, 3`).
- At least one copy in every duplicate group must remain outside quarantine.
- Scan again after quarantining or restoring files.
- Option 6 displays and saves the current settings; it does not edit them.

---

## How duplicate detection works

The application compares file content rather than file names:

1. `FileScanner` recursively collects files from the selected directory.
2. Files smaller than the configured minimum size or outside the extension filter are excluded.
3. `DuplicateDetector` groups the remaining files by byte size.
4. Files with a unique size are skipped because they cannot have an exact copy in the scanned set.
5. `HashCalculator` computes SHA-256 hashes for the remaining candidates in parallel.
6. Files with matching hashes are placed into `DuplicateGroup` objects and sorted by estimated wasted space.

Symlinks are skipped by default. Unreadable nested folders are logged and skipped so the scan can continue.

---

## Architecture and project structure

### Core classes

| Class | Responsibility |
|---|---|
| `WelcomeScreen` | Configured entry point and GUI/CLI mode chooser |
| `MainApp` | Internal argument-based application launcher |
| `Main` | Main Swing window, results table, export, quarantine, and deletion actions |
| `CLIMenu` | Interactive console menu |
| `QuarantineWindow` | Displays and restores quarantined files |
| `AppController` | Coordinates scanning, detection, reports, settings, and quarantine |
| `FileScanner` | Recursive file collection and filtering |
| `DuplicateDetector` | Size grouping and duplicate detection |
| `HashCalculator`, `HashUtil` | Parallel SHA-256 hashing |
| `DuplicateGroup<T>` | Stores matching files and calculates wasted space |
| `QuarantineManager` | Quarantine, audit logging, restoration, and deletion services |
| `ReportGenerator` | Console, CSV, and JSON output |
| `AppSettings`, `Logger` | Persisted configuration and file activity logging |

### Repository layout

```text
Duplicate-File-Finder/
|-- README.md
|-- PROJECT_GUIDE.md
|-- .gitignore
|-- UML/
|   |-- Duplicate-File-Finder-Class-Diagram.drawio
|   |-- UML.png
|   `-- UML_FLOW.png
|-- Testing results/
|   `-- Group_26_Testing_Results.pdf
|-- Video and slides/
|   |-- Group_26_Duplicate_File_Finder_Slides.pptx
|   `-- Group_26_Presentation_Video.mp4
`-- Duplicate File Finder/
    |-- build.xml
    |-- manifest.mf
    |-- nbproject/                  # NetBeans Ant configuration
    |-- src/duplicatefilefinder/    # Java source, Swing .form files, and resources
    |-- test/duplicatefilefinder/   # JUnit 4 tests and manual test fixtures
    `-- sample-data/                # Small text fixtures
```

---

## Testing

The project was verified through both automated JUnit 4 tests and manual GUI testing. Supporting evidence is in [Group_26_Testing_Results.pdf](Testing%20results/Group_26_Testing_Results.pdf).

### Automated tests (JUnit 4)

| Test class | Scope | Verified behaviour |
|---|---|---|
| `FileScannerTest` | Directory scanning | Empty folders, deeply nested directories, invalid or unreadable paths |
| `DuplicateDetectorTest` | Duplicate detection & hashing | Identical files with different names, unique files ignored, zero-byte handling |
| `AppSettingsTest` | Configuration | Rejects invalid values such as negative file sizes and zero thread counts |
| `ReportGeneratorTest` | Report generation | CSV and JSON output, null input handling |
| `QuarantineManagerTest` | Quarantine & restore | File movement, audit logging, restoration to original paths, invalid input rejection |
| `AppControllerTest` | Integration | Component coordination, invalid directory paths and export formats |

#### Running tests in NetBeans

1. Open `Duplicate File Finder` in Apache NetBeans.
2. Right-click the project in the **Projects** window and select **Test** (or right-click an individual test class and choose **Test File**).

### Manual GUI test scenarios

| Test case | Expected result |
|---|---|
| Scan the test directory | Duplicate files are identified and grouped correctly |
| Export CSV / JSON results | Report file is generated at the chosen path |
| Quarantine a duplicate file | Selected file moves to quarantine and appears after clicking **Refresh** |
| Restore a quarantined file | File returns to its original directory and is detected again on rescan |
| Attempt to quarantine every copy in a group | Operation is blocked by the **Keep One Copy** safety rule |
| Permanently delete a selected duplicate | Selected file is permanently removed after confirmation |

---

## Runtime files and settings

Runtime paths are relative to the working directory from which the application is launched. Run the app from the inner `Duplicate File Finder` folder for consistent paths:

- `config/settings.ser` — serialized application settings (delete this file to reset to defaults).
- `logs/dff.log` — activity and error log.
- `quarantine/` — quarantined files and `quarantine/audit.log` mapping original paths for restoration.

---

## Known limitations

- The welcome screen's **Launch CLI** button is Windows-specific (`cmd.exe` / `java.exe`).
- Large GUI scans run synchronously on the Swing UI thread and may make the window appear unresponsive until scanning finishes.
- The Settings views display current values but do not allow editing them in the UI.
- The quarantine window requires clicking **Refresh** before files appear.
- Use the quarantine window's **Close** button; clicking its title-bar **X** exits the entire application.
- Export results before quarantining/deleting, or rescan afterward so the report matches the filesystem.
- Default minimum file size is 1 byte, so zero-byte files are excluded by default.
- Permanent deletion is only available through the GUI (not the CLI).
