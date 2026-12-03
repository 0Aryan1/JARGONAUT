<div align="center">

<img src="public/logo.webp" alt="The Jargonaut logo" width="120" />

# The Jargonaut

**Corporate law, explained through pop culture.**

Blog articles on corporate law, fintech regulation and market dynamics, plus **HANKETSU**: landmark Indian court judgments retold as manga episodes.

[![Live site](https://img.shields.io/badge/live-thejargonaut.in-f97316?style=for-the-badge&logo=cloudflare&logoColor=white)](https://thejargonaut.in)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-2-764ABC?logo=redux&logoColor=white)
![Appwrite](https://img.shields.io/badge/Appwrite-backend-FD366E?logo=appwrite&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-hosting-F38020?logo=cloudflarepages&logoColor=white)

[Live site](https://thejargonaut.in) · [Quick start](#-quick-start) · [Deploy](#-deployment) · [Troubleshooting](#-troubleshooting)

</div>

---

## 📑 Contents

- [Features](#-features)
- [Tech stack](#-tech-stack)
- [How it works](#-how-it-works)
- [Quick start](#-quick-start)
- [Environment variables](#-environment-variables)
- [Appwrite setup](#-appwrite-setup)
- [Routes](#-routes)
- [Project structure](#-project-structure)
- [Scripts](#-scripts)
- [Deployment](#-deployment)
- [Performance notes](#-performance-notes)
- [Troubleshooting](#-troubleshooting)

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 📰 | **Blog** | Paginated article list, with full posts at `/post/:slug` |
| 🎌 | **HANKETSU** | Manga-style retellings of judgments, with a PDF reader and summary per episode (`/hanketsu?episode=N`) |
| ✍️ | **Writer dashboard** | Signed-in writers can create, edit and delete posts in a TinyMCE rich-text editor |
| 🖼️ | **Image uploads** | Images are resized to 1200px and converted to WebP in the browser before upload |
| 🔐 | **Auth** | Appwrite email/password sessions; protected routes redirect to `/login` |
| 🌌 | **WebGL hero** | Animated galaxy background, skipped on devices without a hardware GPU |

---

## 🧰 Tech stack

<details>
<summary><b>Frontend</b></summary>

- **React 19** with **React Router 7** (`createBrowserRouter`, lazy-loaded pages)
- **Redux Toolkit**: auth state (`status`, `userData`, `checked`)
- **Tailwind CSS 3** + PostCSS / Autoprefixer
- **react-hook-form**: login, signup and post forms
- **TinyMCE** (`@tinymce/tinymce-react`): rich-text editor
- **html-react-parser**: renders post HTML
- **ogl**: WebGL galaxy and circular gallery
- **react-alice-carousel**: HANKETSU carousel
- **react-icons**

</details>

<details>
<summary><b>Backend (BaaS)</b></summary>

- **Appwrite**: Account (auth), Databases (posts) and Storage (featured images)

</details>

<details>
<summary><b>Tooling and hosting</b></summary>

- **Vite 7** with manual vendor chunks, esbuild minification and `console` stripped in production
- **ESLint 9** (flat config)
- **Cloudflare Pages**: static hosting, SPA fallback and `_headers` caching

</details>

---

## 🗺️ How it works

```mermaid
flowchart LR
    U([Reader / Writer]) -->|HTTPS| CF[Cloudflare Pages<br/>thejargonaut.in]
    CF -->|static bundle| APP[React SPA]
    APP -->|Account API| AUTH[(Appwrite Auth)]
    APP -->|listDocuments / CRUD| DB[(Appwrite Database<br/>posts collection)]
    APP -->|upload / view| ST[(Appwrite Storage<br/>images bucket)]
    APP -->|editor script| TM[TinyMCE Cloud]
    APP -->|episode PDFs| GD[Google Drive preview]
```

<details>
<summary><b>Publishing a post: sequence</b></summary>

```mermaid
sequenceDiagram
    actor W as Writer
    participant F as PostForm
    participant S as Appwrite Storage
    participant D as Appwrite Database
    W->>F: Fill title, slug, content, image
    F->>F: Compress image to WebP (≤1200px)
    F->>S: createFile(bucket, image)
    S-->>F: fileId
    F->>D: createDocument({title, slug, content, featuredImage: fileId, status, userId, Author})
    D-->>F: document
    F-->>W: Redirect to /post/:slug
```

</details>

---

## 🚀 Quick start

> **Requires:** Node.js **20.19+** or **22.12+** (needed by Vite 7) and an Appwrite project (Cloud or self-hosted).

```bash
# 1. Clone
git clone https://github.com/0Aryan1/JARGONAUT.git
cd JARGONAUT

# 2. Install
npm install

# 3. Configure (see the next section)
cp .env.example .env   # or create .env by hand

# 4. Run
npm run dev            # → http://localhost:5173
```

- [ ] Node 20.19+ installed (`node -v`)
- [ ] `.env` filled in
- [ ] `localhost` added as a Web platform in Appwrite
- [ ] `npm run dev` shows the home page

---

## 🔑 Environment variables

Create a `.env` file in the project root. It is git-ignored.

```dotenv
VITE_APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
VITE_APPWRITE_PROJECT_ID=
VITE_APPWRITE_PROJECT_NAME=
VITE_APPWRITE_DATABASE_ID=
VITE_APPWRITE_COLLECTION_ID=
VITE_APPWRITE_BUCKET_ID=
VITE_TINYMCE_API_KEY=
```

| Variable | Where to find it |
|---|---|
| `VITE_APPWRITE_ENDPOINT` | Appwrite console → Project → Settings → API endpoint |
| `VITE_APPWRITE_PROJECT_ID` | Appwrite console → Project → Settings |
| `VITE_APPWRITE_PROJECT_NAME` | Your project's display name |
| `VITE_APPWRITE_DATABASE_ID` | Databases → your database → ID |
| `VITE_APPWRITE_COLLECTION_ID` | Your posts collection → ID |
| `VITE_APPWRITE_BUCKET_ID` | Storage → your images bucket → ID |
| `VITE_TINYMCE_API_KEY` | [tiny.cloud](https://www.tiny.cloud/) → Dashboard |

> [!IMPORTANT]
> `VITE_*` variables are **baked into the bundle at build time**. After changing them, rebuild and redeploy. In the Git-connected Cloudflare build, set them under **Settings → Variables and Secrets**.

---

## 🗄️ Appwrite setup

<details>
<summary><b>1. Posts collection attributes</b></summary>

| Attribute | Type | Notes |
|---|---|---|
| `title` | String | Required |
| `slug` | String | Required. Add a **key index** on it, since posts are looked up by slug |
| `content` | String (large, e.g. 100000+) | HTML from TinyMCE |
| `featuredImage` | String | Storage file ID |
| `status` | String | `active` posts are listed publicly |
| `userId` | String | Author's Appwrite user ID |
| `Author` | String | Display name (capital **A**, as used in code) |

Add an index on `status` as well: the list query filters on `status = active` and sorts by `$createdAt`.

</details>

<details>
<summary><b>2. Permissions</b></summary>

- **Collection:** Read → `Any`; Create / Update / Delete → `Users` (or a specific team)
- **Bucket:** Read → `Any`; Create / Delete → `Users`

</details>

<details>
<summary><b>3. Platforms (CORS)</b></summary>

Project → **Overview → Platforms → Add platform → Web**, and add each hostname you serve from:

- [ ] `localhost`
- [ ] `thejargonaut.in`
- [ ] `www.thejargonaut.in`
- [ ] `jargonaut-7je.pages.dev`

Do the same under **TinyMCE → Approved Domains**.

</details>

---

## 🧭 Routes

| Path | Page | Access |
|---|---|---|
| `/` | Home: hero, HANKETSU carousel, latest posts | Public |
| `/post/:slug` | Blog post | Public |
| `/hanketsu?episode=1‥5` | HANKETSU reader | Public |
| `/about` | About and team | Public |
| `/contact` | Contact | Public |
| `/login` · `/signup` | Auth | Signed-out only |
| `/add-post` | New post | 🔒 Signed-in |
| `/edit-post/:slug` | Edit post | 🔒 Signed-in |

---

## 📁 Project structure

<details>
<summary><b>Expand tree</b></summary>

```text
.
├── public/                  # Served as-is (images, video, favicons)
│   ├── _headers             # Cloudflare Pages cache headers
│   ├── llms.txt             # Site summary for LLM crawlers
│   └── robots.txt
├── src/
│   ├── appwrite/
│   │   ├── auth.js          # Account: signup / login / logout / current user
│   │   └── config.js        # Posts CRUD, image compression and upload
│   ├── components/
│   │   ├── carousel/        # HANKETSU carousels
│   │   ├── navbar/          # Navbar and logout button
│   │   ├── post-form/       # Create / edit form
│   │   ├── AuthLayout.jsx   # <Protected> route guard
│   │   ├── Galaxy.jsx       # WebGL background (ogl)
│   │   ├── RTE.jsx          # TinyMCE wrapper
│   │   └── …                # Cards, inputs, footer, gallery
│   ├── conf/conf.js         # Reads VITE_* env vars
│   ├── pages/               # Route components (lazy-loaded except Home)
│   ├── store/               # Redux store and authSlice
│   ├── App.jsx              # Layout and session check
│   └── main.jsx             # Router definition
├── index.html
├── vite.config.js           # Chunking and minification
├── tailwind.config.js
└── optimize-images.sh       # Helper for compressing public/ images
```

</details>

---

## 📜 Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the dev server with HMR on `:5173` |
| `npm run build` | Builds the production bundle into `dist/` |
| `npm run preview` | Serves `dist/` locally to test the build |
| `npm run lint` | Runs ESLint |
| `./optimize-images.sh` | Lists large images in `public/` and suggests compression commands |

---

## ☁️ Deployment

The site is hosted on **Cloudflare Pages** at **[thejargonaut.in](https://thejargonaut.in)**.

<details open>
<summary><b>Option A: Git-connected (automatic)</b></summary>

Every push to `main` builds and deploys automatically.

| Setting | Value |
|---|---|
| Build command | `npm run build` |
| Output directory | `dist` |
| Environment variables | All `VITE_*` variables from [above](#-environment-variables) |

Pull requests and other branches get their own preview URLs.

</details>

<details>
<summary><b>Option B: Manual deploy with Wrangler</b></summary>

```bash
npx wrangler login                    # one-time
npm run build                         # uses your local .env
npx wrangler pages deploy dist --project-name=jargonaut --branch=main
```

</details>

<details>
<summary><b>Custom domain</b></summary>

DNS for `thejargonaut.in` is on Cloudflare:

| Type | Name | Target | Proxy |
|---|---|---|---|
| CNAME | `@` | `jargonaut-7je.pages.dev` | Proxied |
| CNAME | `www` | `jargonaut-7je.pages.dev` | Proxied |

Both are added under **Pages → jargonaut → Custom domains**.

</details>

> [!NOTE]
> No `_redirects` file is needed. When the build has no `404.html`, Cloudflare Pages serves `index.html` for unknown paths, so React Router deep links work. `vercel.json` is only used if the site is deployed to Vercel.

---

## ⚡ Performance notes

- **Code splitting:** every page except Home is `lazy()`-loaded. React, ogl and the carousel each get their own vendor chunk.
- **Long-term caching:** `/assets/*` are content-hashed and served as `immutable` for 1 year. Public images and video are cached for 30 days (`public/_headers`).
- **Lighter list queries:** the blog list fetches only card fields (`Query.select`) and paginates.
- **GPU check:** the galaxy background is skipped on software renderers (SwiftShader, llvmpipe) to avoid jank.
- **Smaller uploads:** featured images are converted to WebP in the browser before upload.

---

## 🩺 Troubleshooting

<details>
<summary><b>Login, posts or uploads fail with a CORS error</b></summary>

The current hostname isn't registered in Appwrite. Add it under **Overview → Platforms → Web**. See [Appwrite setup](#-appwrite-setup).

</details>

<details>
<summary><b>TinyMCE says "This domain is not registered"</b></summary>

Add the domain under **Approved Domains** in your Tiny Cloud dashboard, and check that `VITE_TINYMCE_API_KEY` is set at build time.

</details>

<details>
<summary><b>Production build shows blank data while local works</b></summary>

The `VITE_*` variables were missing when the build ran. Add them in Cloudflare Pages (**Settings → Variables and Secrets**), then **retry the deployment**. Changing the variables doesn't rebuild on its own.

</details>

<details>
<summary><b>Refreshing <code>/post/…</code> returns 404</b></summary>

Make sure no `404.html` ends up in `dist/`. If one does, Pages turns off its SPA fallback.

</details>

<details>
<summary><b>Images from Appwrite don't show</b></summary>

Check that the bucket's Read permission includes `Any`. The app uses `getFileView`, which avoids the image-transformation limits on the free plan.

</details>

---

<div align="center">

Made with ☕ and case law · [thejargonaut.in](https://thejargonaut.in)

</div>
