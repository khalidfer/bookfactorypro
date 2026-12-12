# Book Factory Pro

A local-first Windows desktop publishing studio and Chrome companion extension for Amazon KDP. Build 300 DPI print-ready interiors and full-wrap covers, run live marketplace research, audit trademarks and KDP policies, and auto-fill KDP upload forms from one workspace.

**Downloads & Links**
- **Windows App (Recommended):** [Microsoft Store (MSIX)](https://apps.microsoft.com/detail/9pbfq7pd30hj?hl=en-US&gl=MA)
- **Browser Companion:** [Chrome Web Store](https://chromewebstore.google.com/detail/book-factory-pro/angllambdkmkcmlgjkeohmaababndnan) (Chrome, Brave, Edge)
- **Direct Installer:** [GitHub Releases (v1.1.1)](https://github.com/khalidfer/bookfactorypro/releases)
- **Project Website & Full Gallery:** [khalidfer.github.io/bookfactorypro](https://khalidfer.github.io/bookfactorypro/)

![Book Factory Pro Workspace](screenshots/workspace-active.png)

---

## Why Desktop + Extension Work Together

Instead of splitting book production across disconnected web tools and spreadsheets, Book Factory Pro connects your browser directly to your local Windows workspace over a private loopback bridge (`127.0.0.1:48921`):

1. **Research in the browser:** Browse Amazon normally while the extension overlays BSR, estimated monthly sales, net royalties, and KDP Indie ratios. Push any ASIN, author, or full SERP scan to the desktop app in one click.
2. **Build locally at 300 DPI:** Generate interiors, design full-wrap covers with automatic spine calculation, and manage metadata inside a single local `.bfpi` project file.
3. **Auto-fill KDP forms:** Open `kdp.amazon.com` and populate Paperback Details, HTML descriptions, 7 backend keywords, categories, and AI disclosure flags directly from your active project. If the desktop app is closed, the extension's queue holds your scans until you reopen it.

---

## Desktop Studio Modules

| Category | Included Tools |
| :--- | :--- |
| **Interiors & Generators** | 500+ editable templates (planners, journals, logbooks, trackers), Math Worksheets, Sudoku, Mazes, Mandala Generator, and AI Quote Mandala Studio (single-sided blank reverse support). |
| **Cover & Prepress** | Full-Wrap Cover Studio with automatic spine width calculation, barcode safe zones, Pixabay integration, non-destructive background removal (`AI Cutout`, `Solid BG`, `Line Art Alpha`), and 300 DPI PDF/PNG export. |
| **Market Research** | Niche Research Hub (9 Amazon marketplaces), Reverse ASIN Spy, Keyword Search & A–Z Expander, ASIN & Author Trackers, KDP Category Finder, Seasonal Niche Calendar, and Marketplace Localizer. |
| **Compliance & Publishing** | KDP Preflight Inspector (print margins, page count, Trademark/IP screening, and Amazon KDP metadata policy checks), Royalty Calculator, and Listing Assistant. |

![Cover Studio](screenshots/cover-studio.png)

---

## Chrome Companion Extension

Install from the [Chrome Web Store](https://chromewebstore.google.com/detail/book-factory-pro/angllambdkmkcmlgjkeohmaababndnan) to enable:

- **Amazon SERP Overlay:** Total results, average BSR, estimated sales, average price, KDP Indie share, opportunity score, and CSV export.
- **Product Page (`/dp/`) Card:** Live BSR/price history chart, net royalty estimate, trim/page specs, and one-click send to ASIN Tracker or Cover Studio.
- **Search Suggestions Harvester:** Captures Amazon autocomplete phrases with A–Z expansion.
- **KDP Auto-Fill Bar:** One-click form population on `kdp.amazon.com` synced with your active desktop book.

![KDP Auto-Fill Bar](screenshots/ext-kdp-autofill.jpg)

---

## Installation & Activation

1. Install **Book Factory Pro** from the [Microsoft Store](https://apps.microsoft.com/detail/9pbfq7pd30hj?hl=en-US&gl=MA) or [GitHub Releases](https://github.com/khalidfer/bookfactorypro/releases) (Windows 10/11, 64-bit).
2. Open **Settings → License & Activation** in the desktop app and enter your email and license key.
3. Install the [Chrome Extension](https://chromewebstore.google.com/detail/book-factory-pro/angllambdkmkcmlgjkeohmaababndnan).
4. Keep the desktop app running once—the extension automatically detects `127.0.0.1:48921` and links your license.

---

## Release History

- **v1.1.1 (Current):** Official Microsoft Store MSIX and Chrome Web Store releases; upgraded KDP Auto-Fill (First/Last author split, HTML descriptions, AI disclosure flags); extension offline Cloud Queue; print-safe editorial table styling in Interior Library; Pixabay integration in Cover Studio.
- **v1.1.0:** Expanded to 19 integrated tools; added local `127.0.0.1:48921` desktop-to-browser bridge; added 500+ editable `.bfpi` interior templates and KDP Preflight checks.
- **v1.0.0:** Initial local-first Windows desktop build (Python/Qt) with 300 DPI PDF export, automatic paperback spine calculator, and core puzzle/planner generators.

---

## Privacy & Local-First Storage

Your book projects (`.bfpi`), exported 300 DPI PDFs, and research databases (SQLite) remain on your local machine. The browser extension communicates exclusively with your desktop app via `127.0.0.1:48921` and never reads or stores your Amazon KDP login credentials.

## Developer & Support

Built by **Khalid Ferchach (KFDEV)**.  
For bug reports, template requests, or license support, open an issue in this repository or email `bookfactorypro@gmail.com`.

*Book Factory Pro is an independent software product and is not affiliated with or endorsed by Amazon.com, Inc.*
