# FKVAR LTD — Commercial Building Construction & Smart Engineering Web Platform

A modern, single-file responsive web application built for **FKVAR LTD** (`Company No: SC909598`), a UK commercial construction and structural engineering firm registered in Livingston, Scotland (`SIC 41201`).

---

## 🏢 Corporate & Statutory Profile
* **Company Name:** FKVAR LTD
* **Companies House Number:** `SC909598` (Registered in Scotland)
* **Registered Office:** 24 Clement Rise, Livingston, West Lothian, EH54 6JY, Scotland, UK
* **Nature of Business (SIC):** `41201` — Construction of commercial buildings
* **Telephone:** +44 7887178610
* **Email:** falguna.kosuri@gmail.com

---

## ✨ Key Features & Capabilities

### 1. Dynamic Hero Section (10-Image Automatic Slideshow)
* Full-bleed, high-clarity commercial construction photography cycling automatically every **3 seconds (`3000ms`)**.
* Includes manual previous/next controls, live slide captions, and 10 interactive progress indicators.
* Clean bottom-edge typography so construction visuals remain unobstructed.

### 2. Interactive Commercial Construction Plans (`SIC 41201`)
* Filterable architectural portfolio across **Industrial & Logistics**, **Office & Tech Hubs**, and **Retail & Showrooms**.
* **Interactive CAD Blueprint Modal:** Displays custom SVG architectural schematics, clear-span dimensions, structural steel specs (`S355JR`), EPC energy ratings, and estimated build timelines.
* One-click **"Quote Plan"** integration that pre-loads blueprint parameters directly into the quote calculator.

### 3. 5-Member Engineering Board & Site Operations Showcase
* Highlights FKVAR LTD's multidisciplinary engineering leadership (Principal Structural Engineer, Lead 5D BIM Architect, Senior Quantity Surveyor, MEP & Net-Zero Lead, and Commercial Site Operations Director) alongside site photography.

### 4. Instant GBP (`£`) Quote Calculator & Online Payment Portal
* **Real-Time Estimation:** Calculates net build cost, specification tier multipliers (*Shell & Core*, *Cat-A Turnkey*, *Smart Net-Zero*), engineering add-ons (5D BIM, Piling, Solar PV + EV, AI Security), estimated build duration, and 20% UK Commercial VAT.
* **Integrated Checkout Modal:** Enables clients to pay the **£495.00** deductible Architectural Site Survey & 60-Day Price-Lock deposit via **Credit/Debit Card**, **Express Wallet (Apple/Google Pay)**, or **UK BACS Faster Payments**.
* Generates an instant transaction reference and printable pro-forma receipt.

### 5. Verified Client Reviews & Live Submission
* Displays verified commercial client testimonials with dynamic average rating calculations.
* Includes an interactive **"Write a Client Review"** form with a 1–5 star selector that publishes new feedback immediately to the page.

### 6. Gemini-Powered AI Construction Engineer Bot
* Floating conversational AI assistant pre-configured with FKVAR LTD's statutory credentials, commercial `£/sq ft` pricing, `ISO 19650` BIM standards, and Scottish Building Warrant guidance, complete with offline fallback responses.

---

## 🛠️ Technology Stack
* **Markup & Styling:** HTML5, Tailwind CSS (via CDN)
* **Typography & Icons:** Google Fonts (`Inter` & `JetBrains Mono`), Font Awesome 6.5
* **Graphics:** Custom inline scalable vector graphics (`SVG`) for the FKVAR LTD brand logo and CAD structural blueprints
* **Interactivity & AI:** Vanilla ES6+ JavaScript, Google Gemini API (`gemini-3-flash-preview`)

---

## 🚀 Quick Start & Deployment

### Running Locally
Because the entire application is self-contained inside `index.html`, no build step or Node.js installation is required:
1. Download or clone `index.html` to your local machine.
2. Double-click `index.html` to open it directly in any modern web browser (Chrome, Edge, Safari, Firefox).

### Enabling Live Gemini AI Responses
To connect the floating **FKVAR AI Engineer** bot to your own Google Gemini API key in production:
1. Open `index.html` and locate the `handleAIChatSubmit` function inside the `<script>` tag.
2. Insert your API key into the `const apiKey = "";` variable (or proxy the request through a secure backend endpoint before deploying publicly).

### Hosting Online
Upload `index.html` to any static web host or cloud platform such as **Netlify**, **Vercel**, **GitHub Pages**, **Cloudflare Pages**, or standard cPanel/Apache/Nginx web hosting.

---

## 📄 License & Ownership
© 2026 **FKVAR LTD** (Company No. SC909598). All rights reserved.