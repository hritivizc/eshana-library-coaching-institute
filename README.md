# Eshana Library & Coaching Institute (ELCI) — QR Landing Page

This repository hosts a single-page QR landing website for **Eshana Library & Coaching Institute (ELCI)** in **Sikar, Rajasthan**.

## Live site (GitHub Pages)

- https://hritivizc.github.io/eshana-library-coaching-institute/

## What this page does

- **Step 1:** Collects visitor **Name** + **Phone**.
- **Step 2:** Asks the visitor to:
  - Follow on **Instagram**
  - Review on **Google Maps**
- **Step 3:** Confirms and shows the **membership offer** + **WhatsApp group** link.

## Business info (from the page)

- **Name:** Eshana Library & Coaching Institute (ELCI)
- **Location:** Radhakishanpura, Ward No. 38, Sikar, Rajasthan
- **Phone:** 9414467175, 8696467175
- **Instagram:** https://www.instagram.com/eshana_library_siker
- **Google Maps:** https://maps.app.goo.gl/rVhevAK7qmWYaZtK9
- **WhatsApp Group:** https://chat.whatsapp.com/I3UByhsgEWuDjJ3gjscUuu

## Data capture (Google Apps Script)

The page sends the submitted name/phone to a Google Apps Script endpoint via an image-beacon request (CORS-safe):

- Update the endpoint here: `index.html` → `SCRIPT_URL`

## Local preview

```bash
python3 -m http.server 5173
```

Then open:

- http://localhost:5173/

## Repository contents

- `index.html` — the complete website (HTML + CSS + JS)
