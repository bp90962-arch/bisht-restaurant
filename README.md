# 🍽️ Bisht Garhwali Restaurant (बिष्ट गढ़वाली रेस्टोरेंट)

A responsive, interactive online food ordering and restaurant showcase website built for college project presentation.

---

## 📌 Project Overview
- **Project Name:** Bisht Garhwali Restaurant Web Application
- **Type:** Frontend Web Development Project
- **Target Audience:** Restaurant Customers, College Faculty & Evaluators
- **Platform:** Cross-platform (Mobile, Tablet, Desktop)

---

## ✨ Features
1. **Interactive Digital Menu:**
   - Categorized food items (Fast Food, Chinese, Veg, Non-Veg, Egg Special, Drinks, Desserts).
   - Real-time search filter to quickly find any food item.
2. **Shopping Cart Management:**
   - Add food items to cart with single click.
   - Increment / decrement quantity or remove items dynamically.
   - Live total price and item counter updates.
3. **Table-Wise Ordering & Kitchen Display System (KDS):**
   - Customers select their Table Number (`Table 1`–`Table 10` or `Takeaway`) and optional chef note before placing an order.
   - Supports direct table QR URLs like `?table=4`.
   - Dedicated **Kitchen Screen (`kitchen.html`)** receives live orders showing Table Number, items, customizations, automatic "New Order" audio alert, and a **15-minute live countdown timer** per item (with 5-sec `< 5 min` warning beep).
4. **Order-Gated Entertainment & Free Wi-Fi (`entertainment.html`):**
   - Hidden on the Menu before ordering; unlocks 5 seconds after placing an order (locked if accessed directly without ordering).
   - Provides Hotel Free Wi-Fi SSID & Password for **20 minutes**, after which **both Wi-Fi and Games automatically deactivate**.
   - Includes **2 Multiplayer Strategy Games** (**Dots & Boxes Arena** & **5×5 B-I-N-G-O Battle**) supporting Solo (vs Smart Bot), Duo, 4 Players, and Other Active Tables.
5. **Serving Alert, Multi-Mode Billing & Customer Feedback (`index.html`):**
   - When the chef marks an order **Served to Table** on `kitchen.html`, the customer receives an instant **Order Ready** notification, followed 5 seconds later by an itemized **Digital Bill**.
   - Supports **Cash, GPay, Amazon Pay, BHIM UPI, and Card** payments, payment confirmation, interactive **5-Star Feedback & Review**, and a **Thank You** screen.
5. **Responsive & Modern Design:**
   - Clean, restaurant-themed aesthetic with warm colors on the customer menu and high-contrast dark mode on kitchen & gaming screens.
   - Mobile-first adaptive layout with smooth animations.
6. **QR Code Enabled:**
   - Scan QR code using any smartphone camera to instantly access the live website.

---

## 🚀 Live Demo & Deployment
- **Live Website URL:** `https://bp90962-arch.github.io/bisht-restaurant/`
- **Entertainment Zone (Order Required):** `https://bp90962-arch.github.io/bisht-restaurant/entertainment.html`
- **Kitchen Screen (Staff Only):** `https://bp90962-arch.github.io/bisht-restaurant/kitchen.html`
- **Hosted on:** GitHub Pages (Git-based free continuous deployment)

---

## 📱 Table & Takeaway QR Codes
Dedicated QR codes are generated for all **10 Tables** and **Takeaway** inside `qr-codes/` and viewable/printable in `qr-card.html`:
- **Tables 1–10:** `?table=1` through `?table=10` (automatically displays `YOUR TABLE NO. : TABLE X` above the menu — manual table selection removed).
- **Takeaway:** `?table=takeaway` (displays `TAKEAWAY` above the menu).

Open `qr-card.html` in your browser to view, download, or print all 11 QR cards.

---

## 🛠️ Technologies Used
- **HTML5:** Semantic structure and layout
- **CSS3:** Responsive Grid, Flexbox, custom modern color palette, animations
- **JavaScript (Vanilla JS):** Dynamic DOM manipulation, state management for cart, real-time search & filter
- **Git & GitHub:** Version control and GitHub Pages deployment

---

## 💻 How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/bp90962-arch/bisht-restaurant.git
   ```
2. Navigate into the project directory:
   ```bash
   cd "Bisht Restaurant"
   ```
3. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, Brave).
