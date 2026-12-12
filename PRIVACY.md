# Privacy Policy

**Effective Date:** December 12, 2026  
**Developer:** Khalid Ferchach (KFDEV)  
**Contact:** bookfactorypro@gmail.com

Book Factory Pro (Windows Desktop Application and Chrome Companion Extension) is built on a local-first architecture. Your manuscripts, book projects, and Amazon KDP credentials remain under your control.

## 1. Local-First Data Storage
- **Book Projects & Exports:** All `.bfpi` project files, interior templates, cover designs, and 300 DPI PDF/PNG exports are stored locally on your Windows machine. We do not upload or read your book manuscripts.
- **Research Data:** Captured ASINs, keyword lists, and SERP snapshots are stored in your local SQLite database.

## 2. Desktop-to-Extension Communication
- The Book Factory Pro Chrome extension communicates with the desktop application exclusively over your local loopback interface (`http://127.0.0.1:48921`).
- Traffic between the browser extension and the desktop app never leaves your device.
- When the desktop app is closed, pending scans remain queued locally in the extension until the desktop app is reopened.

## 3. Licensing & Basic Telemetry
- To validate active licenses and prevent unauthorized key sharing, the application transmits your license key, hardware identifier hash, app version, and operating system version to our licensing server.
- No Amazon KDP account passwords, banking details, sales reports, or book content are ever collected or transmitted.

## 4. Third-Party Services (Optional)
- If you configure an optional third-party AI provider API key (e.g., for quote generation or listing drafts) or use Pixabay artwork search, requests for those specific features are sent directly to the respective third-party API under their privacy policies.

## 5. Amazon KDP Auto-Fill
- On `kdp.amazon.com`, the extension only populates form fields when you explicitly trigger Auto-Fill using metadata from your own active desktop project. It does not read or transmit your KDP account credentials or royalty dashboards.

## 6. Data Deletion & Contact
To request license record removal or ask privacy-related questions, email **bookfactorypro@gmail.com**.
