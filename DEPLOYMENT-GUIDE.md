# 🚀 Cimple Tech — Deployment Guide
## GitHub → Hostinger → cimpletech.us

---

## 📁 YOUR FILE CHECKLIST

Before starting, make sure you have all these files ready:

```
cimpletech-site/
├── index.html          ← your main page (renamed from cimpletech.html)
├── 404.html            ← custom error page
├── sitemap.xml         ← for Google indexing
├── robots.txt          ← tells Google how to crawl
├── .htaccess           ← HTTPS + caching rules for Hostinger
├── og-image.jpg        ← 1200×630px image for social shares (create this)
├── favicon-32x32.png   ← your logo as favicon (create this)
├── favicon-16x16.png
└── apple-touch-icon.png
```

> **⚠️ Important:** Rename `cimpletech.html` → `index.html` before uploading.
> Hostinger serves `index.html` as the homepage automatically.

---

## STEP 1 — Set Up Your GitHub Repository

1. Go to **github.com** and log in
2. Click the **"+"** icon top-right → **"New repository"**
3. Name it: `cimpletech-site`
4. Set it to **Public**
5. Do NOT check "Add README" (keep it empty)
6. Click **"Create repository"**

---

## STEP 2 — Upload Your Files to GitHub

### Option A — Upload via Browser (easiest, no coding needed)

1. On your new empty repo page, click **"uploading an existing file"**
2. Drag and drop ALL your files:
   - `index.html`
   - `404.html`
   - `sitemap.xml`
   - `robots.txt`
   - `.htaccess`
   - Any images (og-image.jpg, favicon files)
3. Scroll down, add commit message: `Initial site launch`
4. Click **"Commit changes"**

### Option B — Via Terminal (if you're comfortable)

```bash
# In your project folder:
git init
git add .
git commit -m "Initial site launch"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/cimpletech-site.git
git push -u origin main
```

---

## STEP 3 — Connect Your Domain on Hostinger

1. Log in to **hPanel** at hpanel.hostinger.com
2. Go to **Domains** → click **cimpletech.us**
3. Click **DNS / Nameservers**
4. Make sure Hostinger's nameservers are set (they usually are by default):
   ```
   ns1.dns-parking.com
   ns2.dns-parking.com
   ```
   *(Hostinger shows you the correct nameservers in your account)*

---

## STEP 4 — Deploy Your Site on Hostinger

### Method: Upload via File Manager (most reliable)

1. In hPanel → go to **File Manager**
2. Open the **public_html** folder (this is your website root)
3. Delete any default files (like `index.php` or `default.html`)
4. Click **Upload** → upload all your files
5. **Make sure `.htaccess` is uploaded** (it may be hidden — tick "Show hidden files")

### Alternative: Use Git on Hostinger (advanced)

1. In hPanel → go to **Git** (under Advanced)
2. Click **Create** → paste your GitHub repo URL:
   `https://github.com/YOUR_USERNAME/cimpletech-site.git`
3. Set branch to `main`
4. Set deploy path to `/public_html`
5. Click **Create** → then **Pull**

> ✅ With Git connected, every time you push to GitHub, you can pull the update in Hostinger with one click.

---

## STEP 5 — Enable Free SSL (HTTPS)

1. In hPanel → go to **SSL**
2. Click **Install** next to **Let's Encrypt Free SSL**
3. Select `cimpletech.us` and `www.cimpletech.us`
4. Click **Install**
5. Wait 5–10 minutes — your site is now secure 🔒

> Your `.htaccess` file already forces all traffic to HTTPS automatically.

---

## STEP 6 — Test Your Live Site

Open your browser and visit:
- ✅ `https://cimpletech.us` — should load your homepage
- ✅ `http://cimpletech.us` — should redirect to HTTPS
- ✅ `https://www.cimpletech.us` — should redirect to non-www
- ✅ `https://cimpletech.us/anything-random` — should show your 404 page
- ✅ `https://cimpletech.us/sitemap.xml` — should show your sitemap
- ✅ `https://cimpletech.us/robots.txt` — should show your robots file

---

## STEP 7 — Submit to Google (Most Important SEO Step)

### 7A. Google Search Console

1. Go to **search.google.com/search-console**
2. Click **Add Property** → enter `https://cimpletech.us`
3. Choose **HTML tag** verification method
4. Copy the meta tag — it looks like:
   ```html
   <meta name="google-site-verification" content="XXXXXXXXXXXXXXX">
   ```
5. Paste it inside the `<head>` of your `index.html` (right after `<meta charset...>`)
6. Re-upload `index.html` to Hostinger
7. Back in Search Console → click **Verify**
8. Once verified → go to **Sitemaps** → enter `sitemap.xml` → click **Submit**

> 🎯 Google will start crawling and indexing your site within 24–72 hours.

### 7B. Google Business Profile (Critical for Local SEO)

1. Go to **business.google.com**
2. Create your free business listing for Cimple Tech
3. Add:
   - Business name: `Cimple Tech`
   - Category: `Internet Marketing Service`
   - Website: `https://cimpletech.us`
   - Phone & email
   - Service areas (list your target US cities/states)
4. Verify via phone or postcard

> 🗺️ This puts you on Google Maps and in the local pack results.

---

## STEP 8 — Create Your og-image.jpg

This is the image that shows when someone shares your site on Facebook, LinkedIn, or iMessage. Size: **1200 × 630px**.

Free tools to create it:
- **Canva** (canva.com) — search "Open Graph Image" template
- Include: Cimple Tech logo + tagline + website URL
- Export as JPG, name it `og-image.jpg`
- Upload to your `/public_html` folder on Hostinger

---

## STEP 9 — Create Your Favicon Files

Your favicon is the small icon in browser tabs.

1. Go to **favicon.io** (free)
2. Upload your logo or type "CT"
3. Download the package — it includes all favicon sizes
4. Upload all files to your `/public_html` root folder

---

## 🔄 How to Update Your Site in Future

1. Edit `index.html` on your computer
2. Go to GitHub → your repo → click `index.html` → click ✏️ edit
3. Paste updated code → **Commit changes**
4. Go to Hostinger File Manager → re-upload the file

*(Or if you set up Git on Hostinger: push to GitHub → pull in Hostinger — done in 30 seconds)*

---

## 📊 SEO Checklist — Do These Within First Week

- [ ] Google Search Console set up & sitemap submitted
- [ ] Google Business Profile created & verified
- [ ] SSL certificate active (green padlock in browser)
- [ ] Site loads in under 3 seconds (test at pagespeed.web.dev)
- [ ] All pages return correct HTTP status (test at httpstatus.io)
- [ ] og-image.jpg uploaded (test at opengraph.xyz)
- [ ] Submit to **Bing Webmaster Tools** too (bing.com/webmasters)
- [ ] Add your site link to your Instagram, Facebook & LinkedIn bios

---

## 🆘 Common Issues & Fixes

| Problem | Fix |
|---------|-----|
| Site shows "Hostinger default page" | Make sure file is named `index.html` not `cimpletech.html` |
| `.htaccess` not working | In hPanel → File Manager → make sure "Show hidden files" is on |
| SSL not working | Wait 10 mins after install; clear browser cache |
| Changes not showing | Hard refresh: `Ctrl+Shift+R` (Windows) or `Cmd+Shift+R` (Mac) |
| Google not indexing | Submit sitemap in Search Console; can take up to 7 days |

---

## 📞 Need Help?

Email: hello@cimpletech.com
Website: https://cimpletech.us

---

*Guide prepared for Cimple Tech — cimpletech.us*
