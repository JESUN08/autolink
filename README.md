# Autolink — Importer & Wholesaler of Japanese Reconditioned Vehicles

**Tagline:** *Drive your great deal.*  
**Live Website:** [https://jesun08.github.io/autolink/](https://jesun08.github.io/autolink/)

---

## About the Business

**Autolink** is a Dhaka-based importer and automotive wholesaler specializing in **Japanese reconditioned (JDM) vehicles** in Bangladesh. Rated with **98% recommendation (49 reviews)** and followed by a community of over **60K+ followers**, Autolink focuses on transparency, authentic vehicle history, and direct wholesale pricing.

### What Sets Autolink Apart
- **Genuine Auction Sheets & Real Grading:** Every vehicle is supplied with verified Japanese auction grading and authentic odometer records—zero guesswork or tampered mileage.
- **Direct Importer Pricing:** Wholesale JDM sourcing with ready-stock vehicles available in **Dhaka** and **Chattogram**.
- **End-to-End Customer Support:** From custom bidding in Japan auctions to BRTA registration, hybrid battery warranty, and nationwide covered delivery.

### Core Services Offered
1. **Genuine Auction Sheet & Mileage Verification** — Verified Japanese auction grading and authentic odometer records for every vehicle.
2. **Custom Japan Auction Bidding & Import** — Order your exact preferred model, color, and grade directly from Japan auctions.
3. **BRTA Registration & Tax Token Assistance** — Complete documentation support for hassle-free registration and number plates.
4. **Hybrid Battery & Engine Warranty Coverage** — After-sales protection covering hybrid battery health and core engine components.
5. **Nationwide Covered Delivery** — Safe doorstep delivery to Dhaka, Chattogram, and across Bangladesh.
6. **Vehicle Exchange & Trade-In Valuation** — Fair market valuation when upgrading from your current vehicle.
7. **50-Point Pre-Delivery Inspection & Detailing** — Full mechanical check, polish, and interior sanitization before handover.

### Showroom Location & Contact
- **Address:** Nadda, Baridhara, Dhaka, Bangladesh, 1229 (Progati Sarani Rd, Kalachandpur)
- **Phone / WhatsApp:** `+880 1711-090345`
- **Email:** `autolink.showroom@gmail.com`
- **Facebook Page:** [Autolink on Facebook](https://www.facebook.com/share/19QX3SYVAH/)
- **Google Maps:** [Open Autolink in Google Maps](https://maps.app.goo.gl/hEeaEoADF9otFkxR9?g_st=ac)
- **Showroom Hours:** Daily, `9:00 AM – 5:00 PM` (`Asia/Dhaka`)

---

## About the Website

The Autolink website is a **fast, zero-cost, single-file static storefront** (`index.html`) hosted on **GitHub Pages**. It requires no backend server, no monthly SaaS subscriptions, and no database fees—everything is powered by **Google Sheets** as a live headless CMS and **GitHub** for image hosting.

### Key Features
- **Bilingual Interface (EN / বাংলা):** Instant toggle between English and Bengali across navigation, headings, specs, prices, Bengali digits, showroom hours, and form labels.
- **Dynamic Live Inventory & Filters:**
  - Category filter chips (`All Stock`, `Hybrid`, `Sedan`, `SUV`, `Crossover`, `Wagon`, etc.) generated automatically from live stock data.
  - Interactive touch-friendly **image carousels** on every vehicle card with left/right arrows, dot indicators, and slide counters (`1/5`).
  - Spec badges for auction grade, mileage, package/trim, and showroom location, paired with direct one-tap **WhatsApp Inquiry** buttons pre-filled with the vehicle title.
- **Real-Time Open/Closed Status Badge:** Automatically calculates the current time in `Asia/Dhaka` and displays a live green **Open now** or red **Closed now** badge in both the hero section and the footer.
- **Custom Import Request Form:** Dark-navy inquiry section allowing buyers to specify body type, preferred model/year, delivery date, and budget, then send the formatted request directly via **WhatsApp** or **Email** (no online payment is collected on the site).
- **Unified Slide-Out Navigation Drawer:** Sticky top bar with a clean right-side drawer containing section jump links, quick contact actions, one-click **Copy Address**, and native **Share Page**.
- **Floating WhatsApp Button (FAB):** Always accessible in the bottom-right corner for instant customer chat.
- **Resilient Image Loading:** Automatic retry logic with fallback images so photos load reliably even on slower mobile connections.
- **Client-Side Caching (`localStorage`):** Caches the latest Google Sheet payload locally so returning visitors see instant content while fresh data loads in the background.

---

## Technical Architecture

| Component | Details |
| :--- | :--- |
| **Hosting** | GitHub Pages (`https://jesun08.github.io/autolink/`) |
| **Frontend** | Single-file `index.html` (Vanilla HTML5, CSS3, ES6+ JavaScript) |
| **CMS / Database** | Google Sheets (`gviz` JSONP endpoint) |
| **Sheet ID** | `1A1tTOHZyNXezi2MXFpVQd2Ddn68p4BcNZVC2tDzDLd0` |
| **Media Storage** | GitHub Raw (`https://raw.githubusercontent.com/JESUN08/autolink/main/`) |
| **Client Cache Key** | `autolink_gviz_cache_v10` |

### Google Sheet Structure
The website reads four tabs from the connected Google Sheet:

1. **`Settings`** (`key`, `value`)
   - Stores branding (`logo`, `hero_banner`), contact details (`phone`, `whatsapp`, `email`, `facebook`, `maps_url`, `address`), bilingual taglines/missions, and daily opening hours (`hours_mon` through `hours_sun` in `HH:MM-HH:MM` format).
2. **`Cars`**
   - Columns include `title_en`, `title_bn`, `desc_en`, `desc_bn`, `category` / `type`, `badge` / `fuel`, `grade`, `mileage`, `package` / `pkg`, `location`, `price`, `image` (primary filename), and `images` (comma-separated gallery filenames).
3. **`Services`**
   - Bilingual service cards (`title_en`, `title_bn`, `desc_en`, `desc_bn`). Falls back to 7 built-in Autolink services if the tab is empty.
4. **`Gallery`**
   - Image filenames for the **Showroom & Arrivals** grid (displays up to 5 images, with built-in fallback filenames).

### Location & Map Embed Configuration
- **Maps Share Link (`DEFAULT_MAPS`):** `https://maps.app.goo.gl/hEeaEoADF9otFkxR9?g_st=ac`
- **Embed Query (`DEFAULT_MAP_QUERY`):** `AUTOLINK, Progati Sarani Rd, Kalachandpur, Dhaka 1229`
- **Zoom & Framing:** Rendered in `#mapFrame` using `&z=16&output=embed` inside a `290px` tall `.map-box` with `transform: translateY(0)` so the Google Maps **"Open in Maps"** button remains fully visible and clickable while cleanly hiding the bottom bar.

---

## How to Update the Site

- **Add or edit cars, prices, services, or hours:** Update the corresponding tab in the Google Sheet. Changes reflect automatically on the live website without touching any code.
- **Upload new car or showroom photos:** Upload the image files directly to the root of this GitHub repository and reference their exact filenames in the `Cars` or `Gallery` tab.
- **Update hardcoded defaults or layout:** Edit `index.html` and bump `CACHE_KEY` (currently `autolink_gviz_cache_v10`) so visitors' browsers immediately clear old cached data.

---

© 2026 **Autolink**. All rights reserved.
