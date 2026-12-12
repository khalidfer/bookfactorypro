# Changelog

All notable changes to **Book Factory Pro** are documented in this file.

## [1.1.1] - 2026-12-12

### Added
- Official Microsoft Store MSIX distribution (`KFDEV.BookFactoryPro`) and Chrome Web Store companion extension.
- **AI Quote Mandala Studio** with uniform monoline Bézier rendering, full-frame clipped mandalas, hollow colorable typography, and automatic single-sided blank reverse pages.
- **Unified Image Export Dialog** supporting transparent alpha PNG, auto-crop to artwork, 150/300/600 DPI scaling, batch export, and structured `Documents/Book Factory Pro/` output folders.
- **Background Removal Pipeline** with `AI Cutout`, `Solid / White BG`, and `Line Art Alpha` modes plus live `Tolerance` and `Edge Smoothness` sliders.
- **Preflight Compliance Auditor** combining Print & Layout validation, Trademark & IP screening, and Amazon KDP Policy checks.
- **Cloud Queue** in the Chrome extension so Amazon SERP scans and captured ASINs sync automatically when the desktop app opens.

### Changed
- Upgraded KDP Auto-Fill to support First/Last author name splitting, HTML descriptions, Low-Content / Large-Print flags, and KDP AI-Generated Content disclosures.
- Modernized Interior Library table headers with print-safe light neutral fills (`#F1F5F9`) and hairline grids to eliminate ink show-through on KDP paperback stock.
- Improved responsive layout engine across `6.0" × 9.0"` and `8.5" × 11.0"` trim sizes to prevent table header clipping and bottom-margin overflow.
- Unified book title and author metadata across Cover Studio, Listing & KDP Info, and AI Listing Assistant.

## [1.1.0] - 2026-11-20

### Added
- Expanded desktop suite to 19 integrated publishing and market research tools, including Reverse ASIN Spy, Author Tracker, Seasonal Niche Calendar, Marketplace Localizer, and Trademark Safety Check.
- Introduced the local loopback bridge (`127.0.0.1:48921`) connecting the Windows desktop studio with the Chrome/Brave/Edge companion extension.
- Added 500+ editable interior templates with raw `.bfpi` import/export and real-time KDP Preflight verification.

## [1.0.0] - 2026-10-01

### Added
- Initial Windows 64-bit desktop release built with Python and Qt.
- Core 300 DPI PDF export engine, automatic paperback spine calculator, and initial puzzle, math, and planner generators.
- Local SQLite storage for book projects, trim presets, and niche research.
