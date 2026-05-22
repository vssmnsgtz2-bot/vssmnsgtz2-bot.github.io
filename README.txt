CleaFAT Website — Project README
==================================

This is a pure HTML/CSS/JS static website. No framework or build tools required.
Open any .html file directly in a browser to preview.


FILE STRUCTURE
--------------
index.html          — Homepage
about.html          — About Us page
science.html        — Science & Research page
contact.html        — Contact page
semag.html          — CleaFatSemag product page (Semaglutide oral tablet)
tietie.html         — Tietie Shou product page (Semaglutide microneedle patch)
injection.html      — Injection Pen product page (Tirzepatide pre-filled pen)
product-style.css   — Shared stylesheet for all product pages + About/Science/Contact
images/             — All image assets


PRODUCT INFORMATION
-------------------
1. CleaFatSemag (Semaglutide Tablet)
   - Active ingredient: Semaglutide 7mg per tablet
   - Packaging: 30 tablets or 10 tablets per box
   - Usage: Once daily (oral)
   - Manufacturer: Guardian Healthcare Ltd, Dhaka, Bangladesh

2. Tietie Shou (Semaglutide Microneedle Patch)
   - Active ingredient: Semaglutide 2.1mg per patch
   - Packaging: 5 patches per box
   - Usage: Once weekly (transdermal)
   - Distributed by: El Dorado Resources LLP, Kazakhstan

3. CleaFat Injection Pen (Tirzepatide)
   - Active ingredient: Tirzepatide INN 5mg/0.6ml per dose
   - Packaging: 1 pen containing 2.4ml solution (4 doses)
   - Usage: Once weekly (subcutaneous injection)
   - Manufacturer: Drug International Ltd, Tongi, Gazipur, Bangladesh


DESIGN STYLE
------------
- Reference: Hims (hims.com) — modern, approachable healthcare brand
- Primary color: #0d9488 (teal/dark green)
- Background: White (#fafaf8)
- Fonts: Playfair Display (headings) + Inter (body)
- Language: English only — NO Chinese text anywhere on the site
- Style: Clean, professional, science-backed medical brand


NAVIGATION BAR
--------------
All pages share the same 6-item navigation:
  Home | About Us | Science | Contact | Order Inquiry | Anti-counterfeiting

- The navigation bar is defined in each HTML file individually
- product-style.css controls the nav styles for product/about/science/contact pages
- index.html (homepage) has its own inline nav styles
- "Order Inquiry" and "Anti-counterfeiting" links are currently href="#" placeholders
  → Replace "#" with the actual query system URLs when ready


IMPORTANT NOTES FOR MODIFICATION
---------------------------------
1. If you update the navigation bar, you must update it in ALL HTML files to keep consistency
2. product-style.css is shared — changes affect all pages that reference it
3. The homepage (index.html) has its own inline <style> block for the nav — update separately
4. All images in the images/ folder are referenced with relative paths (e.g. images/hero_bg.jpg)
5. The website is fully English — do not add Chinese text
6. The contact form is currently static (no backend) — a backend or form service needs to be connected


COMPANY BACKGROUND
------------------
- Brand: CleaFAT (cleafat.hk)
- Founded: 2012, Hong Kong
- Focus: GLP-1 based weight management therapies for the Asian market
- Products: Semaglutide tablet, Semaglutide patch, Tirzepatide injection pen
- Certifications: GMP certified, 30+ technical patents, anti-counterfeiting system


DEPLOYMENT
----------
This is a static site — deploy by uploading all files to any web host:
- Cloudflare Pages: drag and drop the folder
- Vercel / Netlify: drag and drop or connect to GitHub
- Traditional hosting: FTP upload all files to public_html/
- Any server: serve the folder with Nginx or Apache

No build step required. No Node.js or npm needed.
