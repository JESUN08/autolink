# Autolink — Drive Your Great Deal

> *The story of a Dhaka-based Japanese reconditioned vehicle importer and the zero-cost, bilingual digital showroom built to bring transparent car buying online.*

---

## 1. What Is Autolink?

Located in **Nadda, Baridhara, Dhaka, Bangladesh (1229)**, **Autolink** is a trusted importer and wholesaler of Japanese reconditioned (JDM) vehicles. Built on a reputation of **60K+ followers** and a **98% recommendation rating**, the showroom specializes in in-store pickup and transparent, wholesale-priced deals.

In a market where mileage rollbacks and unverified car grades can make buying a reconditioned vehicle risky, Autolink operates on one core promise: **genuine auction sheets, real mileage, and real auction grading.**

### What Autolink Offers
* **Verified Imports:** Every vehicle comes with authentic Japanese auction sheet and odometer verification.
* **Custom Japan Auction Bidding:** Buyers can order their exact preferred model, year, color, and grade directly from Japan auctions.
* **End-to-End Ownership Support:** From BRTA registration and tax token assistance to hybrid battery/engine warranty coverage, 50-point pre-delivery inspections, detailing, vehicle exchange/trade-ins, and nationwide covered delivery across Dhaka, Chattogram, and Bangladesh.

---

## 2. The Vision Behind the Website

Autolink needed a digital storefront that felt as trustworthy and straightforward as walking into the showroom—without paying monthly SaaS fees, subscription hosting bills, or hiring a backend maintenance team.

The goal was clear:
1. **Zero-Overhead Architecture:** Host the entire site statically on **GitHub Pages** (`jesun08.github.io`) with all media served straight from the repository.
2. **Spreadsheet-Powered Live CMS:** Use a single **Google Sheet (`Autolink Website Data`)** as the live backend via Google's `gviz` API so updating car prices, adding new arrivals, or changing showroom hours takes seconds—no coding required.
3. **True Bilingual Accessibility:** Serve every buyer in Bangladesh seamlessly in both **English (`EN`)** and **Bangla (`বাংলা`)** with instant switching and zero page reloads.
4. **Built for Speed on Any Device:** Deliver instant repeat visits through `localStorage` caching, lazy-loaded photo carousels, and clean mobile-first design.

---

## 3. How the Website Was Built (and Refined)

What started as a simple showcase evolved through real-world testing and iteration into a complete digital showroom:

* **The Front Door (Hero Section):** A full-bleed showroom banner paired with Autolink's tagline (*"Drive your great deal."*), social proof (`60K Followers`, `98% Recommend`), live **Open / Closed** status calculated in real time against `Asia/Dhaka` time (`9 AM – 5 PM` daily), and direct CTAs to browse stock or chat on WhatsApp.
* **Ready Stock Catalog:** Filterable vehicle cards (Hybrid, Sedan, SUV, Crossover, Wagon) with multi-photo swipeable carousels, live photo counters, localized badges/specs, and one-tap WhatsApp inquiry buttons that pre-fill the car name.
* **Services & Showroom Story:** Bilingual service cards pulled dynamically from the `Services` tab, a **Why Autolink** highlight section featuring the original Facebook showroom showcase, and an ordered **5-photo Gallery** of showroom arrivals.
* **Streamlined Navigation:** Two overlapping menus were merged into a single clean right-side slide-out drawer (`☰`) housing both section jump links and quick actions (Call, WhatsApp, Facebook, Google Maps, Copy Address, Share)—zero clutter, zero duplicate items.
* **The Dark Navy Finishing Touch:** Inspired by clean, high-trust service sites, the page closes with a dark navy **Custom Car Request** form (where buyers can submit their dream JDM model via pre-filled WhatsApp message or `mailto:` directly to `autolink.showroom@gmail.com`) and a matching footer with live status, full contact info, and quick links.

---

## 4. Showroom Directory & Links

* **Address:** Nadda, Baridhara, Dhaka, Bangladesh, 1229
* **Showroom Hours:** Monday – Sunday, 9:00 AM – 5:00 PM (`Asia/Dhaka`)
* **Phone / WhatsApp:** `+880 1711-090345`
* **Email:** `autolink.showroom@gmail.com`
* **Facebook:** [facebook.com/share/19QX3SYVAH](https://www.facebook.com/share/19QX3SYVAH/)
* **Google Maps:** [Open Autolink on Google Maps](https://maps.app.goo.gl/xqfR1MizHiMgDYRu9?g_st=ac)

---

## 5. Under the Hood (Quick Reference)

| Component | Role |
| :--- | :--- |
| `index.html` | Single-file storefront containing layout, EN/বাংলা translations, carousels, live hours logic, and `gviz` data loader |
| `Google Sheets (gviz)` | Live CMS with 4 tabs: `Settings`, `Cars`, `Services`, and `Gallery` |
| `GitHub Raw Assets` | Hosts the showroom banners, logo, car photos, and gallery `.webp` images |
| `localStorage` | Caches sheet data (`autolink_gviz_cache_v7`) for fast repeat loads |

---

© 2026 **Autolink** — *Drive your great deal.*
