# Agent Playbook: Programmatic Site Generation with Gutenberg, Tailwind CSS, and the REST API

**Objective:** To migrate a complete, multi-page Node.js HTML site into WordPress, using a hybrid design system where Tailwind CSS provides the utility-class framework and `theme.json` governs the core design tokens and block editor settings. The source Node.js site is the authoritative reference for content, design tokens, layout structure, and visual output. The entire WordPress site is assembled programmatically via the WordPress REST API. A pixel-perfect visual regression suite validates every migrated page against the original before the build is considered complete.

**Core Philosophy:** This strategy uses a three-pronged approach. First, the Node.js source site is analyzed to extract design tokens, page inventory, navigation structure, and media assets — nothing is manually specified if it can be derived from the source. Second, `theme.json` is generated from those extracted tokens as the single source of truth for the WordPress block editor. Third, a Tailwind CSS build process consumes those same tokens to produce a utility-class library for granular block markup styling. A final visual regression pass with Playwright ensures the WordPress output is pixel-perfect against the original Node.js site.

---

## Prerequisites & Environment

Before the agent begins any file creation or API calls, it must collect two inputs from the user, derive all other variables from them, generate credentials, and persist everything to a config file. **The agent must not proceed past this section until all variables are confirmed.**

---

### Step 0: Prompt the User

The agent is running from within the Node.js project directory and has direct read access to all HTML, CSS, asset, and configuration files. It reads the current directory to derive nearly everything automatically.

The agent asks the user for exactly **two** pieces of information:

> "I can see the Node.js project files in the current directory. Before I start the migration I just need two things:
>
> 1. **WordPress site URL** — the local URL of your WordPress install, with no trailing slash.
>    Example: `http://dwfs.local`
>
> 2. **WordPress file system path** — the absolute path to the folder containing `wp-config.php`.
>    Example: `/Users/ericjones/Local Sites/dwfs/app/public`
>
> I'll read your project files to extract page structure, design tokens, and assets automatically."

The agent waits for both values, then derives everything else.

---

### Step 0.1: Derive and Generate All Variables

Once the user provides `WP_BASE_URL` and `FILE_PATH`, the agent derives or generates the remaining variables automatically — the user is never asked for these.

| Variable | Source | Example value |
|---|---|---|
| `WP_BASE_URL` | **User input** | `http://dwfs.local` |
| `FILE_PATH` | **User input** | `/Users/ericjones/Local Sites/dwfs/app/public` |
| `NODEJS_SITE_PATH` | Derived: current working directory (`pwd`) | `/Users/ericjones/Projects/my-html-site` |
| `NODEJS_START_CMD` | Detected: from `package.json` scripts (see below) | `npm run dev` |
| `NODEJS_BASE_URL` | Detected: from `server.js` or `package.json` (see below) | `http://localhost:3000` |
| `API_BASE` | Derived: `WP_BASE_URL + /wp-json` | `http://dwfs.local/wp-json` |
| `THEME_DIR` | Derived: `FILE_PATH + /wp-content/themes/di-theme` | `/Users/ericjones/.../themes/di-theme` |
| `SCREENSHOTS_DIR` | Derived: `NODEJS_SITE_PATH + /.di-agent/screenshots` | `/Users/ericjones/Projects/my-html-site/.di-agent/screenshots` |
| `WP_USERNAME` | Generated via WP-CLI (see below) | `admin` |
| `APP_PASSWORD` | Generated via WP-CLI (see below) | `xxxx xxxx xxxx xxxx xxxx xxxx` |

**Auto-detect `NODEJS_START_CMD` and `NODEJS_BASE_URL` from project files:**

```bash
NODEJS_SITE_PATH=$(pwd)

# Detect start command from package.json (prefer "dev", fall back to "start")
if cat package.json | python3 -c "import sys,json; s=json.load(sys.stdin).get('scripts',{}); print(s.get('dev') or s.get('start') or '')" | grep -q .; then
  NODEJS_START_CMD=$(cat package.json | python3 -c "import sys,json; s=json.load(sys.stdin).get('scripts',{}); print('npm run dev' if 'dev' in s else 'npm start')")
else
  NODEJS_START_CMD="npm start"  # fallback
fi

# Detect port from server.js, app.js, or index.js — look for listen() or PORT
DETECTED_PORT=$(grep -rh "listen\|PORT" server.js app.js index.js 2>/dev/null   | grep -oE '[0-9]{4}' | head -1)
NODEJS_PORT=${DETECTED_PORT:-3000}
NODEJS_BASE_URL="http://localhost:${NODEJS_PORT}"

echo "Detected start command : ${NODEJS_START_CMD}"
echo "Detected local URL     : ${NODEJS_BASE_URL}"
```

> If auto-detection produces an empty or unexpected result, the agent asks the user to confirm the start command and port before continuing. This is the only circumstance where the agent asks for more than the initial two inputs.

**Generate `WP_USERNAME` and `APP_PASSWORD` via WP-CLI:**

```bash
# Get the username of user ID 1 (the first admin)
WP_USERNAME=$(wp user get 1 --field=user_login --path="${FILE_PATH}")

# Generate an Application Password for that user
APP_PASSWORD=$(wp user application-password create 1 "Agent Access" \
  --porcelain \
  --path="${FILE_PATH}")

echo "Username: ${WP_USERNAME}"
echo "App Password: ${APP_PASSWORD}"
```

> **Local by Flywheel note:** WP-CLI must be run with the correct PHP binary. Local provides a bundled CLI. If the above fails, prefix with Local's shell: open the site in Local → click "Open Site Shell", then run the commands there.

> **HTTP (non-HTTPS) local sites:** Application Passwords require HTTPS by default. For local installs, the agent must first patch `wp-config.php` or add a one-line mu-plugin to enable them:
> ```bash
> # Add a must-use plugin to allow Application Passwords over HTTP
> echo "<?php add_filter('wp_is_application_passwords_available', '__return_true');" \
>   > "${FILE_PATH}/wp-content/mu-plugins/enable-app-passwords.php"
> ```

---

### Step 0.2: Save Variables to a Config File

Immediately after generating all variables, the agent writes them to a `.env` file at the project root (one level above `FILE_PATH`, or in the agent's working directory). This file is the single source of truth for all subsequent steps and allows the agent to resume a partially completed run without re-prompting the user.

**Config file location:** `{agent_working_directory}/.di-agent.env`

```bash
# Written by the agent — do not edit manually
cat > .di-agent.env <<EOF
# Node.js source site (agent reads files from current directory)
NODEJS_SITE_PATH=$(pwd)
NODEJS_START_CMD=${NODEJS_START_CMD}
NODEJS_BASE_URL=${NODEJS_BASE_URL}
SCREENSHOTS_DIR=$(pwd)/.di-agent/screenshots

# WordPress target site
WP_BASE_URL=${WP_BASE_URL}
FILE_PATH=${FILE_PATH}
API_BASE=${WP_BASE_URL}/wp-json
THEME_DIR=${FILE_PATH}/wp-content/themes/di-theme
WP_USERNAME=${WP_USERNAME}
APP_PASSWORD=${APP_PASSWORD}
EOF

echo "Config saved to .di-agent.env"
```

**On every subsequent run**, the agent checks for `.di-agent.env` before prompting the user:

```bash
if [ -f .di-agent.env ]; then
  source .di-agent.env
  echo "Loaded existing config from .di-agent.env"
  echo "  Node.js project : $(pwd)"
  echo "  WordPress URL   : ${WP_BASE_URL}"
  echo "  WordPress path  : ${FILE_PATH}"
  # Ask user: "Resume with these settings, or start fresh?"
else
  # Prompt user for WP_BASE_URL and FILE_PATH (Step 0)
fi
```

> **Security note:** `.di-agent.env` contains credentials. The agent must add it to `.gitignore` if the working directory is a git repository, and must never print `APP_PASSWORD` in full to the chat interface after initial confirmation.

---

### Step 0.3: Verify Everything Works

Before proceeding to Phase 1, the agent runs two checks to confirm the variables are valid:

```bash
# Check 1: WP-CLI can reach the install
wp core version --path="${FILE_PATH}"
# Expected: 6.x.x

# Check 2: REST API responds and credentials are valid
curl -s -o /dev/null -w "%{http_code}" \
  "${API_BASE}/wp/v2/users/me" \
  -u "${WP_USERNAME}:${APP_PASSWORD}"
# Expected: 200
# If 401: credentials are wrong
# If 404: pretty permalinks are not enabled (fix: wp rewrite flush --path="${FILE_PATH}")
```

If Check 2 returns `404`, the agent runs:
```bash
wp rewrite flush --path="${FILE_PATH}"
# Then retry Check 2
```

**The agent must not proceed to Phase 1 until both checks return the expected values.**

---

### Required Software Versions

| Dependency | Minimum Version | Notes |
|---|---|---|
| WordPress | 6.4+ | Required for `theme.json` v3 and Navigation CPT stability |
| PHP | 8.1+ | Required by modern WP |
| Node.js | 18 LTS+ | Required for Tailwind CLI and PostCSS |
| npm | 9+ | Included with Node.js 18+ |
| WP-CLI | 2.8+ | Required for Step 0 credential generation |
| Playwright | 1.44+ | Required for Phase 4 visual regression only (not Phase 0) |
| pixelmatch | 5.3+ | Required for Phase 4 pixel comparison |

---

### Standard Request Format

All REST API calls throughout this playbook use the following format. Variables are loaded from `.di-agent.env`.

**Headers (every request):**
```
Authorization: Basic base64(WP_USERNAME:APP_PASSWORD)
Content-Type: application/json
Accept: application/json
```

**Reusable helper (JavaScript/fetch):**
```javascript
// Load from environment or .di-agent.env equivalent
const { API_BASE, WP_USERNAME, APP_PASSWORD } = config;
const credentials = btoa(`${WP_USERNAME}:${APP_PASSWORD}`);

async function wpPost(endpoint, body) {
  const res = await fetch(`${API_BASE}${endpoint}`, {
    method: "POST",
    headers: {
      "Authorization": `Basic ${credentials}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify(body),
  });
  if (!res.ok) {
    const err = await res.json();
    throw new Error(`WP API Error ${res.status}: ${err.message} (code: ${err.code})`);
  }
  return res.json();
}

async function wpGet(endpoint) {
  const res = await fetch(`${API_BASE}${endpoint}`, {
    headers: { "Authorization": `Basic ${credentials}` },
  });
  return res.ok ? res.json() : null;
}
```

**Reusable helper (curl/bash):**
```bash
function wp_post() {
  local endpoint="$1"
  local body="$2"
  curl -s -X POST "${API_BASE}${endpoint}" \
    -u "${WP_USERNAME}:${APP_PASSWORD}" \
    -H "Content-Type: application/json" \
    -d "${body}"
}
```

---

### Response ID Extraction

Every successful `POST` to a `/wp/v2/*` endpoint returns the created object as JSON. The agent **must capture and store the `id` field** from each response immediately and append it to `.di-agent.env` for resumability.

```javascript
const homePage = await wpPost("/wp/v2/pages", { title: "Home", status: "publish", content: "..." });
const HOME_PAGE_ID = homePage.id;

if (!HOME_PAGE_ID) throw new Error("Failed to get Home page ID from API response.");

// Append to config file so the run can be resumed if interrupted
fs.appendFileSync(".di-agent.env", `\nHOME_PAGE_ID=${HOME_PAGE_ID}`);
```

### Idempotency Strategy

Running the agent twice must not create duplicate content. Before creating any resource, the agent should check if it already exists:

```javascript
// Check for existing page by slug before creating
async function wpGet(endpoint) {
  const res = await fetch(`${API_BASE}${endpoint}`, {
    headers: { "Authorization": `Basic ${credentials}` },
  });
  return res.ok ? res.json() : null;
}

const existing = await wpGet("/wp/v2/pages?slug=home&status=publish");
if (existing && existing.length > 0) {
  HOME_PAGE_ID = existing[0].id; // Reuse existing
} else {
  const page = await wpPost("/wp/v2/pages", { title: "Home", slug: "home", ... });
  HOME_PAGE_ID = page.id;
}
```

---

## Phase 0: Source Site Analysis

The agent reads all project files directly from the current directory. No dev server is started during this phase. The default and expected case is a **static HTML site** — a folder of `.html`, `.css`, and image files with no build step and no routing framework. The agent treats this as the default and only falls back to server-file parsing if a `server.js` or `app.js` is present.

---

### 0.1. Detect Site Type

```bash
# Check for static vs. server-based project
if [ -f server.js ] || [ -f app.js ]; then
  echo "TYPE: Server-based (Express or similar)"
else
  echo "TYPE: Static HTML site (default)"
fi

# Print full project tree for agent review
find . -not -path "*/node_modules/*" -not -path "*/.git/*"        -not -path "*/.di-agent/*" -maxdepth 4 | sort
```

**If the project is static (no `server.js`/`app.js`), proceed with 0.2 below.**
If a server file is present, see Appendix C for server-based routing extraction.

---

### 0.2. Build the Page Inventory from HTML Filenames

For static sites, the URL route maps directly from the filename:

| File | Route | Slug |
|---|---|---|
| `index.html` | `/` | `home` |
| `about.html` | `/about` | `about` |
| `services.html` | `/services` | `services` |
| `our-work.html` | `/our-work` | `our-work` |

```bash
# Find all HTML files (exclude node_modules, partials, and template fragments)
find . -name "*.html"   -not -path "*/node_modules/*"   -not -path "*/.di-agent/*"   | sort
```

The agent reads this list and builds `.di-agent/page-inventory.json` using the filename-to-route rule above. No parsing of any server or config file is required.

**Example output for a typical static project:**
```json
[
  { "route": "/",         "slug": "home",     "htmlFile": "./index.html"    },
  { "route": "/about",    "slug": "about",    "htmlFile": "./about.html"    },
  { "route": "/services", "slug": "services", "htmlFile": "./services.html" },
  { "route": "/contact",  "slug": "contact",  "htmlFile": "./contact.html"  }
]
```

> **Nested files:** If HTML files are in a subdirectory (e.g., `pages/about.html`), the route is derived from the path relative to the project root, stripping the directory prefix if it is a generic container name (`pages/`, `src/`, `views/`, `public/`). For example, `pages/about.html` → `/about`.

---

### 0.3. Read Each HTML File

For each file in the inventory, the agent reads it and extracts four things:

```bash
# Read each HTML file — agent does this for every entry in page-inventory.json
cat ./index.html
cat ./about.html
# ...etc
```

From each file the agent extracts:

| What | Where to find it | Used for |
|---|---|---|
| Page title | `<title>` tag | WordPress page `title` field |
| Body content | Contents of `<main>`, `<article>`, or largest content `<div>` | WordPress page `content` field (converted to blocks) |
| Navigation links | `<nav> a` tags — label + href | Building the `wp:navigation` post |
| Image src paths | All `<img src="...">` attributes | Media upload list |
| Linked stylesheets | `<link rel="stylesheet" href="...">` | CSS files to read in 0.4 |

The agent updates `.di-agent/page-inventory.json` with the extracted data:
```json
[
  {
    "route": "/",
    "slug": "home",
    "htmlFile": "./index.html",
    "title": "Home | My Site",
    "bodyHtml": "<section class="hero">...</section><section class="features">...</section>",
    "navLinks": [
      { "label": "Home",    "href": "/"        },
      { "label": "About",   "href": "/about"   },
      { "label": "Services","href": "/services" },
      { "label": "Contact", "href": "/contact"  }
    ],
    "images": ["assets/logo.png", "assets/hero.jpg", "assets/team.jpg"]
  }
]
```

> **Agent rule:** Navigation links are taken from the first page that contains a `<nav>` element. The agent uses the same nav structure for all pages — it does not re-extract nav from each page unless the structure differs between pages.

---

### 0.4. Extract Design Tokens from CSS

The agent reads the CSS files identified by the `<link>` tags in the HTML. For a static site this is typically one or two files.

```bash
# Read each linked stylesheet directly
cat ./style.css 2>/dev/null
cat ./assets/css/style.css 2>/dev/null
cat ./css/main.css 2>/dev/null

# Also check for a Tailwind config if the project uses one
cat tailwind.config.js 2>/dev/null

# Extract all CSS custom properties (design tokens)
grep -h "\-\-[a-zA-Z0-9-]*:" ./style.css ./css/*.css ./assets/css/*.css 2>/dev/null   | grep -v "var(--" | sort -u
```

The agent reads these outputs and builds `.di-agent/extracted-tokens.json`. For a static HTML site, tokens are most commonly found as CSS custom properties on `:root`:

```css
/* Example of what the agent looks for */
:root {
  --color-primary:   #0D2847;
  --color-secondary: #44B272;
  --font-sans:       "Inter", sans-serif;
  --spacing-sm:      1rem;
  --spacing-md:      2rem;
  --spacing-lg:      4rem;
}
```

**If no custom properties exist** (older static sites often use raw hex values inline), the agent scans for repeated color values across the CSS, identifies the 2–4 most frequent non-black/white hex values as the color palette, and flags them for user confirmation before writing to `extracted-tokens.json`.

---

### 0.5. Detect Start Command and Port

For Phase 4 visual regression, the source site needs to run locally. The agent detects this now so it is ready later.

```bash
# Check package.json scripts
cat package.json 2>/dev/null | python3 -c "
import sys, json
try:
    pkg = json.load(sys.stdin)
    scripts = pkg.get('scripts', {})
    print('Scripts found:', list(scripts.keys()))
    print('dev  :', scripts.get('dev',   'not set'))
    print('start:', scripts.get('start', 'not set'))
except: print('No package.json or invalid JSON')
"
```

**Common static site servers and their default ports:**

| Tool | Start command | Default port |
|---|---|---|
| `serve` (npm) | `npx serve .` | 3000 |
| `http-server` | `npx http-server` | 8080 |
| `vite` | `npm run dev` | 5173 |
| `browser-sync` | `npm start` | 3000 |
| Python (fallback) | `python3 -m http.server 3000` | 3000 |

If no `package.json` exists or no scripts are defined, the agent defaults to:
```bash
NODEJS_START_CMD="npx serve ."
NODEJS_BASE_URL="http://localhost:3000"
```

---

### 0.6. Catalog and Stage Media Assets

```bash
# Find all image files
find . -type f \( -name "*.png" -o -name "*.jpg" -o -name "*.jpeg"   -o -name "*.webp" -o -name "*.svg" -o -name "*.gif" \)   -not -path "*/node_modules/*" -not -path "*/.di-agent/*"   | sort

# Stage them for Phase 2 upload
mkdir -p .di-agent/media
find . -type f \( -name "*.png" -o -name "*.jpg" -o -name "*.jpeg"   -o -name "*.webp" -o -name "*.svg" -o -name "*.gif" \)   -not -path "*/node_modules/*" -not -path "*/.di-agent/*"   -exec cp {} .di-agent/media/ \;

echo "Staged: $(ls .di-agent/media/ | wc -l) files"
```

---

### 0.7. Detect Recurring Components (Block Pattern Candidates)

The agent scans all HTML files for repeated structural sections — markup that appears across two or more pages in the same or similar form. These become **block patterns**: reusable, editor-insertable components registered with the theme.

```bash
# The agent reads each HTML file and looks for structural repetition.
# Common signals to look for:
#   - The same class name appears on a <section> or <div> in multiple files
#   - A recognizable section type (hero, card grid, CTA, testimonials) appears more than once
#   - A component is clearly self-contained (its own heading + content + optional CTA)

# List all class names used on top-level sections across all HTML files
grep -h 'class="' *.html 2>/dev/null | grep -oP 'class="[^"]*"' | sort | uniq -c | sort -rn | head -30
```

The agent reads this output and identifies candidates. Common pattern types to recognize:

| Section type | HTML signal | Pattern slug |
|---|---|---|
| Hero / banner | First `<section>` on home page, large heading + CTA button | `di-theme/hero` |
| Card grid | `<section>` containing 3+ similar `<div>` siblings with heading + text | `di-theme/card-grid` |
| Call to action | `<section>` with a single heading, short text, and a `<a>` styled as button | `di-theme/cta-banner` |
| Testimonials | `<section>` containing blockquote elements or repeated person + quote pairs | `di-theme/testimonials` |
| Two-column feature | `<section>` with image on one side, text on the other | `di-theme/feature-split` |
| Logo / client bar | `<section>` containing a row of `<img>` elements | `di-theme/logo-bar` |

For each candidate the agent:
1. Reads the original HTML for that section from the source file
2. Converts it to Gutenberg block markup (see Appendix A for conversion reference)
3. Saves it as a pattern file in `patterns/` (created in Phase 1)
4. Adds the pattern slug to `.di-agent/patterns.json` for use in Phase 2

**`.di-agent/patterns.json`** — written by the agent:
```json
[
  {
    "slug":        "di-theme/hero",
    "title":       "Hero Banner",
    "description": "Full-width hero section with heading, subtext, and CTA button",
    "categories":  ["featured"],
    "sourceFile":  "./index.html",
    "sourceSection": "<section class="hero">...</section>"
  },
  {
    "slug":        "di-theme/card-grid",
    "title":       "Card Grid",
    "description": "Three-column grid of feature cards",
    "categories":  ["columns"],
    "sourceFile":  "./services.html",
    "sourceSection": "<section class="cards">...</section>"
  }
]
```

> **Minimum bar:** If no clear repeating sections exist, the agent still creates a pattern for the home page hero (if one exists) and any CTA section. Even a site with unique page layouts benefits from having its most visually distinctive sections registered as patterns for future editorial use.

---

### 0.7. Confirm the Extraction Manifest

The agent prints a structured summary and waits for user confirmation before proceeding to Phase 1.

```
✅ Static site analysis complete. Here is what I found:

Site type     : Static HTML (no server.js detected)

Pages (4):
  /           → ./index.html      "Home | My Site"
  /about      → ./about.html      "About Us"
  /services   → ./services.html   "Our Services"
  /contact    → ./contact.html    "Contact Us"

Design tokens (from :root CSS custom properties):
  Colors   : --color-primary (#0D2847), --color-secondary (#44B272)
  Fonts    : --font-sans ("Inter", sans-serif)
  Spacing  : --spacing-sm (1rem), --spacing-md (2rem), --spacing-lg (4rem)

Block patterns detected (2):
  di-theme/hero       → Hero Banner        (from ./index.html .hero section)
  di-theme/card-grid  → Card Grid          (from ./services.html .cards section)

Media assets : 12 files staged in .di-agent/media/

Phase 4 server : npx serve . → http://localhost:3000

Does this look correct? Reply "yes" to continue to Phase 1, or describe any corrections.
```

**The agent does not proceed until the user confirms.**

> **Scripts generated by the agent:** The following scripts are created and run during the build. All are written to the project root or `.di-agent/` and are safe to re-run (idempotent).
>
> | Script | When run | Output |
> |---|---|---|
> | `generate-theme-files.js` | Phase 1 start | `di-theme/theme.json`, `di-theme/tailwind.config.js` |
> | `.di-agent/convert-html-to-blocks.js` | Phase 2, before page POST | `.di-agent/page-blocks.json` |
> | `.di-agent/crawl.js` | Phase 4 only | Screenshots (not needed for Phase 0) |
> | `.di-agent/visual-regression.js` | Phase 4 | Diff PNGs, `report.json` |
> | `.di-agent/generate-report.js` | Phase 4 | `index.html` report |

---

## Phase 1: Generating the `di-theme` with a Tailwind CSS Pipeline

### 1.1. Create the Theme File Structure

```
/di-theme/
|-- assets/
|   |-- css/
|       |-- tailwind.css        # Tailwind input file
|-- build/                      # Compiled CSS output (git-ignored)
|-- templates/
|   |-- index.html              # Required: fallback for any unmatched content
|   |-- front-page.html         # FSE: homepage layout (used when page_on_front is set)
|   |-- page.html               # FSE: all standard inner pages
|-- parts/
|   |-- header.html             # Template part: site header
|   |-- footer.html             # Template part: site footer
|-- patterns/                   # Block patterns — reusable editor components
|   |-- hero.php                # Pattern: hero/banner section
|   |-- card-grid.php           # Pattern: card grid (generated from recurring sections)
|   |-- cta-banner.php          # Pattern: call-to-action (generated if detected)
|   |-- [slug].php              # One file per pattern detected in Phase 0
|-- style.css                   # Theme metadata (not a stylesheet)
|-- theme.json                  # Design tokens and block editor settings
|-- functions.php               # Style enqueueing, editor integration, pattern registration
|-- package.json                # Node.js build dependencies
|-- tailwind.config.js          # Tailwind configuration (reads theme.json)
|-- postcss.config.js           # PostCSS plugin configuration
|-- screenshot.png              # 1200×900px theme preview image
|-- .gitignore                  # Excludes node_modules and build/
```

> **`patterns/` directory:** WordPress 6.0+ auto-registers any `.php` file in a theme's `patterns/` directory as a block pattern. No `functions.php` registration code is required for the files themselves — only the category declarations need PHP.

**`.gitignore`** (create this to prevent bloat in the zip):
```
node_modules/
build/
*.log
```

> **`screenshot.png`:** Generate a 1200×900px placeholder PNG. This is required for the WP theme browser to display the theme correctly. The agent can create a simple solid-color PNG programmatically using the `canvas` API or a Node.js image library (e.g., `sharp`) if no image is supplied.

---

### 1.2. Tailwind Version Decision

> ⚠️ **Critical:** The package.json in the original draft mixes Tailwind **v4 alpha** with a **v3-style** `tailwind.config.js`. These are incompatible. Choose one path:

| | **Tailwind v3 (Recommended for production)** | **Tailwind v4** |
|---|---|---|
| Config | `tailwind.config.js` (JS file) | CSS `@theme {}` block only — no JS config |
| Stability | Stable (3.4.x) | Breaking changes expected |
| `theme.json` bridge | Via `tailwind.config.js` reads `theme.json` | Must map tokens manually in CSS |

**This playbook uses Tailwind v3.4.x (stable).** Switch to v4 only when it reaches a stable release.

---

### 1.3. Configure the Build Pipeline

**`package.json`:**
```json
{
  "name": "di-theme",
  "version": "1.0.0",
  "description": "A theme by Data Imagery AI system.",
  "scripts": {
    "build": "postcss assets/css/tailwind.css -o build/style.css",
    "watch": "postcss assets/css/tailwind.css -o build/style.css --watch"
  },
  "devDependencies": {
    "autoprefixer": "^10.4.19",
    "postcss": "^8.4.38",
    "postcss-cli": "^11.0.0",
    "tailwindcss": "^3.4.4"
  }
}
```

**`postcss.config.js`:**
```javascript
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
```

**`assets/css/tailwind.css`** (Tailwind v3 syntax):
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

### 1.4. Generate `theme.json` and `tailwind.config.js` from Extracted Tokens

Both files are **generated programmatically** from `.di-agent/extracted-tokens.json` — nothing is hardcoded. The agent runs the following script to produce them.

**`generate-theme-files.js`** — run once from the project root before building the theme:

```javascript
const fs   = require("fs");
const path = require("path");

// ── Load extracted tokens ──────────────────────────────────────────────────
const tokens = JSON.parse(
  fs.readFileSync(".di-agent/extracted-tokens.json", "utf8")
);

// ── Helpers ───────────────────────────────────────────────────────────────
// Convert a CSS custom property name to a readable label
// e.g. "--color-primary" → "Primary", "primary" → "Primary"
function toLabel(str) {
  return str.replace(/^--?(color|font|spacing)-?/i, "")
            .replace(/-/g, " ")
            .replace(/\b\w/g, c => c.toUpperCase())
            .trim() || str;
}

// Derive a slug from a token key: "color-primary" → "primary", "--color-primary" → "primary"
function toSlug(str) {
  return str.replace(/^--?(color|font|spacing|font-family|font-size)-?/i, "")
            .replace(/[^a-z0-9-]/gi, "-")
            .toLowerCase();
}

// ── Build color palette ───────────────────────────────────────────────────
const colorPalette = Object.entries(tokens.colors).map(([key, color]) => ({
  slug:  toSlug(key),
  color: color.trim(),
  name:  toLabel(key),
}));

// Ensure white and light-gray exist as fallbacks (needed for body background)
if (!colorPalette.find(c => c.slug === "white"))
  colorPalette.push({ slug: "white", color: "#FFFFFF", name: "White" });
if (!colorPalette.find(c => c.slug === "light-gray"))
  colorPalette.push({ slug: "light-gray", color: "#F5F5F5", name: "Light Gray" });

// ── Build font families ───────────────────────────────────────────────────
const fontFamilies = Object.entries(tokens.fonts).map(([key, fontFamily]) => {
  const slug = toSlug(key) || "sans";
  const name = toLabel(key) || "Sans";
  // Extract the first font name from the stack for fontFace
  const firstName = fontFamily.replace(/["']/g, "").split(",")[0].trim();
  return {
    slug,
    name,
    fontFamily,
    // fontFace enables WordPress to generate @font-face automatically via Google Fonts CDN.
    // If the font is not on Google Fonts, remove the fontFace array — the font must be
    // self-hosted or already available via a plugin.
    fontFace: [
      {
        fontFamily: firstName,
        fontStyle:  "normal",
        fontWeight: "100 900",
        src: [`https://fonts.googleapis.com/css2?family=${encodeURIComponent(firstName)}:wght@100..900&display=swap`],
      },
    ],
  };
});

// Fallback: ensure at least one font family exists
if (fontFamilies.length === 0)
  fontFamilies.push({ slug: "sans", name: "Sans", fontFamily: "system-ui, sans-serif" });

// ── Build spacing ─────────────────────────────────────────────────────────
const spacingCustom = Object.entries(tokens.spacing).reduce((acc, [key, val]) => {
  acc[toSlug(key) || key] = val.trim();
  return acc;
}, {});

// Fallback spacing if none extracted
if (Object.keys(spacingCustom).length === 0) {
  spacingCustom.small  = "1rem";
  spacingCustom.medium = "2rem";
  spacingCustom.large  = "4rem";
}

// ── Assemble theme.json ───────────────────────────────────────────────────
const themeJson = {
  $schema: "https://schemas.wp.org/trunk/theme.json",
  version: 3,
  settings: {
    appearanceTools: true,
    useRootPaddingAwareAlignments: true,
    color: { palette: colorPalette },
    typography: {
      fontFamilies,
      fontSizes: [
        { slug: "small",  size: "0.875rem", name: "Small"  },
        { slug: "medium", size: "1rem",     name: "Medium" },
        { slug: "large",  size: "1.25rem",  name: "Large"  },
        { slug: "xl",     size: "2rem",     name: "XL"     },
      ],
    },
    spacing: { customSpacingSize: true },
    custom:  { spacing: spacingCustom },
  },
  styles: {
    typography: {
      fontFamily: `var(--wp--preset--font-family--${fontFamilies[0].slug})`,
      fontSize:   "var(--wp--preset--font-size--medium)",
    },
    color: {
      background: "var(--wp--preset--color--white)",
      text:       `var(--wp--preset--color--${colorPalette[0].slug})`,
    },
  },
};

const themePath = process.env.THEME_DIR || "./di-theme";
fs.mkdirSync(themePath, { recursive: true });
fs.writeFileSync(
  path.join(themePath, "theme.json"),
  JSON.stringify(themeJson, null, 2)
);
console.log("✅ theme.json written");
console.log(`   Colors  : ${colorPalette.map(c => c.slug).join(", ")}`);
console.log(`   Fonts   : ${fontFamilies.map(f => f.slug).join(", ")}`);
console.log(`   Spacing : ${Object.keys(spacingCustom).join(", ")}`);

// ── Scan source HTML for utility classes → Tailwind safelist ─────────────
// Classes used in page content sent via REST API are invisible to Tailwind's
// file scanner. We scan the source HTML now and extract every class that
// does NOT look like a WP built-in (wp-block-*, alignfull, etc.) so they
// are preserved in the compiled CSS.
const { execSync } = require("child_process");
let rawClasses = "";
try {
  rawClasses = execSync(
    "grep -roh 'class=\"[^\"]*\"' *.html **/*.html 2>/dev/null || true"
  ).toString();
} catch { /* no HTML files — skip */ }

const wpBuiltins = /^(wp-block|wp-container|alignfull|alignwide|alignnone|has-|is-|entry-|site-|post-)/;
const extractedClasses = [...new Set(
  rawClasses
    .replace(/class="/g, "").replace(/"/g, " ")
    .split(/\s+/)
    .filter(c => c.length > 1 && !wpBuiltins.test(c))
)].sort();

console.log(`\n   Safelisted classes (${extractedClasses.length}): ${extractedClasses.slice(0,10).join(", ")}${extractedClasses.length > 10 ? "..." : ""}`);

// ── Assemble tailwind.config.js ──────────────────────────────────────────
const twColors  = colorPalette.reduce((a, c) => { a[c.slug] = c.color; return a; }, {});
const twFonts   = fontFamilies.reduce((a, f) => { a[f.slug] = f.fontFamily; return a; }, {});
const twSpacing = { ...spacingCustom };

const tailwindConfig = `const fs   = require("fs");
const path = require("path");
const themeJson = JSON.parse(fs.readFileSync(path.join(__dirname, "theme.json"), "utf8"));

const colors  = (themeJson.settings.color.palette || []).reduce((a,{slug,color})=>(a[slug]=color,a),{});
const spacing = themeJson.settings.custom?.spacing || {};
const fonts   = (themeJson.settings.typography.fontFamilies||[]).reduce((a,{slug,fontFamily})=>(a[slug]=fontFamily,a),{});

module.exports = {
  content: [
    "./templates/**/*.html",
    "./parts/**/*.html",
    "./patterns/**/*.php",
    "./*.php",
  ],
  theme: {
    extend: { colors, spacing, fontFamily: fonts },
  },
  safelist: ${JSON.stringify(extractedClasses, null, 4)},
  plugins: [],
};
`;

fs.writeFileSync(path.join(themePath, "tailwind.config.js"), tailwindConfig);
console.log("\n✅ tailwind.config.js written with auto-generated safelist");
```

**Run the generator:**
```bash
THEME_DIR="${THEME_DIR}" node generate-theme-files.js
```

This script is the bridge between Phase 0 and Phase 1. It replaces the manual step of editing `theme.json` and maintaining the safelist — both are now derived entirely from the source site.

**`tailwind.config.js`** — Reads `theme.json` to keep tokens in sync:
```javascript
const fs = require("fs");
const path = require("path");

const themeJson = JSON.parse(
  fs.readFileSync(path.join(__dirname, "theme.json"), "utf8")
);

// Map color palette to Tailwind color tokens
const colors = (themeJson.settings.color.palette || []).reduce((acc, { slug, color }) => {
  acc[slug] = color;
  return acc;
}, {});

// Map custom spacing
const spacing = themeJson.settings.custom?.spacing || {};

// Map font families
const fontFamily = (themeJson.settings.typography.fontFamilies || []).reduce((acc, { slug, fontFamily }) => {
  acc[slug] = fontFamily;
  return acc;
}, {});

module.exports = {
  // Scan theme templates, parts, and PHP files — exclude node_modules explicitly
  content: [
    "./templates/**/*.html",
    "./parts/**/*.html",
    "./*.php",
  ],
  theme: {
    extend: {
      colors,
      spacing,
      fontFamily,
    },
  },
  // Safelist classes used dynamically in REST API page content
  // (Tailwind cannot scan content stored in the database)
  safelist: [
    "grid",
    "grid-cols-1",
    "grid-cols-2",
    "grid-cols-3",
    "gap-small",
    "gap-medium",
    "gap-large",
    "col-span-2",
    "text-primary",
    "text-secondary",
    "bg-primary",
    "bg-secondary",
    "p-small",
    "p-medium",
    "p-large",
    "text-small",
    "text-medium",
    "text-large",
    "text-xl",
    // Add any other utility classes used in REST API page content here
  ],
  plugins: [],
};
```

> **Important — Safelist Requirement:** Tailwind's build process scans files on disk to determine which utility classes to include in the compiled CSS. Classes used only inside block content strings sent via the REST API (stored in the database) are **invisible to the scanner** and will be purged from production CSS. The `safelist` array is the mechanism to preserve these classes. Any Tailwind class used in a `className` block attribute must be explicitly safelisted.

---

### 1.5. Theme Template and Pattern Files

These files must be created on disk before the theme is zipped. The three template files define page layout shells in FSE. The pattern files are generated from the recurring components detected in Phase 0.

---

#### Template Files

**`templates/index.html`** — Required fallback. WordPress uses this only when no more specific template matches. Every FSE theme must have it.
```html
<!-- wp:template-part {"slug":"header","tagName":"header"} /-->

<!-- wp:group {"tagName":"main","layout":{"type":"constrained"}} -->
<main class="wp-block-group">
  <!-- wp:post-content /-->
</main>
<!-- /wp:group -->

<!-- wp:template-part {"slug":"footer","tagName":"footer"} /-->
```

**`templates/front-page.html`** — Used exclusively for the site homepage (when `show_on_front = page`). This template wraps the home page's block content and is where the hero pattern is typically inserted at the template level if it appears above the editable content area. For most migrations, the hero lives inside the page content itself — this template is still required as the named template WordPress will select for the front page.
```html
<!-- wp:template-part {"slug":"header","tagName":"header"} /-->

<!-- wp:group {"tagName":"main","layout":{"type":"full"}} -->
<main class="wp-block-group">
  <!-- wp:post-content {"layout":{"type":"constrained"}} /-->
</main>
<!-- /wp:group -->

<!-- wp:template-part {"slug":"footer","tagName":"footer"} /-->
```

**`templates/page.html`** — Used for all standard inner pages (About, Services, Contact, etc.). Constrained layout keeps content readable at wide viewports.
```html
<!-- wp:template-part {"slug":"header","tagName":"header"} /-->

<!-- wp:group {"tagName":"main","layout":{"type":"constrained"}} -->
<main class="wp-block-group">
  <!-- wp:post-content /-->
</main>
<!-- /wp:group -->

<!-- wp:template-part {"slug":"footer","tagName":"footer"} /-->
```

> **Template hierarchy:** WordPress applies templates in this order: `front-page.html` (homepage only) → `page-{slug}.html` (if it exists) → `page.html` → `singular.html` → `index.html`. The agent only needs to create `front-page.html` and `page.html` to cover all pages of a standard static site.

---

#### Template Part Files

**`parts/header.html`** — Initial placeholder. Overwritten via the REST API in Phase 2 once the Navigation post ID is known. Must exist now so the theme zips correctly.
```html
<!-- wp:group {"align":"full","layout":{"type":"flex","justifyContent":"space-between"},"className":"p-medium bg-primary"} -->
<div class="wp-block-group alignfull p-medium bg-primary">
  <!-- wp:site-logo /-->
  <!-- wp:navigation /-->
</div>
<!-- /wp:group -->
```

**`parts/footer.html`** — Footer template part.
```html
<!-- wp:group {"align":"full","layout":{"type":"flex","justifyContent":"center"},"className":"p-medium bg-primary","style":{"color":{"text":"#FFFFFF"}}} -->
<div class="wp-block-group alignfull p-medium bg-primary" style="color:#FFFFFF">
  <!-- wp:paragraph {"align":"center","className":"text-small"} -->
  <p class="has-text-align-center text-small">© 2025 Data Imagery. All rights reserved.</p>
  <!-- /wp:paragraph -->
</div>
<!-- /wp:group -->
```

---

#### Pattern Files

Pattern files are PHP files in `patterns/`. WordPress auto-registers them via the directory — no `register_block_pattern()` call is needed. Each file contains a PHP header comment (metadata) followed by the raw block markup as a PHP heredoc or inline string.

**Pattern file format:**
```php
<?php
/**
 * Title: Hero Banner
 * Slug: di-theme/hero
 * Description: Full-width hero section with heading, subtext, and CTA button.
 * Categories: featured, di-theme-patterns
 * Keywords: hero, banner, cta
 * Viewport Width: 1440
 */
?>
<!-- wp:group {"align":"full","className":"hero bg-primary","layout":{"type":"constrained"}} -->
<div class="wp-block-group alignfull hero bg-primary">
  <!-- wp:heading {"level":1,"className":"text-xl","style":{"color":{"text":"#FFFFFF"}}} -->
  <h1 class="wp-block-heading text-xl" style="color:#FFFFFF">Your Heading Here</h1>
  <!-- /wp:heading -->
  <!-- wp:paragraph {"className":"text-medium","style":{"color":{"text":"#FFFFFF"}}} -->
  <p class="text-medium" style="color:#FFFFFF">Supporting text that describes your offering.</p>
  <!-- /wp:paragraph -->
  <!-- wp:buttons -->
  <div class="wp-block-buttons">
    <!-- wp:button {"backgroundColor":"secondary","className":"is-style-fill"} -->
    <div class="wp-block-button is-style-fill">
      <a class="wp-block-button__link has-secondary-background-color has-background">Get Started</a>
    </div>
    <!-- /wp:button -->
  </div>
  <!-- /wp:buttons -->
</div>
<!-- /wp:group -->
```

**Agent generation rule:** The agent creates one `.php` pattern file for each entry in `.di-agent/patterns.json` (built in Phase 0.7). The block markup is converted from the source HTML section. The `Slug` in the header must match the `slug` field in `patterns.json` exactly.

**Pattern categories must be declared in `functions.php`** (see Section 1.6) so the custom `di-theme-patterns` category appears in the editor inserter.

---

### 1.6. Finalize Theme PHP Files

**`style.css`** — Theme metadata header only. This is not enqueued as a stylesheet.
```css
/*
Theme Name:   di-theme
Theme URI:    https://dataimagery.ai
Author:       Data Imagery AI system
Author URI:   https://dataimagery.ai
Description:  Programmatically generated block theme with Tailwind CSS.
Version:      1.0.0
Requires PHP: 8.1
Requires at least: 6.4
License:      GPL-2.0-or-later
Text Domain:  di-theme
*/
```

**`functions.php`** — Enqueue compiled CSS on both the frontend and in the block editor.
```php
<?php
/**
 * di-theme functions
 */

function di_theme_enqueue_styles(): void {
    $build_path = get_template_directory() . '/build/style.css';

    // Guard: do not enqueue if the build file does not yet exist.
    // This prevents a PHP fatal on first activation before `npm run build`.
    if ( ! file_exists( $build_path ) ) {
        return;
    }

    wp_enqueue_style(
        'di-theme-style',
        get_template_directory_uri() . '/build/style.css',
        [],
        filemtime( $build_path )
    );
}
add_action( 'wp_enqueue_scripts', 'di_theme_enqueue_styles' );

/**
 * Load the compiled Tailwind CSS inside the block editor so classes
 * applied via `className` are visible while editing pages.
 */
function di_theme_enqueue_editor_styles(): void {
    $build_path = get_template_directory() . '/build/style.css';
    if ( ! file_exists( $build_path ) ) {
        return;
    }
    add_editor_style( 'build/style.css' );
}
add_action( 'after_setup_theme', 'di_theme_enqueue_editor_styles' );

/**
 * Register a custom block pattern category so all di-theme patterns
 * appear together in the editor inserter under "Data Imagery".
 * Individual pattern files in patterns/ are auto-registered by WordPress 6.0+.
 */
function di_theme_register_pattern_categories(): void {
    register_block_pattern_category(
        'di-theme-patterns',
        [ 'label' => __( 'Data Imagery', 'di-theme' ) ]
    );
}
add_action( 'init', 'di_theme_register_pattern_categories' );
```

---

### 1.7. Build and Package the Theme

The agent executes these steps in order using its shell tool:

```bash
# Step 1: Install Node.js dependencies
cd /path/to/di-theme
npm install

# Step 2: Compile Tailwind CSS into build/style.css
npm run build

# Verify the output file was created
ls -lh build/style.css

# Step 3: Package the theme (exclude node_modules to keep the zip small)
cd /path/to/
zip -r di-theme.zip di-theme/ --exclude "di-theme/node_modules/*" --exclude "di-theme/.git/*"

echo "Theme zip ready: di-theme.zip"
```

---

### 1.8. Install and Activate the Theme on WordPress

**Option A — WP-CLI (preferred for server access):**
```bash
wp theme install /path/to/di-theme.zip --activate
```

**Option B — REST API upload (multipart form upload, no server access):**
```bash
curl -X POST "${WP_BASE_URL}/wp-json/wp/v2/themes" \
  -u "${WP_USERNAME}:${APP_PASSWORD}" \
  -F "file=@di-theme.zip" \
  -F "status=active"
```

> **Note:** The REST API themes endpoint requires the `install_themes` capability. Confirm the authenticated user has this capability (i.e., is an Administrator).

**Option C — WP-CLI remote via SSH:**
```bash
ssh user@host "wp theme install /remote/path/di-theme.zip --activate --path=/var/www/html"
```

After activation, verify via the REST API:
```bash
curl -s "${API_BASE}/wp/v2/themes?status=active" \
  -u "${WP_USERNAME}:${APP_PASSWORD}" | grep '"stylesheet"'
# Expected: "stylesheet":"di-theme"
```

---

## Phase 2: Assembling the Site via REST API

All calls use `${API_BASE}` as defined in Prerequisites. All calls include the `Authorization` and `Content-Type` headers defined there.

### Execution Order (Required — Steps Are Interdependent)

```
Upload Media (logo, images) → store filename→ID map
     ↓
Create Pages (content uses media IDs) → store slug→ID and slug→link maps
     ↓
Create Navigation (uses page IDs + link URLs) → NAV_POST_ID
     ↓
Push/Update Templates: front-page, page (uses NAV_POST_ID via header ref)
     ↓
Push/Update Template Parts: Header (ref: NAV_POST_ID), Footer
     ↓
Set Global Styles (optional)
     ↓
Set Homepage + Site Identity
```

> **Media first:** Images are uploaded before pages so their WordPress IDs are available when converting `<img src="...">` tags in the source HTML into `wp:image` blocks with the correct `id` attribute.

---

### 2.1. Convert HTML to Block Markup and Create Pages

**Endpoint:** `POST /wp/v2/pages`

Page content is driven entirely by `.di-agent/page-inventory.json` and the media ID map from Step 2.0. The agent runs a conversion script to transform the extracted `bodyHtml` from each page into Gutenberg block markup, then POSTs each page to the REST API.

---

#### Step 2.0 — Build the Media ID Map (prerequisite for conversion)

Before converting any HTML, the agent must have already uploaded all media (Step 2.5 in the execution order above) and built a filename-to-WordPress-ID map. This map is used during conversion to replace `<img src="logo.png">` with `wp:image` blocks that reference the correct WP media ID.

```javascript
// .di-agent/media-map.json — written after all media uploads complete
// { "logo.png": 45, "hero.jpg": 46, "team.jpg": 47, ... }
const mediaMap = JSON.parse(fs.readFileSync(".di-agent/media-map.json", "utf8"));
```

---

#### Step 2.1a — The HTML-to-Block Conversion Script

The agent generates and runs this script once. It reads `page-inventory.json`, converts each page's `bodyHtml` to block markup, and writes the results to `.di-agent/page-blocks.json`.

**`.di-agent/convert-html-to-blocks.js`:**
```javascript
const fs      = require("fs");
const path    = require("path");

const inventory = JSON.parse(fs.readFileSync(".di-agent/page-inventory.json", "utf8"));
const mediaMap  = JSON.parse(fs.readFileSync(".di-agent/media-map.json",      "utf8") || "{}");
const urlMap    = JSON.parse(fs.readFileSync(".di-agent/url-map.json",         "utf8") || "[]");
const WP_BASE   = process.env.WP_BASE_URL || "";

// Build source-href → WP-URL lookup for rewriting internal links
const hrefToWp = urlMap.reduce((acc, { source, wordpress }) => {
  try { acc[new URL(source).pathname] = wordpress; } catch {}
  return acc;
}, {});

// ── Core conversion function ───────────────────────────────────────────────
function htmlToBlocks(html) {
  const blocks = [];
  // Normalise: collapse whitespace runs and trim
  html = html.replace(/\s+/g, " ").trim();

  // Use a simple tag-walking approach — split on top-level block elements.
  // For complex sites, the agent should extend this with a proper HTML parser
  // (e.g., node-html-parser: npm install node-html-parser).
  const topLevelPattern = /<(section|div|article|header|aside|footer|figure)[^>]*>[\s\S]*?<\/\1>|<(h[1-6]|p|ul|ol|blockquote|hr|img)[^>]*>(?:[\s\S]*?<\/\2>)?/gi;
  let match;

  while ((match = topLevelPattern.exec(html)) !== null) {
    const el = match[0];
    const tag = (match[1] || match[2] || "").toLowerCase();
    blocks.push(convertElement(tag, el));
  }

  return blocks.filter(Boolean).join("\n\n");
}

function convertElement(tag, html) {
  // Extract class attribute
  const classMatch = html.match(/class="([^"]*)"/);
  const classes    = classMatch ? classMatch[1].trim() : "";
  const classAttr  = classes ? `, "className":"${classes}"` : "";

  // Extract inner content
  const inner = html.replace(/<[^>]+>/, "").replace(/<\/[^>]+>$/, "").trim();

  if (tag.match(/^h[1-6]$/)) {
    const level = parseInt(tag[1]);
    return `<!-- wp:heading {"level":${level}${classAttr}} -->\n<h${level} class="wp-block-heading${classes ? " " + classes : ""}">${inner}</h${level}>\n<!-- /wp:heading -->`;
  }

  if (tag === "p") {
    return `<!-- wp:paragraph${classAttr ? ' {' + classAttr.slice(2) + '}' : ""} -->\n<p${classes ? ' class="' + classes + '"' : ""}>${inner}</p>\n<!-- /wp:paragraph -->`;
  }

  if (tag === "img") {
    return convertImg(html);
  }

  if (tag === "ul" || tag === "ol") {
    return convertList(tag, html, classes);
  }

  if (tag === "blockquote") {
    return `<!-- wp:quote -->\n<blockquote class="wp-block-quote">${inner}</blockquote>\n<!-- /wp:quote -->`;
  }

  if (tag === "hr") {
    return `<!-- wp:separator -->\n<hr class="wp-block-separator"/>\n<!-- /wp:separator -->`;
  }

  if (tag === "section" || tag === "div" || tag === "article") {
    // Check for background-image (convert to Cover block)
    if (/background(-image)?\s*:/i.test(html)) {
      return convertCover(html, classes, inner);
    }
    // Default: Group block
    const innerBlocks = htmlToBlocks(inner);
    return `<!-- wp:group {"layout":{"type":"constrained"}${classAttr}} -->\n<div class="wp-block-group${classes ? " " + classes : ""}">${innerBlocks}</div>\n<!-- /wp:group -->`;
  }

  // Fallback: HTML block (preserves markup verbatim — safe for anything unrecognized)
  return `<!-- wp:html -->\n${html}\n<!-- /wp:html -->`;
}

function convertImg(html) {
  const srcMatch  = html.match(/src="([^"]*)"/);
  const altMatch  = html.match(/alt="([^"]*)"/);
  const classMatch= html.match(/class="([^"]*)"/);
  const src       = srcMatch  ? srcMatch[1]  : "";
  const alt       = altMatch  ? altMatch[1]  : "";
  const classes   = classMatch? classMatch[1]: "";
  const filename  = path.basename(src);
  const wpId      = mediaMap[filename] || 0;
  const wpUrl     = wpId ? `${WP_BASE}/wp-content/uploads/${filename}` : src;

  return `<!-- wp:image {"id":${wpId}${classes ? ',"className":"' + classes + '"' : ""}} -->\n<figure class="wp-block-image${classes ? " " + classes : ""}"><img src="${wpUrl}" alt="${alt}"${wpId ? ` class="wp-image-${wpId}"` : ""}/></figure>\n<!-- /wp:image -->`;
}

function convertList(tag, html, classes) {
  const isOrdered = tag === "ol";
  const itemPattern = /<li[^>]*>([\s\S]*?)<\/li>/gi;
  let items = "";
  let m;
  while ((m = itemPattern.exec(html)) !== null) {
    items += `\n<!-- wp:list-item -->\n<li>${m[1].trim()}</li>\n<!-- /wp:list-item -->`;
  }
  const wpTag = isOrdered ? "wp:list" : "wp:list";
  const attrs = isOrdered ? ' {"ordered":true}' : "";
  return `<!-- ${wpTag}${attrs} -->\n<${tag} class="wp-block-list${classes ? " " + classes : ""}">${items}\n</${tag}>\n<!-- /${wpTag} -->`;
}

function convertCover(html, classes, inner) {
  // Extract background-image URL if present
  const bgMatch = html.match(/background(-image)?\s*:\s*url\(['"']?([^'")]+)['"']?\)/i);
  const bgSrc   = bgMatch ? bgMatch[2] : "";
  const filename = path.basename(bgSrc);
  const wpId    = mediaMap[filename] || 0;
  const wpUrl   = wpId ? `${WP_BASE}/wp-content/uploads/${filename}` : bgSrc;

  const innerBlocks = htmlToBlocks(inner);
  return `<!-- wp:cover {"url":"${wpUrl}","id":${wpId},"dimRatio":40${classes ? ',"className":"' + classes + '"' : ""}} -->\n<div class="wp-block-cover${classes ? " " + classes : ""}"><span class="wp-block-cover__background has-background-dim-40 has-background-dim"></span>${wpId ? `<img class="wp-block-cover__image-background wp-image-${wpId}" src="${wpUrl}" data-object-fit="cover"/>` : ""}<div class="wp-block-cover__inner-container">${innerBlocks}</div></div>\n<!-- /wp:cover -->`;
}

// ── Rewrite internal links ─────────────────────────────────────────────────
function rewriteLinks(blockMarkup) {
  return blockMarkup.replace(/href=\"(\/[^"]*?)\"/g, (match, href) => {
    return hrefToWp[href] ? `href="${hrefToWp[href]}"` : match;
  });
}

// ── Process all pages ──────────────────────────────────────────────────────
const pageBlocks = inventory.map(page => {
  let blockMarkup = htmlToBlocks(page.bodyHtml || "");
  blockMarkup = rewriteLinks(blockMarkup);
  console.log(`✅ Converted: ${page.slug} (${blockMarkup.length} chars)`);
  return { ...page, blockMarkup };
});

fs.writeFileSync(".di-agent/page-blocks.json", JSON.stringify(pageBlocks, null, 2));
console.log("\nAll pages converted → .di-agent/page-blocks.json");
```

**Run the conversion:**
```bash
WP_BASE_URL="${WP_BASE_URL}" node .di-agent/convert-html-to-blocks.js
```

> **Conversion quality note:** The script above handles the most common static HTML patterns. For complex layouts (CSS Grid sections, nested flex containers, custom web components), the agent should inspect the `bodyHtml` for those pages and supplement the auto-conversion with manual block markup adjustments before POSTing. The `wp:html` fallback block preserves any unrecognized markup verbatim — it renders correctly on the frontend but isn't editable as native blocks.

---

#### Step 2.1b — POST Each Page Using Converted Block Markup

The agent reads `.di-agent/page-blocks.json` and creates each page via the REST API. Pages are created in any order at this stage since navigation is built in the next step.

```javascript
const pageBlocks = JSON.parse(fs.readFileSync(".di-agent/page-blocks.json", "utf8"));
const pageIds    = {};  // slug → WP page ID
const pageLinks  = {};  // slug → WP page URL

for (const page of pageBlocks) {
  // Idempotency: check if page with this slug already exists
  const existing = await wpGet(`/wp/v2/pages?slug=${page.slug}&status=publish`);
  if (existing && existing.length > 0) {
    pageIds[page.slug]  = existing[0].id;
    pageLinks[page.slug]= existing[0].link;
    console.log(`Reusing existing page: ${page.slug} (ID ${existing[0].id})`);
    continue;
  }

  const created = await wpPost("/wp/v2/pages", {
    title:   page.title.replace(/ \|.*$/, "").trim(), // strip "Site Name" suffix from <title>
    slug:    page.slug,
    status:  "publish",
    content: page.blockMarkup,
    // Assign the correct FSE template based on slug
    template: page.slug === "home" ? "front-page" : "page",
  });

  pageIds[page.slug]  = created.id;
  pageLinks[page.slug]= created.link;
  console.log(`Created: ${page.slug} → ID ${created.id} | ${created.link}`);

  // Persist to .di-agent.env for resumability
  fs.appendFileSync(".di-agent.env", `\n${page.slug.toUpperCase().replace(/-/g,"_")}_PAGE_ID=${created.id}`);
}

// Write the URL map for Phase 4 visual regression
const urlMap = pageBlocks.map(p => ({
  label:     p.title.replace(/ \|.*$/, "").trim(),
  source:    `${process.env.NODEJS_BASE_URL}${p.route}`,
  wordpress: pageLinks[p.slug],
}));
fs.writeFileSync(".di-agent/url-map.json", JSON.stringify(urlMap, null, 2));
console.log("\nurl-map.json written for Phase 4");
```

**Key fields in the page POST:**

| Field | Value | Notes |
|---|---|---|
| `title` | `page.title` with ` \| Site Name` suffix stripped | Source `<title>` tags often include the site name |
| `slug` | `page.slug` | Derived from filename in Phase 0 |
| `content` | `page.blockMarkup` | Converted block markup from Step 2.1a |
| `template` | `"front-page"` or `"page"` | Tells FSE which template shell to use |
| `status` | `"publish"` | Draft first if review is needed; change to publish after visual regression |

---

### 2.2. Create the Navigation Menu

**Endpoint:** `POST /wp/v2/navigation`

Menus in block themes are stored as `wp_navigation` custom post type entries. The `content` field must contain valid block markup.

> **`url` is a required field** on each `wp:navigation-link` block — omitting it causes the navigation block to render as broken links in the editor.

```json
{
  "title": "Main Navigation",
  "slug": "main-navigation",
  "status": "publish",
  "content": "<!-- wp:navigation-link {\"label\":\"Home\",\"type\":\"page\",\"id\":HOME_PAGE_ID,\"url\":\"WP_BASE_URL/\",\"kind\":\"post-type\"} /--><!-- wp:navigation-link {\"label\":\"About\",\"type\":\"page\",\"id\":ABOUT_PAGE_ID,\"url\":\"WP_BASE_URL/about/\",\"kind\":\"post-type\"} /--><!-- wp:navigation-link {\"label\":\"Contact\",\"type\":\"page\",\"id\":CONTACT_PAGE_ID,\"url\":\"WP_BASE_URL/contact/\",\"kind\":\"post-type\"} /-->"
}
```

Replace `HOME_PAGE_ID`, `ABOUT_PAGE_ID`, `CONTACT_PAGE_ID`, and `WP_BASE_URL` with actual values before sending.

**Store the returned ID:**
```
NAV_POST_ID = <id from Navigation response>
```

> **Note on `url` values:** The full URL is required. The agent can derive page URLs from the `link` field returned by the page creation responses in Step 2.1 (e.g., `homePage.link`, `aboutPage.link`), which is more reliable than constructing URLs manually.

---

### 2.3. Create/Update Template Parts

**Endpoint:** `POST /wp/v2/template-parts`

Template parts require `theme`, `slug`, and `area` fields in addition to `content`. The `theme` value must exactly match the theme folder name (`di-theme`).

> **WordPress manages template parts by slug.** If a template part with the given slug already exists for this theme, use `PUT /wp/v2/template-parts/{id}` to update it rather than creating a duplicate. Check for existing parts first:
> ```
> GET /wp/v2/template-parts?theme=di-theme&slug=header
> ```

**Header (with Navigation reference):**
```json
{
  "theme": "di-theme",
  "slug": "header",
  "area": "header",
  "title": "Header",
  "status": "publish",
  "content": "<!-- wp:group {\"align\":\"full\",\"layout\":{\"type\":\"flex\",\"justifyContent\":\"space-between\"},\"className\":\"p-medium bg-primary\"} -->\n<div class=\"wp-block-group alignfull p-medium bg-primary\">\n<!-- wp:site-logo /-->\n<!-- wp:navigation {\"ref\":NAV_POST_ID,\"layout\":{\"type\":\"flex\",\"justifyContent\":\"right\"},\"style\":{\"color\":{\"text\":\"#FFFFFF\"}}} /-->\n</div>\n<!-- /wp:group -->"
}
```

Replace `NAV_POST_ID` with the actual Navigation post ID from Step 2.2.

**Footer:**
```json
{
  "theme": "di-theme",
  "slug": "footer",
  "area": "footer",
  "title": "Footer",
  "status": "publish",
  "content": "<!-- wp:group {\"align\":\"full\",\"layout\":{\"type\":\"flex\",\"justifyContent\":\"center\"},\"className\":\"p-medium bg-primary\"} -->\n<div class=\"wp-block-group alignfull p-medium bg-primary\">\n<!-- wp:paragraph {\"align\":\"center\",\"className\":\"text-small\",\"style\":{\"color\":{\"text\":\"#FFFFFF\"}}} -->\n<p class=\"has-text-align-center text-small\" style=\"color:#FFFFFF\">© 2025 Data Imagery. All rights reserved.</p>\n<!-- /wp:paragraph -->\n</div>\n<!-- /wp:group -->"
}
```

---

### 2.4. Push FSE Templates via REST API

Templates created in Phase 1 on disk are already loaded by WordPress from the theme files. However, pushing them via the REST API lets the agent **override the file-based version** with a database record that references the correct Navigation post ID — the same way it does for template parts.

> **When to use:** Always push `front-page` and `page` templates when the header navigation ref (`NAV_POST_ID`) needs to be wired in at the template level rather than only in the header part. For most sites the nav ref lives in the header part (Section 2.5), so the template itself doesn't change — but the API push is still useful for confirming WordPress recognizes the templates.

**Check which templates WordPress has registered from the theme files:**
```
GET /wp/v2/templates?theme=di-theme
```
Returns an array of template objects with `slug`, `id`, and `source` (`theme` = file, `custom` = database override).

**Endpoint:** `POST /wp/v2/templates`

**Push `front-page` template:**
```json
{
  "theme":   "di-theme",
  "slug":    "front-page",
  "type":    "wp_template",
  "title":   "Front Page",
  "status":  "publish",
  "content": "<!-- wp:template-part {"slug":"header","tagName":"header"} /-->

<!-- wp:group {"tagName":"main","layout":{"type":"full"}} -->
<main class="wp-block-group">
  <!-- wp:post-content {"layout":{"type":"constrained"}} /-->
</main>
<!-- /wp:group -->

<!-- wp:template-part {"slug":"footer","tagName":"footer"} /-->"
}
```

**Push `page` template:**
```json
{
  "theme":   "di-theme",
  "slug":    "page",
  "type":    "wp_template",
  "title":   "Page",
  "status":  "publish",
  "content": "<!-- wp:template-part {"slug":"header","tagName":"header"} /-->

<!-- wp:group {"tagName":"main","layout":{"type":"constrained"}} -->
<main class="wp-block-group">
  <!-- wp:post-content /-->
</main>
<!-- /wp:group -->

<!-- wp:template-part {"slug":"footer","tagName":"footer"} /-->"
}
```

> **`slug` rules for templates:** Use the WordPress template hierarchy slug names exactly — `front-page`, `page`, `single`, `archive`, `404`. Do not prefix with the theme name. (Template **parts** use a theme-prefixed slug like `di-theme//header`; templates do not.)

**Idempotency:** Check first, then create or update:
```
GET /wp/v2/templates/di-theme//front-page
```
If it returns a 200, use `POST /wp/v2/templates/di-theme//front-page` (with the full ID including `//`) to update. If 404, create fresh.

---

### 2.5. Upload Media (Logo and Page Images)

**Endpoint:** `POST /wp/v2/media`

Media uploads use `multipart/form-data`, not JSON. The `Authorization` header is the same.

```bash
# Upload a logo image
curl -X POST "${API_BASE}/wp/v2/media" \
  -u "${WP_USERNAME}:${APP_PASSWORD}" \
  -H "Content-Disposition: attachment; filename=logo.png" \
  -H "Content-Type: image/png" \
  --data-binary @/path/to/logo.png
```

**Store the returned ID:**
```
LOGO_MEDIA_ID = <id from media response>
```

**Set the Site Logo via Settings:**
```bash
curl -X POST "${API_BASE}/wp/v2/settings" \
  -u "${WP_USERNAME}:${APP_PASSWORD}" \
  -H "Content-Type: application/json" \
  -d "{\"site_logo\": LOGO_MEDIA_ID}"
```

---

### 2.6. Configure Global Styles (Optional)

The Global Styles API allows programmatic modification of `theme.json` values post-activation (useful for overriding colors, typography, spacing without editing the theme file).

**Get the Global Styles post ID (created automatically on theme activation):**
```
GET /wp/v2/global-styles/themes/di-theme
```

This returns the current global styles object with an `id`. Use that ID to `POST` updates:

**Endpoint:** `POST /wp/v2/global-styles/{id}`
```json
{
  "styles": {
    "color": {
      "background": "var(--wp--preset--color--light-gray)"
    },
    "typography": {
      "fontFamily": "var(--wp--preset--font-family--sans)"
    }
  }
}
```

---

### 2.7. Set Site Identity and Homepage

**Set site title and tagline:**
```json
POST /wp/v2/settings
{
  "title": "Data Imagery",
  "description": "Built programmatically."
}
```

**Set the static homepage:**
```json
POST /wp/v2/settings
{
  "show_on_front": "page",
  "page_on_front": HOME_PAGE_ID
}
```

> `show_on_front` and `page_on_front` can be sent in the same request.

---

## Phase 3: Error Handling and Validation

### API Error Codes

| HTTP Code | Meaning | Resolution |
|---|---|---|
| `401` | Bad credentials | Verify `WP_USERNAME` and `APP_PASSWORD`; confirm Application Passwords are enabled |
| `403` | Insufficient permissions | Confirm user is Administrator; confirm REST API not blocked |
| `404` | Endpoint not found | Confirm pretty permalinks are enabled; verify the endpoint path |
| `409` | Conflict / duplicate | Use `GET` to find the existing resource and its ID; switch to `PUT` |
| `422` | Invalid field value | Check required fields; review the `data.details` array in the error response |
| `500` | WordPress error | Check WP debug log (`wp-content/debug.log`); enable `WP_DEBUG` temporarily |

### Validation Steps Post-Build

After all API calls complete, the agent must verify:

```bash
# 1. Confirm theme is active
curl -s "${API_BASE}/wp/v2/themes?status=active"   -u "${WP_USERNAME}:${APP_PASSWORD}" | python3 -c "import sys,json; t=json.load(sys.stdin); print([x['stylesheet'] for x in t])"

# 2. Confirm FSE templates are registered (expect front-page, page, index)
curl -s "${API_BASE}/wp/v2/templates?theme=di-theme&per_page=20"   -u "${WP_USERNAME}:${APP_PASSWORD}" | python3 -c "import sys,json; t=json.load(sys.stdin); [print(x['slug'], x.get('source','?')) for x in t]"

# 3. Confirm block patterns are registered (expect di-theme category)
curl -s "${API_BASE}/wp/v2/block-patterns/patterns"   -u "${WP_USERNAME}:${APP_PASSWORD}" | python3 -c "import sys,json; p=json.load(sys.stdin); [print(x['name']) for x in p if 'di-theme' in x.get('name','')]"

# 4. Confirm homepage is set correctly
curl -s "${API_BASE}/wp/v2/settings"   -u "${WP_USERNAME}:${APP_PASSWORD}" | python3 -c "import sys,json; s=json.load(sys.stdin); print('show_on_front:', s['show_on_front'], '| page_on_front:', s['page_on_front'])"

# 5. Confirm pages exist and are published
curl -s "${API_BASE}/wp/v2/pages?status=publish&per_page=20"   -u "${WP_USERNAME}:${APP_PASSWORD}" | python3 -c "import sys,json; [print(p['slug']) for p in json.load(sys.stdin)]"

# 6. Confirm navigation exists
curl -s "${API_BASE}/wp/v2/navigation?status=publish"   -u "${WP_USERNAME}:${APP_PASSWORD}" | python3 -c "import sys,json; [print(n['slug']) for n in json.load(sys.stdin)]"

# 7. Confirm compiled CSS and pattern files exist on disk
ls -lh "${THEME_DIR}/build/style.css"
ls -lh "${THEME_DIR}/patterns/"
ls -lh "${THEME_DIR}/templates/"
```

---

## Phase 4: Visual Regression Testing

Every page on the new WordPress site must be validated against the original Node.js site before the migration is considered complete. This phase uses Playwright to take screenshots of both sites side-by-side and generates a visual diff report.

**Pass criterion:** Each page must have a pixel difference of **≤ 2%** across all tested viewports. Pages above this threshold are flagged for manual review.

---

### 4.1. Install the Test Toolchain

The test suite runs from the `.di-agent` directory created in Phase 0. If it was cleaned up, recreate it:

```bash
cd "${NODEJS_SITE_PATH}/.di-agent"
npm install --save-dev playwright @playwright/test pixelmatch pngjs
npx playwright install chromium
```

---

### 4.2. Start Both Sites

Both sites must be running simultaneously for screenshot comparison. This is the **only phase** that requires a running Node.js server — Phase 0 reads files directly and does not need the server.

```bash
# Start the Node.js source site (using detected start command from Phase 0)
cd "${NODEJS_SITE_PATH}"
${NODEJS_START_CMD} &
NODEJS_PID=$!

# Wait for the server to be ready
for i in $(seq 1 30); do
  if curl -s -o /dev/null -w "%{http_code}" "${NODEJS_BASE_URL}" | grep -q "200"; then
    echo "Source site ready: ${NODEJS_BASE_URL}"; break
  fi
  echo "Waiting... (${i}s)"; sleep 1
done

# WordPress must already be served (Local by Flywheel keeps it running)
# Verify WordPress site is up
until curl -s "${WP_BASE_URL}" > /dev/null; do sleep 1; done
echo "WordPress site ready: ${WP_BASE_URL}"
```

---

### 4.3. Define the URL Mapping

The agent builds a URL map from `.di-agent/page-inventory.json`, pairing each source route with its WordPress equivalent. The WordPress URL for each page is the `link` field stored during Phase 2 page creation.

**`.di-agent/url-map.json`** — written by the agent, not the user:
```json
[
  { "label": "Home",     "source": "http://localhost:3000/",         "wordpress": "http://dwfs.local/"          },
  { "label": "About",    "source": "http://localhost:3000/about",    "wordpress": "http://dwfs.local/about/"    },
  { "label": "Services", "source": "http://localhost:3000/services", "wordpress": "http://dwfs.local/services/" },
  { "label": "Contact",  "source": "http://localhost:3000/contact",  "wordpress": "http://dwfs.local/contact/"  }
]
```

The agent generates this file automatically using the page inventory and the WordPress page `link` values captured in Phase 2 (`homePage.link`, `aboutPage.link`, etc.).

---

### 4.4. Run the Screenshot Comparison

**`.di-agent/visual-regression.js`:**
```javascript
const { chromium } = require("playwright");
const fs = require("fs");
const path = require("path");
const { PNG } = require("pngjs");
const pixelmatch = require("pixelmatch");

const URL_MAP = JSON.parse(fs.readFileSync(".di-agent/url-map.json", "utf8"));
const OUT_DIR = path.join(".di-agent", "visual-regression");
fs.mkdirSync(OUT_DIR, { recursive: true });

const VIEWPORTS = [
  { name: "desktop", width: 1440, height: 900  },
  { name: "tablet",  width: 768,  height: 1024 },
  { name: "mobile",  width: 390,  height: 844  },
];

// Threshold: maximum allowable pixel difference ratio (0.02 = 2%)
const DIFF_THRESHOLD = 0.02;

async function screenshotPage(page, url, filePath, viewport) {
  await page.setViewportSize({ width: viewport.width, height: viewport.height });
  await page.goto(url, { waitUntil: "networkidle", timeout: 30000 });

  // Dismiss cookie banners and overlays before screenshotting
  await page.evaluate(() => {
    document.querySelectorAll("[id*=cookie], [class*=cookie], [id*=banner], [class*=overlay]")
      .forEach(el => el.remove());
  });

  // Wait for fonts and images to load
  await page.waitForLoadState("networkidle");

  await page.screenshot({ path: filePath, fullPage: true });
}

function compareScreenshots(imgAPath, imgBPath, diffPath) {
  const imgA = PNG.sync.read(fs.readFileSync(imgAPath));
  const imgB = PNG.sync.read(fs.readFileSync(imgBPath));

  // Resize to match dimensions if they differ
  const width  = Math.min(imgA.width,  imgB.width);
  const height = Math.min(imgA.height, imgB.height);

  const diff = new PNG({ width, height });
  const numDiffPixels = pixelmatch(
    imgA.data, imgB.data, diff.data,
    width, height,
    { threshold: 0.1, includeAA: false } // 0.1 = anti-aliasing tolerance
  );

  fs.writeFileSync(diffPath, PNG.sync.write(diff));

  const totalPixels = width * height;
  const diffRatio = numDiffPixels / totalPixels;
  return { numDiffPixels, totalPixels, diffRatio, passed: diffRatio <= DIFF_THRESHOLD };
}

(async () => {
  const browser = await chromium.launch();
  const results  = [];

  for (const { label, source, wordpress } of URL_MAP) {
    for (const viewport of VIEWPORTS) {
      const slug = label.toLowerCase().replace(/\s+/g, "-");
      const prefix = `${slug}--${viewport.name}`;

      const sourcePath = path.join(OUT_DIR, `${prefix}--source.png`);
      const wpPath     = path.join(OUT_DIR, `${prefix}--wordpress.png`);
      const diffPath   = path.join(OUT_DIR, `${prefix}--diff.png`);

      // Take screenshots
      const page = await browser.newPage();
      await screenshotPage(page, source,    sourcePath, viewport);
      await screenshotPage(page, wordpress, wpPath,     viewport);
      await page.close();

      // Compare
      const result = compareScreenshots(sourcePath, wpPath, diffPath);
      const status = result.passed ? "PASS" : "FAIL";
      const pct    = (result.diffRatio * 100).toFixed(2);

      console.log(`[${status}] ${label} @ ${viewport.name}: ${pct}% diff (${result.numDiffPixels} px)`);

      results.push({
        label, viewport: viewport.name, status,
        diffPercent: pct,
        diffPixels: result.numDiffPixels,
        totalPixels: result.totalPixels,
        sourcePath, wpPath, diffPath,
      });
    }
  }

  await browser.close();

  // Write JSON report
  fs.writeFileSync(path.join(OUT_DIR, "report.json"), JSON.stringify(results, null, 2));

  // Print summary
  const failures = results.filter(r => r.status === "FAIL");
  console.log(`
──────────────────────────────────────`);
  console.log(`Visual Regression Summary`);
  console.log(`  Total checks : ${results.length}`);
  console.log(`  Passed       : ${results.length - failures.length}`);
  console.log(`  Failed       : ${failures.length}`);
  if (failures.length > 0) {
    console.log(`
Failed pages:`);
    failures.forEach(f => console.log(`  ✗ ${f.label} @ ${f.viewport}: ${f.diffPercent}% diff`));
    process.exit(1); // Non-zero exit signals failure to the agent
  } else {
    console.log(`
✅ All pages passed pixel comparison.`);
  }
})();
```

**Run the comparison:**
```bash
cd "${NODEJS_SITE_PATH}"
node .di-agent/visual-regression.js
```

---

### 4.5. Generate the HTML Diff Report

The agent generates a human-readable HTML report for visual review of any failures.

**`.di-agent/generate-report.js`:**
```javascript
const fs   = require("fs");
const path = require("path");
const OUT_DIR = ".di-agent/visual-regression";

const results = JSON.parse(fs.readFileSync(path.join(OUT_DIR, "report.json"), "utf8"));

const rows = results.map(r => {
  const statusColor = r.status === "PASS" ? "#22c55e" : "#ef4444";
  const relSource = path.relative(OUT_DIR, r.sourcePath);
  const relWp     = path.relative(OUT_DIR, r.wpPath);
  const relDiff   = path.relative(OUT_DIR, r.diffPath);

  return `
  <tr>
    <td><strong>${r.label}</strong></td>
    <td>${r.viewport}</td>
    <td style="color:${statusColor};font-weight:bold">${r.status}</td>
    <td>${r.diffPercent}%</td>
    <td>
      <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px">
        <div><p>Source</p><img src="${relSource}" style="width:100%"></div>
        <div><p>WordPress</p><img src="${relWp}" style="width:100%"></div>
        <div><p>Diff (red = changed)</p><img src="${relDiff}" style="width:100%"></div>
      </div>
    </td>
  </tr>`;
}).join("
");

const html = `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Visual Regression Report</title>
  <style>
    body { font-family: sans-serif; padding: 2rem; background: #f9f9f9; }
    h1   { color: #0D2847; }
    table { border-collapse: collapse; width: 100%; background: #fff; }
    th,td { padding: 12px; border: 1px solid #e5e7eb; vertical-align: top; }
    th   { background: #0D2847; color: #fff; text-align: left; }
    tr:hover { background: #f0fdf4; }
    .summary { background:#fff; padding:1rem 1.5rem; border-radius:8px; margin-bottom:2rem;
               border-left: 4px solid #0D2847; }
  </style>
</head>
<body>
  <h1>Visual Regression Report</h1>
  <div class="summary">
    <strong>Pages tested:</strong> ${results.length} &nbsp;|&nbsp;
    <strong style="color:#22c55e">Passed:</strong> ${results.filter(r=>r.status==="PASS").length} &nbsp;|&nbsp;
    <strong style="color:#ef4444">Failed:</strong> ${results.filter(r=>r.status==="FAIL").length}
    &nbsp;|&nbsp; <strong>Threshold:</strong> ≤ 2% pixel difference
  </div>
  <table>
    <thead><tr><th>Page</th><th>Viewport</th><th>Status</th><th>Diff %</th><th>Screenshots</th></tr></thead>
    <tbody>${rows}</tbody>
  </table>
</body>
</html>`;

fs.writeFileSync(path.join(OUT_DIR, "index.html"), html);
console.log("Report written: .di-agent/visual-regression/index.html");
```

```bash
node .di-agent/generate-report.js
# Open in browser:
open "${NODEJS_SITE_PATH}/.di-agent/visual-regression/index.html"
```

---

### 4.6. Failure Triage Protocol

When a page fails (diff > 2%), the agent follows this protocol before flagging for manual review:

| Diff % | Likely cause | Agent action |
|---|---|---|
| 2–5% | Font rendering difference, anti-aliasing | Check font is loading on WP site; increase `threshold` in pixelmatch to 0.15 and re-test |
| 5–15% | Spacing, padding, or margin off | Inspect the diff image; compare CSS spacing tokens; check if Tailwind class is safelisted |
| 15–30% | Wrong layout (column count, alignment) | Compare block markup in WP page content against source HTML structure |
| 30%+ | Wrong content, missing image, or wrong page matched | Verify URL mapping; check media was uploaded and set correctly; check page is published |

**For every failing page, the agent must:**
1. Log the page name, viewport, and diff percentage to the chat
2. Display the diff image (the red-highlighted PNG)
3. State the probable cause using the triage table above
4. Attempt an automated fix (re-check safelist, re-run block content, re-upload media)
5. Re-run visual regression for that page only
6. If still failing after one fix attempt, flag for **manual review** with a specific description of what differs

---

### 4.7. Manual Review Checklist

Some visual details cannot be caught by pixel comparison and must be verified by a human. The agent presents this checklist to the user after automated testing passes:

```
MANUAL REVIEW CHECKLIST — Complete before sign-off
────────────────────────────────────────────────────
□ Hover states on navigation links match the source site
□ Button hover/focus states match
□ Animated elements (transitions, scroll effects) match
□ Form validation states match (if any forms exist)
□ External fonts load correctly (no FOUT flash)
□ Favicon matches
□ Open Graph meta tags are set (site title, description, image)
□ Mobile menu (hamburger) opens and closes correctly
□ All images have correct alt text
□ Page titles in browser tab match the source site
□ Footer copyright year is correct
```

---

### 4.8. Shut Down After Testing

```bash
# Stop the Node.js server
kill "${NODEJS_PID}" 2>/dev/null
echo "Source site server stopped."

# Archive screenshots and report
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
zip -r ".di-agent/regression-report-${TIMESTAMP}.zip" .di-agent/visual-regression/
echo "Report archived: .di-agent/regression-report-${TIMESTAMP}.zip"
```

---

## Complete Agent Workflow (Ordered)

```
SETUP
  └── 1.  Prompt user for 2 inputs (WP_BASE_URL and FILE_PATH); auto-detect everything else
  └── 2.  Derive all variables; generate APP_PASSWORD via WP-CLI
  └── 3.  Write .di-agent.env; verify WP-CLI + REST API connectivity

PHASE 0 — SOURCE SITE ANALYSIS  ← reads static files directly; no server needed
  └── 4.  Detect site type: static HTML (default) or server-based (see Appendix C)
  └── 5.  Map HTML filenames → routes → page-inventory.json (index.html → /, etc.)
  └── 6.  Read each HTML file → title, body content, nav links, image src list
  └── 7.  Read linked CSS files → extract-tokens.json (custom properties → colors, fonts, spacing)
  └── 8.  Stage all image assets → .di-agent/media/
  └── 9.  Detect start command + port for Phase 4 use
  └── 10. Print manifest summary; wait for user "yes" before Phase 1

PHASE 1 — THEME (all values driven by extracted-tokens.json and patterns.json)
  └── 11. Run generate-theme-files.js → writes theme.json (from extracted tokens)
           AND tailwind.config.js (with auto-generated safelist from source HTML class scan)
  └── 12. Review generated theme.json in terminal output; confirm token mapping is correct
  └── 13. Create full di-theme directory structure including templates/ and patterns/
  └── 14. Write front-page.html, page.html, index.html in templates/
  └── 15. Write header.html, footer.html in parts/
  └── 16. Write one .php pattern file per entry in patterns.json (in patterns/)
  └── 17. Run: npm install && npm run build  →  produces build/style.css
  └── 18. Zip theme (exclude node_modules); install and activate via WP-CLI or REST API
  └── 19. Verify theme is active; verify build/style.css exists; verify patterns registered
           (Site Editor → Patterns tab should show "Data Imagery" category)

PHASE 2 — CONTENT (order is mandatory; all IDs stored to .di-agent.env)
  └── 20. Upload all media from .di-agent/media/ → store filename→WP-ID map
  └── 21. Run convert-html-to-blocks.js → writes .di-agent/page-blocks.json
           (converts each page's bodyHtml to Gutenberg block markup; rewrites internal links)
  └── 22. POST /wp/v2/pages for each page in page-blocks.json (using converted block markup)
           → store slug→ID and slug→link maps; write url-map.json
  └── 23. POST /wp/v2/navigation (using page IDs + link URLs from url-map.json) → NAV_POST_ID
  └── 24. POST/PUT /wp/v2/templates → front-page, page (FSE templates)
  └── 25. POST/PUT /wp/v2/template-parts → Header (ref: NAV_POST_ID), Footer
  └── 26. POST /wp/v2/settings → site_logo, title, description
  └── 27. POST /wp/v2/settings → show_on_front: page, page_on_front: HOME_PAGE_ID
       (url-map.json already written in step 22)

PHASE 3 — API VALIDATION
  └── 25. Run REST API validation checks (theme active, pages published, nav exists)
  └── 26. Confirm build/style.css on disk; confirm homepage resolves in browser

PHASE 4 — VISUAL REGRESSION  ← NEW
  └── 27. Start Node.js dev server
  └── 28. Run visual-regression.js → screenshot all pages at 3 viewports → diff images
  └── 29. Run generate-report.js → open index.html report
  └── 30. Triage any failures; attempt automated fix; re-test
  └── 31. Present manual review checklist to user
  └── 32. Stop Node.js server; archive regression report
  └── 33. ✅ Migration complete when all automated tests pass + manual checklist signed off
```

---

## Appendix A: Block Markup Reference

### Group Block with Grid Layout
```html
<!-- wp:group {"className":"grid grid-cols-2 gap-medium","layout":{"type":"default"}} -->
<div class="wp-block-group grid grid-cols-2 gap-medium">
  <!-- content -->
</div>
<!-- /wp:group -->
```

### Two-Column Layout (native WP columns block)
```html
<!-- wp:columns -->
<div class="wp-block-columns">
  <!-- wp:column -->
  <div class="wp-block-column"><!-- content --></div>
  <!-- /wp:column -->
  <!-- wp:column -->
  <div class="wp-block-column"><!-- content --></div>
  <!-- /wp:column -->
</div>
<!-- /wp:columns -->
```

### Cover Block (hero image)
```html
<!-- wp:cover {"url":"IMAGE_URL","id":MEDIA_ID,"dimRatio":40,"overlayColor":"primary","minHeight":500} -->
<div class="wp-block-cover" style="min-height:500px">
  <span class="wp-block-cover__background has-primary-background-color has-background-dim-40 has-background-dim"></span>
  <img class="wp-block-cover__image-background wp-image-MEDIA_ID" src="IMAGE_URL" data-object-fit="cover"/>
  <div class="wp-block-cover__inner-container">
    <!-- wp:heading {"level":1,"textColor":"white"} -->
    <h1 class="wp-block-heading has-white-color has-text-color">Hero Heading</h1>
    <!-- /wp:heading -->
  </div>
</div>
<!-- /wp:cover -->
```

### HTML → Block Markup Conversion Guide (for Pattern Generation)

When the agent converts a source HTML section into a block pattern, use these mappings:

| Source HTML | Gutenberg block | Notes |
|---|---|---|
| `<section>` or top-level `<div>` | `wp:group` | Set `tagName` to `section` |
| `<h1>`–`<h6>` | `wp:heading` | Set `level` attribute |
| `<p>` | `wp:paragraph` | |
| `<img>` | `wp:image` | Replace `src` with WordPress media URL; add `id` attribute |
| `<a class="btn ...">` | `wp:button` inside `wp:buttons` | Map button color class to `backgroundColor` preset |
| `<ul>/<li>` | `wp:list` + `wp:list-item` | |
| Sibling `<div>` grid (3+ equal items) | `wp:columns` + `wp:column` | Or `wp:group` with `className="grid grid-cols-3"` |
| `<blockquote>` | `wp:quote` | |
| `<hr>` | `wp:separator` | |
| Background image on `<section>` | `wp:cover` | Pass image `url` and `id`; set `dimRatio` |

**General conversion rules:**
- Every `class="..."` on a source element should be preserved in the block's `className` attribute if the classes are Tailwind utilities or custom classes from the source CSS. Remove framework-specific classes that have no WP equivalent.
- Inline `style="color: ..."` and `style="background-color: ..."` on source elements should be converted to `style` attributes on the block, or mapped to a `theme.json` color preset if the value matches an extracted token.
- `<a href="/page">` internal links should have the href updated to the WordPress URL from `url-map.json`.

---

## Appendix B: Common Pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Pretty permalinks off | REST API returns `404` for all endpoints | Enable any non-plain permalink structure in WP Admin → Settings → Permalinks |
| `build/style.css` missing | Tailwind classes not applied; PHP `filemtime` warning | Run `npm run build` before zipping; `functions.php` now guards against missing file |
| Tailwind class purged | Class applied in page content but not rendering | Add the class to the `safelist` in `tailwind.config.js` and rebuild |
| `url` missing from nav-link | Navigation links show broken in editor | Always include `url` and `kind` on every `wp:navigation-link` |
| Nav `ref` points to wrong ID | Header shows wrong menu or is empty | Confirm `NAV_POST_ID` was captured from Step 2.2 response, not hardcoded |
| Duplicate template parts | Updating header creates a second one | `GET` first to check existence; use `PUT` to update an existing part |
| Inter font not loading | Body text falls back to system font | Defined in `theme.json` under `typography.fontFamilies` with `fontFace`; WP generates the `@font-face` CSS automatically |
| Tailwind v3/v4 mismatch | Build fails with config errors | Use v3.4.x; v4 requires CSS-based config (`@theme` block), not `tailwind.config.js` |
| `filemtime()` PHP fatal | White screen on theme activation | Guard with `file_exists()` before calling `filemtime()` (fixed in this playbook) |
| Node.js server not ready | Crawl returns 0 pages | Add retry loop in server startup check; increase wait time |
| CSS token extraction empty | `theme.json` uses placeholder colors | Check token source priority order; fall back to Playwright computed styles |
| Tailwind class safelisted but still purged | Style applies in dev, missing in production | Confirm `npm run build` was re-run after updating safelist |
| Screenshot dimensions mismatch | pixelmatch throws dimension error | Set identical `setViewportSize` in both source and WP screenshot steps |
| Cookie banner in screenshot | Large diff % from overlay blocking content | Add banner-removal `page.evaluate()` step before screenshot (see Phase 4.4) |
| URL map points to wrong WP page | Diff fails for unrelated reasons | Verify `url-map.json` was generated from Phase 2 `page.link` values, not hand-typed |
| Complex nested layout not converting cleanly | Auto-conversion produces flat block structure | Inspect the specific page's `bodyHtml` in `page-inventory.json`; manually write block markup for that section and patch `page-blocks.json` before posting |
| `wp:html` fallback blocks appear in editor | Unrecognized HTML element preserved verbatim | These render correctly on frontend; extend `convertElement()` in the conversion script to handle the specific tag pattern |
| Internal links still pointing to localhost | Links not rewritten to WP URLs | Confirm `url-map.json` exists before running conversion script; check `hrefToWp` map has entries |
| Images showing as broken after page creation | Media uploaded but `mediaMap` empty or mismatched | Confirm `media-map.json` is written before conversion script runs; check filename casing matches |
| Page `template` field not applied | Page uses fallback `index.html` instead of `page.html` | Confirm `template` field is included in the page POST body; verify template slug is exactly `front-page` or `page` |
| | `front-page.html` template not applied | Homepage uses `index.html` fallback instead | Confirm `show_on_front = page` is set; template only activates when a static front page is assigned |
| Pattern not showing in editor inserter | "Data Imagery" category missing from inserter | Confirm `register_block_pattern_category()` is in `functions.php` and theme is active |
| Pattern file not auto-registered | Pattern exists in `patterns/` but not in API | WordPress 6.0+ only — check WP version; file must end in `.php` and have valid header comment |
| Template `slug` has wrong format | REST API returns 404 when fetching template | Template slugs are bare names (`front-page`, `page`); the full REST ID is `di-theme//front-page` (double slash) |
| `GET /wp/v2/templates/di-theme//front-page` returns 404 | No database override exists yet | This is normal before Phase 2.4 — the file-based version is active; push via REST to create a DB record |

---

## Appendix C: Server-Based Routing Extraction (Non-Default)

This appendix applies only when `server.js` or `app.js` is present. **For static HTML sites, skip this entirely.**

The agent reads the server file and identifies Express route patterns:

```bash
cat server.js
```

Common patterns and how the agent interprets them:

| Pattern | Route | HTML file |
|---|---|---|
| `app.get('/', (req,res) => res.sendFile('index.html'))` | `/` | `public/index.html` |
| `app.get('/about', (req,res) => res.sendFile('about.html'))` | `/about` | `public/about.html` |
| `app.use(express.static('public'))` | All files in `public/` | Scan `public/*.html` |
| Template engines (`res.render('about')`) | `/about` | `views/about.ejs` or `.hbs` |

For template engines (EJS, Handlebars, Pug), the agent reads the template file as the HTML source, treating partials (headers, footers) as included content.

---

[9] WordPress Developer Handbook. *Block Patterns*. https://developer.wordpress.org/themes/features/block-patterns/

[10] WordPress Developer Handbook. *Template Hierarchy (Block Themes)*. https://developer.wordpress.org/themes/templates/template-hierarchy/

[11] WordPress REST API Handbook. *Templates Endpoint*. https://developer.wordpress.org/rest-api/reference/templates/

## References

[1] WordPress Developer Handbook. *Theme Structure*. https://developer.wordpress.org/themes/core-concepts/theme-structure/

[2] WordPress Developer Handbook. *theme.json Reference*. https://developer.wordpress.org/themes/global-settings-and-styles/

[3] WordPress REST API Handbook. *Navigations Endpoint*. https://developer.wordpress.org/rest-api/reference/wp_navigations/

[4] WordPress REST API Handbook. *Template Parts Endpoint*. https://developer.wordpress.org/rest-api/reference/template-parts/

[5] WordPress REST API Handbook. *Global Styles*. https://developer.wordpress.org/rest-api/reference/global-styles/

[6] Tailwind CSS Docs. *Installation with PostCSS (v3)*. https://v3.tailwindcss.com/docs/installation/using-postcss

[7] WordPress Developer Handbook. *Application Passwords*. https://developer.wordpress.org/rest-api/using-the-rest-api/authentication/#application-passwords

[8] WordPress Developer Handbook. *add_editor_style()*. https://developer.wordpress.org/reference/functions/add_editor_style/
