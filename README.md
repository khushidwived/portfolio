# Khushi — Creative Portfolio

A single-file, fully interactive personal portfolio website with a built-in live editor, Firebase cloud sync, recruiter lead capture, and a glassmorphism dark UI.

---

## Table of Contents

1. [Overview](#overview)
2. [Live Preview](#live-preview)
3. [Features](#features)
4. [Tech Stack](#tech-stack)
5. [Project Structure](#project-structure)
6. [Pages & Sections](#pages--sections)
7. [Admin Panel](#admin-panel)
8. [Skill Registry](#skill-registry)
9. [Firebase Integration](#firebase-integration)
10. [Default State / Data](#default-state--data)
11. [Customization Guide](#customization-guide)
12. [How to Run](#how-to-run)
13. [Known Limitations](#known-limitations)

---

## Overview

`portfolio.html` is a zero-dependency*, self-contained personal portfolio page. Everything — HTML, CSS, and JavaScript — lives in one file. It is designed for developers and creatives who want a polished online presence with optional Firebase-powered cloud persistence and recruiter lead tracking.

> *External CDN resources (Tailwind CSS, Google Fonts, Firebase SDK) are loaded at runtime.

---

## Live Preview

Open `portfolio.html` in any modern browser — no build step, no server required for basic usage.

```
open portfolio.html
```

---

## Features

### Visitor-facing
- **Multi-page SPA** — Client-side navigation between Home, About, Projects, and Contact pages with smooth slide-up transitions.
- **Hero Section** — Large headline, bio text, and call-to-action buttons.
- **About Page** — Full bio, a three-column value proposition grid (Strategy / Development / Design), skill badges, and experience timeline.
- **Projects Gallery** — Responsive 2-column card grid with project images, titles, and descriptions.
- **Contact / Recruiter Portal** — A lead capture form (name, email, phone) that saves submissions to Firebase Firestore in real time.
- **Skill Detail Modals** — Clicking any skill badge opens a full-screen modal with category label, description, and a list of core competency tags.
- **Direct Links** — LinkedIn and GitHub links rendered on the Contact page.
- **Glassmorphism UI** — Deep dark background with frosted-glass panels, radial gradient accents, and a purple primary color theme.

### Owner / Admin-facing
- **PIN-Protected Admin Mode** — A hidden Admin button in the navigation unlocks an edit mode after a 4-digit PIN (default: `1234`).
- **Inline Content Editing** — When admin mode is active, all editable text fields (tagline, bio, project titles/descriptions, about text) become `contenteditable`, visually highlighted with a dashed purple outline.
- **Live Editor Toolbar** — A floating bottom bar appears in edit mode showing a live sync indicator, recruiter lead count, a "Manage Links" button, a "Publish Changes" button, and a logout button.
- **Settings Drawer** — A slide-in right-hand panel to update the primary email, LinkedIn URL, GitHub URL, and add new project cards.
- **Recruiter Leads Drawer** — A slide-in panel listing all captured recruiter submissions in real time from Firestore.
- **Cloud Publish** — "Publish Changes" saves the entire portfolio state object to Firebase Firestore so edits persist across sessions and devices.
- **New Lead Toast** — A notification toast slides in at the top-right whenever a new recruiter lead is captured.

---

## Tech Stack

| Technology | Version / Source | Role |
|---|---|---|
| HTML5 | — | Structure |
| CSS3 | — | Custom styles, CSS variables, animations |
| JavaScript (ES6+) | — | SPA routing, state management, Firebase logic |
| Tailwind CSS | CDN (tailwindcss.com) | Utility-first styling |
| Plus Jakarta Sans | Google Fonts CDN | Typography |
| Firebase App | 11.6.1 (gstatic CDN) | App initialization |
| Firebase Auth | 11.6.1 (gstatic CDN) | Anonymous / custom token auth |
| Firebase Firestore | 11.6.1 (gstatic CDN) | Cloud state persistence & lead storage |

---

## Project Structure

Since the entire project is a single HTML file, the logical structure is:

```
portfolio.html
│
├── <head>
│   ├── Meta tags & viewport
│   ├── Tailwind CSS CDN link
│   ├── Google Fonts (Plus Jakarta Sans)
│   ├── Firebase App, Auth, Firestore CDN scripts
│   └── <style> block
│       ├── CSS custom properties (:root variables)
│       ├── Global reset & body styles
│       ├── .glass-panel utility class
│       ├── .edit-active content editable highlight styles
│       ├── .nav-link.active styles
│       ├── Drawer slide transition (#settings-drawer, #leads-drawer)
│       ├── .page-transition / @keyframes slideUp
│       ├── .lead-card styles
│       └── .skill-badge hover styles
│
├── <body>
│   ├── Skill Info Modal (#skill-modal)
│   ├── Notification Toast (#toast)
│   ├── Admin PIN Modal (#pin-modal)
│   ├── Admin Bottom Toolbar (#admin-toolbar)
│   ├── Settings Drawer (#settings-drawer)
│   ├── Recruiter Leads Drawer (#leads-drawer)
│   ├── Navigation Bar (<nav>)
│   ├── Main Content Shell (<main id="app-shell">)
│   └── <script> block
│       ├── Constants: appId, rawConfig
│       ├── State variables: isEditMode, leads
│       ├── skillRegistry object
│       ├── state object (profile, links, projects)
│       ├── init() — Firebase init, auth, Firestore load
│       ├── syncInputs() — Sync brand name from state
│       ├── openSkillModal() / closeSkillModal()
│       ├── navigateTo(pageId) — SPA router & page renderer
│       ├── handleLeadSubmit() — Form submission to Firestore
│       ├── openPINModal() / closePINModal() / validatePIN()
│       ├── disableAdmin()
│       ├── updateState() / updateProj()
│       ├── saveToCloud()
│       ├── toggleLeads() / toggleSettings()
│       ├── updateLeadsUI()
│       └── init() call
```

---

## Pages & Sections

### Home (`navigateTo('home')`)
- Giant headline rendered from `state.profile.tagline`
- Sub-bio rendered from `state.profile.bio`
- Two CTA buttons: **View Projects** (→ Projects page) and **Who Am I?** (→ About page)
- Both text fields are `contenteditable` in admin mode

### About (`navigateTo('about')`)
- Full bio paragraph from `state.profile.aboutFull` (editable in admin mode)
- Three value pillars: **Strategy**, **Development**, **Design** (static descriptions)
- **Technical Arsenal** card: all skills from `state.profile.skills` rendered as clickable buttons that open the Skill Modal
- **Experience** card: two static entries — "Senior Web Specialist (2021–Present)" and "UI Engineer (2019–2021)"

### Projects (`navigateTo('projects')`)
- Grid of project cards generated from `state.projects` array
- Each card shows: project image (aspect-video ratio), title, and description
- Title and description are `contenteditable` in admin mode
- A **Remove** button appears over each card in admin mode to call `deleteProject(id)`

### Contact (`navigateTo('contact')`)
- **Recruiter Portal form** — collects name, business email, and phone; saves to Firestore on submit
- **Success message** shown after form submission
- **Direct Links** section — LinkedIn and GitHub links from `state.links`

---

## Admin Panel

### Accessing Admin Mode
1. Click the **Admin** button in the top-right of the navigation bar.
2. Enter the PIN in the modal prompt.
3. Default PIN: **`1234`**

### Changing the PIN
The PIN is hardcoded in the `validatePIN()` function:
```javascript
if (document.getElementById('pin-field').value === '1234') { ... }
```
Change `'1234'` to any 4-character string of your choice.

### Admin Toolbar (visible after login)
| Button | Action |
|---|---|
| **Recruiter Leads** | Toggles the leads drawer, shows unread count badge |
| **Manage Links** | Toggles the settings drawer |
| **Publish Changes** | Calls `saveToCloud()` to write `state` to Firestore |
| **Log Out** | Exits admin mode, refreshes to Home |

### Settings Drawer
- **Primary Email** — Updates `state.profile.email`
- **LinkedIn URL** — Updates `state.links.linkedin`
- **GitHub URL** — Updates `state.links.github`
- **+ Add New Project Card** — Calls `addProject()` to push a new entry to `state.projects`

---

## Skill Registry

The `skillRegistry` object maps each skill name to a structured info object:

```javascript
const skillRegistry = {
    'JavaScript': {
        category: 'Language',
        desc: '...',
        tags: ['ES6', 'Functional Programming', 'Webpack', 'Async/Await']
    },
    // ...
};
```

### Default Skills

| Skill | Category | Core Competency Tags |
|---|---|---|
| JavaScript | Language | ES6, Functional Programming, Webpack, Async/Await |
| React | Framework | Hooks, Context API, Redux, Next.js |
| Node.js | Backend | Express, Streams, JWT, Clustering |
| Tailwind CSS | Styling | Utility-First, Responsive, Custom Themes, JIT |
| Firebase | Infrastructure | Firestore, Auth, Cloud Functions, Hosting |
| TypeScript | Language | Interfaces, Generics, Type Safety, Enums |
| SQL | Database | PostgreSQL, MySQL, Joins, Normalization |
| UI/UX Design | Creative | Figma, Prototyping, Accessibility, Interaction |

To add a new skill, add it to both the `skillRegistry` object and the `state.profile.skills` array.

---

## Firebase Integration

Firebase is **optional**. The portfolio works fully offline without it; edits just won't persist between page refreshes.

### Collections & Documents Used

```
artifacts/
  └── {appId}/
        └── public/
              └── data/
                    └── v1/
                          ├── state          ← Portfolio state document (saved by "Publish Changes")
                          └── leads/         ← Subcollection of recruiter lead documents
```

### Authentication
- If `__initial_auth_token` is defined (injected by a hosting platform), signs in with a custom token.
- Otherwise, signs in **anonymously**.

### Enabling Firebase
Replace the `rawConfig` variable or inject `__firebase_config` with your Firebase project config JSON:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    // ...
};
```

The `appId` defaults to `'khushi-local-portfolio'` unless `__app_id` is defined.

---

## Default State / Data

```javascript
let state = {
    profile: {
        name: 'Khushi',
        tagline: 'Full-Stack Developer & UI Enthusiast',
        bio: 'Creating robust, scalable applications with clean interfaces and optimized performance.',
        email: 'khushi@portfolio.dev',
        aboutFull: 'I am a passionate developer who believes that every line of code should serve a purpose...',
        skills: ['JavaScript', 'React', 'Node.js', 'Tailwind CSS', 'Firebase', 'TypeScript', 'SQL', 'UI/UX Design']
    },
    links: {
        linkedin: 'https://linkedin.com/in/khushi',
        github: 'https://github.com/khushi'
    },
    projects: [
        { id: 1, title: 'Quantum CRM', desc: 'Real-time dashboard built with React.', image: '...' },
        { id: 2, title: 'Lumina Shop', desc: 'Modern e-commerce architecture.', image: '...' }
    ]
};
```

This state is loaded from Firestore on init (if Firebase is configured), overwriting the defaults above.

---

## Customization Guide

### 1. Change the Name
Update `state.profile.name` (displayed in the nav brand) and the `<title>` tag in `<head>`.

### 2. Update Social Links
Either edit `state.links.linkedin` / `state.links.github` directly in the script, or use the **Manage Links** drawer in admin mode and click **Publish Changes**.

### 3. Add / Remove Skills
- Add the skill name to `state.profile.skills` array.
- Add a corresponding entry in the `skillRegistry` object with `category`, `desc`, and `tags`.

### 4. Add Projects
Use the **+ Add New Project Card** button in the Settings Drawer while in admin mode, or add entries directly to `state.projects`.

### 5. Change Colors
Modify the CSS custom properties in `:root`:
```css
:root {
    --primary: #a855f7;   /* Purple accent */
    --bg: #030014;        /* Deep dark background */
    --glass: rgba(15, 15, 35, 0.7); /* Frosted panel fill */
}
```

### 6. Change Admin PIN
In `validatePIN()`:
```javascript
if (document.getElementById('pin-field').value === '1234') { // ← change this
```

---

## How to Run

### Without Firebase (local only)
Just open the file in a browser:
```bash
open portfolio.html
# or
start portfolio.html   # Windows
```

### With a Local Dev Server (recommended for consistent behavior)
```bash
# Using Python
python3 -m http.server 8080

# Using Node.js / npx
npx serve .
```
Then navigate to `http://localhost:8080/portfolio.html`.

### With Firebase
1. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com).
2. Enable **Firestore Database** and **Authentication** (Anonymous sign-in).
3. Copy your Firebase config object.
4. Replace the `rawConfig` parsing logic or inject `__firebase_config` with your config JSON string.
5. Deploy `portfolio.html` to **Firebase Hosting** or any static host.

---

## Known Limitations

- **Single HTML file** — all logic is in one file, which is great for portability but harder to maintain at scale.
- **PIN stored in plaintext** — the admin PIN is visible in the page source. Do not use this as a security mechanism for sensitive data.
- **No image upload** — project images are URLs (Unsplash by default). There is no built-in file upload mechanism.
- **`addProject()` and `deleteProject()` stubs** — these functions are referenced in the UI but their full implementation may need to be verified/completed.
- **`updateLeadsUI()` stub** — the leads drawer UI update logic (`/* Update logic */`) is a placeholder and needs implementation to render leads from the `leads` array.
- **Firebase rules** — the Firestore collection is under `public/data`, meaning anyone with the collection path can read/write without auth rules. Tighten Firestore security rules before production use.

---

## License

This project is a personal portfolio template. Customize freely for personal use.
