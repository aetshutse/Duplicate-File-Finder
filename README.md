# Duplicate File Finder

<p align="center">
  <img src="Duplicate%20File%20Finder/src/duplicatefilefinder/resources/heading.png" alt="Duplicate File Finder logo" width="96">
</p>

![Java 25](https://img.shields.io/badge/Java-25-orange)
![NetBeans](https://img.shields.io/badge/IDE-Apache%20NetBeans-blue)
![Build](https://img.shields.io/badge/Build-Apache%20Ant-red)
![Testing](https://img.shields.io/badge/Testing-JUnit%204-green)

A Java desktop application that recursively scans directories to find exact duplicate files by content (size-first filtering + parallel SHA-256 hashing), with both a Swing GUI and an interactive CLI.

> **Note:** Originally built as a 2026 CPUT Software Design 2 group project and forked here as a personal copy.

## My Contributions

As **Testing & QA Lead** on the team, I was responsible for:

- **`AppSettings` & `Logger`** — persistent configuration validation/serialization and file-based activity/error logging.
- **JUnit 4 Automated Test Suite** — unit and integration tests across `FileScanner`, `DuplicateDetector`, `AppSettings`, `ReportGenerator`, `QuarantineManager`, and `AppController`.
- **QA & Data Safety Verification** — manual GUI testing of scanning, CSV/JSON export, quarantine/restore, permanent deletion, and the **Keep One Copy** safety rule.

## Key Features

- **Content-based detection:** Groups files by byte size first, then hashes candidates in parallel with SHA-256 to avoid unnecessary I/O.
- **Dual interface:** Swing desktop GUI and interactive numbered CLI menu.
- **Safe file actions:** Quarantine with audit-logged restore, permanent deletion (GUI), and a **Keep One Copy** rule that prevents removing every copy in a duplicate group.
- **Reporting:** Export scan results to CSV or JSON.

## Quick Start

### Requirements

- Windows 10/11 (for the full GUI + CLI launcher experience)
- JDK 25
- Apache NetBeans (with Java SE & Ant) or Apache Ant on `PATH`

### Run in NetBeans

1. Open Apache NetBeans and choose **File > Open Project**.
2. Select the inner `Duplicate File Finder` directory (contains `build.xml` and `nbproject`).
3. Click **Clean and Build**, then **Run Project**.

### Build and Run from Terminal (Ant)

```powershell
cd "Duplicate File Finder"
ant clean jar
java -jar .\dist\Duplicate_File_Finder.jar
```

To launch the CLI directly:

```powershell
java -cp ".\dist\Duplicate_File_Finder.jar" duplicatefilefinder.MainApp --cli
```

## Documentation & Artifacts

- **Full User Guide, Architecture, Testing & Limitations:** [PROJECT_GUIDE.md](PROJECT_GUIDE.md)
- **UML Diagrams:** [Class Diagram (PNG)](UML/UML.png) | [Flow Diagram (PNG)](UML/UML_FLOW.png)
- **Testing Evidence:** [Testing Results PDF](Testing%20results/Group_26_Testing_Results.pdf)

## Team Credits

Built collaboratively for **Software Design 2 (CPUT, 2026)**:

| Member | Role |
|---|---|
| Lethabo Ramatlhape | Project Lead / Integrator (`MainApp`, `AppController`) |
| Mahlogonolo Mkhawane | File Scanner (`FileScanner`) |
| Ntokozo Tyanase | Hashing & Quarantine (`HashCalculator`, `QuarantineManager`) |
| Thapelo Vundla | Duplicate Detection (`DuplicateDetector`, `DuplicateGroup`) |
| Nkazimulo Geraldine Patience Dhlamini | CLI & Reporting (`CLIMenu`, `ReportGenerator`) |
| Kungawo Sonke Mpengesi | GUI Developer (Swing UI) |
| **Amogelang Tshutse** | **Testing & QA Lead (`AppSettings`, `Logger`, JUnit suite)** |
| Nobuhle Angel Mamba | Documentation & UML |
