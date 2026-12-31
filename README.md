# NIFES FUTMinna Website

Official website for **NIFES FUTMinna** (Nigerian Fellowship of Evangelical Students, Federal University of Technology, Minna) — *Faith, Fellowship, Future*.

A static, multi-page web application built for students across both **Gidan Kwano (GK)** and **Bosso** campuses to discover weekly services, upcoming events, devotionals, media, executive leadership, and ways to connect with the fellowship.

## Pages & Features

- **Home (`index.html`)** — Core values (Word-Centered, Community-Focused, Mission-Minded), weekly rhythm, and quick onboarding links.
- **About (`about.html`)** — Mission, vision, history, and fellowship identity.
- **First Time Here? (`new-here.html`)** — Welcome guide for new students and visitors.
- **Executives (`executives.html`)** — Campus executive committee directory for GK and Bosso campuses.
- **Events (`events.html`)** — Weekly fellowship schedule and special programs (synced with `site-data.js` and optional Firebase Realtime Database).
- **Devotionals (`devotionals.html`)** — Spiritual study resources and daily/weekly devotionals.
- **Prayer (`prayer.html`)** — Prayer focus and prayer request submission.
- **Media (`media.html`)** — Sermons and audio/video resources linked to YouTube, Spotify, and Audiomack.
- **Gallery (`gallery.html`, `gallery-life2026.html`)** — Photo highlights from fellowship events including LIFE 2026.
- **Join Us (`join.html`)** — Connect form powered by Formspree and WhatsApp community invite.
- **Contact (`contact.html`)** — Fellowship contact details, leader contacts, and social channels.
- **Admin Dashboard (`admin.html`)** — Authenticated content management interface backed by Firebase Authentication and Realtime Database.
- **Supporting Pages** — Privacy Policy (`privacy.html`) and custom `404.html`.

## Tech Stack

- **Frontend:** HTML5, CSS3 (`Style.css`), Vanilla JavaScript (`site-data.js`, `site-links.js`, `animations.js`)
- **Icons:** Font Awesome 6
- **Backend Services (Optional):** Firebase Authentication & Realtime Database (`config.js`), Formspree (forms)
- **Hosting:** Vercel (`vercel.json` with `cleanUrls: true`)

## Project Structure

```text
├── index.html              # Landing page
├── about.html              # About NIFES FUTMinna
├── new-here.html           # Newcomer guide
├── executives.html         # Leadership directory
├── events.html             # Weekly meetings & upcoming events
├── devotionals.html        # Devotional resources
├── prayer.html             # Prayer requests
├── media.html              # Sermons & media channels
├── gallery.html            # Main photo gallery
├── gallery-life2026.html   # LIFE 2026 event gallery
├── join.html               # Membership / connect form
├── contact.html            # Contact information
├── admin.html              # Firebase-powered admin dashboard
├── privacy.html            # Privacy policy
├── 404.html                # Custom 404 error page
├── Style.css               # Global stylesheet
├── site-data.js            # Central site data (links, schedules, content)
├── site-links.js           # Dynamic link wiring across pages
├── animations.js           # UI interactions, navigation & scroll animations
├── config.js               # Firebase configuration
├── images/                 # Gallery and site imagery
├── vercel.json             # Vercel clean URLs configuration
├── serve.json              # Local dev server configuration
└── SETUP.md                # Step-by-step Firebase, Formspree & links setup guide
```

## Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/debugAyo/NIFES-Website.git
   cd NIFES-Website
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the local server:**
   ```bash
   npm start
   ```
   This runs [`serve`](https://www.npmjs.com/package/serve) with clean URLs enabled (`serve.json`). Open the local URL shown in your terminal to preview the site.

## Configuration

- **Content & Links:** Update `site-data.js` to change social links, WhatsApp group URLs, contact info, and weekly service schedules in one place.
- **Firebase & Forms:** See [`SETUP.md`](./SETUP.md) for instructions on configuring Formspree (`join.html`), Firebase Realtime Database, and Firebase Authentication (`config.js` / `admin.html`).

## Deployment

The site is configured for zero-build static deployment on **Vercel**:

1. Import the GitHub repository into Vercel.
2. Leave the build command empty and set the output directory to `.` (default for static sites).
3. `vercel.json` automatically enables clean URLs (e.g., `/about` instead of `/about.html`).
