# CHARGALI SELECT — International B2B Trade Platform

**CHARGALI SELECT** is an international B2B commercial initiative of **Chargali Legacy**, connecting selected Georgian wine and spirits producers with international importers, distributors, wholesalers, and strategic commercial partners across Africa, the Middle East, and Asia.

---

## 🌐 Live Platform & Ecosystem
- **CHARGALI SELECT:** Static B2B Trade Website (`chargali-select`)
- **Chargali Legacy:** [https://chargali-legacy.blogspot.com/?m=1](https://chargali-legacy.blogspot.com/?m=1)

---

## ✨ Key Features

- **Multi-Language Support (4 Languages):** Instant client-side switching with persistent `localStorage` state:
  - `EN` — English
  - `KA` — Georgian (ქართული)
  - `RU` — Russian (Русский)
  - `AR` — Arabic (العربية) with full automatic **RTL (Right-to-Left)** layout mirroring
- **Modern B2B Architecture:**
  - Sticky glassmorphic navigation bar with responsive mobile menu
  - Split B2B Hero section with product category overview (`01 / WINE`, `02 / BRANDY`, `03 / CHACHA`, `04 / SPIRITS`)
  - Dedicated visual showcase blocks for Positioning, Georgian Premium Wine, Georgian Chacha, Selected Georgian Spirits, Business Network, Distribution Partnerships, International Markets, and Business Enquiry
  - Structured sections for International Buyers & Georgian Producers network, Cooperation Models, Target Regions, and Chargali Legacy Vision
- **Posts & Announcements Form:** Interactive client-side post creation, category tagging (`TRADE UPDATE`, `PORTFOLIO`, `MARKETS`, `CHARGALI LEGACY`), feed rendering, and post deletion persisted via `localStorage`.
- **Direct B2B Enquiry Form:** Pre-formats subject lines and inquiry details (Name, Company, Business Email, Country/Region, Area of Interest, Message) directly into an email client (`chargalilegacy@gmail.com`).
- **Zero-Dependency Static Build:** Pure semantic HTML5, modern CSS3 (Grid, Flexbox, CSS Variables), and Vanilla JavaScript — fast-loading and ready for GitHub Pages.

---

## 📁 Repository Structure

```text
├── index.html                                    # Complete standalone B2B platform (HTML, CSS, JS, posts feed, and i18n dictionary)
├── README.md                                     # Project documentation
├── file_000000009314821198e896ca8fb5c598.png     # Visual asset: Our Positioning (Georgian Products. International Opportunities.)
├── file_1797001857751.jpg                        # Visual asset: Georgian Premium Wine
├── selected-drinks.jpg                           # Visual asset: Georgian Chacha
├── file_00000000fbf08211aa32ff7757092795.png     # Visual asset: Selected Georgian Spirits
├── file_00000000d8e882118a481402ff151cb5.png     # Visual asset: Our Business Network (1)
├── Screenshot_20261201_192622_Gallery.jpg        # Visual asset: Our Business Network (2)
├── file_1797002705612.jpg                        # Visual asset: Distribution Partnerships
├── file_00000000aa4482118d789d77d18e50a8.png     # Visual asset: Exploring International Markets (Africa, Middle East, Asia)
└── file_1797002534176.jpg                        # Visual asset: Let's Build Business Connections
