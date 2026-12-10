# 📋 digiArchive v5.4.0 — Release Notes
### Media Analytics, Vault Inventory Summary Reports (FR-35), Light Theme Parity & SQL Workbench

**Release Version:** `v5.4.0`  
**Release Date:** 09 December 2026  
**Build Target:** Linux x86_64  
**Release Theme:** Milestone v5.4.0 (FR-35) — Media Analytics & Summary Reports  
**Git Tag:** `v5.4.0`  

---

## 🌟 Executive Summary

**digiArchive v5.4.0** completes **Milestone v5.4.0 (FR-35)**, adding a real-time **Reports & Analytics** dashboard to the File Vault Explorer, a dedicated `VaultSummaryReporter` export engine in `src/reporting.py`, full Light/Dark theme inheritance across all 6 themes in `src/app_styles.py`, and an interactive 37-query developer SQL workbench (`scripts/catalog_sql_workbench.py`).

All 38 automated test suites pass with zero regressions (`38/38 PASSED`).

---

## 🚀 Key Improvements & Highlights in v5.4.0

### 1. Reports & Analytics Sub-Tab (FR-35)
* **6 Asynchronous KPI Cards (`KpiMetricsWorker`):**
  * **📷 Camera & Hardware Breakdown:** Top camera models and photo counts.
  * **🎵 Audio Genre & Artist Profile:** Track counts, listening hours, and average bitrates.
  * **🎬 Video Resolution & Codecs:** 4K UHD, 1080p FHD, 720p HD, and SD runtime distribution.
  * **📄 Document Archive Profile:** PDF counts, total pages, distinct authors, and encrypted counts.
  * **📅 Temporal Capture Timeline:** Asset distribution across Modern, Recent, Archival, and Legacy brackets.
  * **💾 Media Storage Volume Distribution:** Physical gigabytes across Video, Images, Audio, Documents, and Other.
* **Downloadable Summary Reports (`SummaryReportExportWorker`):**
  * Exports formatted `.xlsx` workbooks and streaming `.csv` dumps to `<vault_root>/.archive/summary_reports/`:
    * `Camera_Hardware_Inventory_Report_*.xlsx`
    * `Audio_Catalog_Genre_Report_*.xlsx`
    * `Video_Codec_Resolution_Matrix_*.xlsx`
    * `Document_Archive_Inventory_*.xlsx`
    * `Master_Media_Inventory_Executive_Summary_*.xlsx`
    * `Raw_Metadata_Catalog_Dump_*.csv`
  * Displays dynamic `Last Run` timestamps and 1-click folder access (`📂 Open summary_reports/ Folder`).

### 2. Full Light & Dark Theme Inheritance (`app_styles.py` & `vault_explorer_ui.py`)
* Fixed a broken CSS block in `ZINC_ALABASTER_STYLESHEET` (Light theme) that disrupted downstream widget rules.
* Added `QMenu`, `QToolTip`, `QTabBar`, `QTableWidget`, `QHeaderView`, `QProgressBar`, and Metadata/Reports frame selectors across all 6 themes.
* Removed hardcoded dark `setStyleSheet` overrides from **File Metadata Explorer** and **Reports & Analytics** so cards, ribbons, tables, and menus inherit the active theme cleanly.

### 3. Developer Diagnostics & Code Hygiene
* **SQL Workbench (`scripts/catalog_sql_workbench.py`):** Interactive shell with 37 reusable SQL queries, parameter prompts, millisecond timing, and CSV export.
* **KPI Benchmark Script (`scripts/benchmark_kpi_queries.py`):** Standalone latency benchmark for the 6 FR-35 aggregation queries.
* **Linter & Test Hook Cleanup:** Removed unused imports across `vault_explorer_ui.py`, `digiArchive.py`, and `reporting.py`, added missing `Union` type import, and fixed the `UnboundLocalError` on `url` in `conftest.py`.
