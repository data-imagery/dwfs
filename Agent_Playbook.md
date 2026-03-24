# Agent Playbook: Programmatic Site Generation with Gutenberg, Tailwind CSS, and the REST API

**Objective:** Migrate a complete, multi-page HTML site into WordPress using Full Site Editing (FSE), Tailwind CSS, and the WordPress REST API. The source site is the single authority for content, design tokens, layout, and visual output. The WordPress site is assembled entirely via API calls. A visual regression suite validates the result.

---

## Core Principles

**Read these first. They override any example or snippet in this document.**

1. **This is a strategy guide, not a recipe.** Every code snippet and JSON block below shows *structure and format*, not values to copy. The agent must derive all real values — colors, fonts, page names, site title, port numbers, copyright text — from the source site during analysis.

2. **Adapt to what you find.** Source sites vary widely: tokens may live in CSS custom properties, a Tailwind config, SCSS variables, or raw hex values. Pages may be flat files or server-routed. The agent reads the project, determines what exists, and adjusts its approach accordingly.

3. **Make intelligent modeling decisions.** When the source site has blog-like content (articles, news), propose WordPress posts instead of pages. When a structural element repeats across all pages (utility bar, footer), propose a template part. When a section appears on multiple pages, propose a block pattern. Present these decisions to the user for approval before building.

4. **When in doubt, ask.** If the analysis reveals something ambiguous — a component that could be modeled multiple ways, a token that might be decorative vs. structural — ask the user rather than guessing silently.

---

## Prerequisites & Environment

Before any file creation or API calls, the agent collects two inputs from the user, derives all other variables, generates credentials, and persists everything to a config file. **Do not proceed past this section until all variables are confirmed.**

---

### Step 0: Prompt the User

The agent asks for exactly **two** pieces of information:

> "I can see the project files in the current directory. Before I start the migration I just need two things:
>
> 1. **WordPress site URL** — the local URL of your WordPress install, with no trailing slash.
>    Example: `http://dwfs.local`
>
> 2. **WordPress file system path** — the absolute path to the folder containing `wp-config.php`.
>    Example: `/Users/ericjones/Local Sites/dwfs/app/public`
>
> I'll read your project files to extract page structure, design tokens, and assets automatically."

---

### Step 0.1: Derive and Generate All Variables

Once the user provides `WP_BASE_URL` and `FILE_PATH`, the agent derives or generates the rest automatically.

| Variable | Source | Example |
|---|---|---|
| `WP_BASE_URL` | **User input** | `http://dwfs.local` |
| `FILE_PATH` | **User input** | `/Users/ericjones/Local Sites/dwfs/app/public` |
| `NODEJS_SITE_PATH` | Current working directory | `/Users/ericjones/Projects/my-site` |
| `NODEJS_START_CMD` | Detected from project files (see analysis) | `node server.js` |
| `NODEJS_BASE_URL` | Detected from project files (see analysis) | `http://localhost:3002` |
| `API_BASE` | Derived: `WP_BASE_URL + /wp-json` | `http://dwfs.local/wp-json` |
| `THEME_DIR` | Derived: `FILE_PATH + /wp-content/themes/di-theme` | `/Users/ericjones/.../themes/di-theme` |
| `WP_USERNAME` | Generated via WP-CLI | `admin` |
| `APP_PASSWORD` | Generated via WP-CLI | `xxxx xxxx xxxx xxxx xxxx xxxx` |

**Detecting start command and port:** Read `package.json` scripts and/or server files (`server.js`, `app.js`, `index.js`) to determine how the site runs and on which port. If no `package.json` exists, look for a server file directly. If the project is purely static with no server, default to `npx serve .` on port 3000. If auto-detection is ambiguous, ask the user.

**Generate `WP_USERNAME` and `APP_PASSWORD` via WP-CLI:**

```bash
WP_USERNAME=$(wp user get 1 --field=user_login --path="${FILE_PATH}")

APP_PASSWORD=$(wp user application-password create 1 "Agent Access" \
  --porcelain \
  --path="${FILE_PATH}")
```

> **Local by Flywheel note:** WP-CLI must be run with the correct PHP binary. If the above fails, open the site in Local, click "Open Site Shell", then run the commands there.

> **HTTP (non-HTTPS) local sites:** Application Passwords require HTTPS by default. For local installs over HTTP, add a must-use plugin:
> ```bash
> echo "<?php add_filter('wp_is_application_passwords_available', '__return_true');" \
>   > "${FILE_PATH}/wp-content/mu-plugins/enable-app-passwords.php"
> ```

---

### Step 0.2: Save Variables to a Config File

Write all variables to `.di-agent.env` at the project root. This is the single source of truth for all subsequent steps and enables resuming a partially completed run.

```bash
cat > .di-agent.env <<EOF
NODEJS_SITE_PATH=$(pwd)
NODEJS_START_CMD=${NODEJS_START_CMD}
NODEJS_BASE_URL=${NODEJS_BASE_URL}
SCREENSHOTS_DIR=$(pwd)/.di-agent/screenshots
WP_BASE_URL=${WP_BASE_URL}
FILE_PATH=${FILE_PATH}
API_BASE=${WP_BASE_URL}/wp-json
THEME_DIR=${FILE_PATH}/wp-content/themes/di-theme
WP_USERNAME=${WP_USERNAME}
APP_PASSWORD=${APP_PASSWORD}
EOF
```

On subsequent runs, check for `.di-agent.env` before prompting the user. If it exists, load it and ask: "Resume with these settings, or start fresh?"

> **Security:** `.di-agent.env` contains credentials. Add it to `.gitignore` if the project is a git repo. Never print `APP_PASSWORD` in full after initial confirmation.

---

### Step 0.3: Verify Everything Works

```bash
# Check 1: WP-CLI can reach the install
wp core version --path="${FILE_PATH}"
# Expected: 6.x.x

# Check 2: REST API responds with valid credentials
curl -s -o /dev/null -w "%{http_code}" \
  "${API_BASE}/wp/v2/users/me" \
  -u "${WP_USERNAME}:${APP_PASSWORD}"
# Expected: 200
# If 404: wp rewrite flush --path="${FILE_PATH}" then retry
```

**Do not proceed to Phase 0 until both checks pass.**

---

### Required Software Versions

| Dependency | Minimum Version | Notes |
|---|---|---|
| WordPress | 6.4+ | Required for `theme.json` v3 and Navigation CPT stability |
| PHP | 8.1+ | Required by modern WP |
| Node.js | 18 LTS+ | Required for Tailwind CLI and PostCSS |
| npm | 9+ | Included with Node.js 18+ |
| WP-CLI | 2.8+ | Required for credential generation |
| Playwright | 1.44+ | Required for visual regression (Phase 3 only) |
| pixelmatch | 5.3+ | Required for pixel comparison (Phase 3 only) |

---

### Standard Request Format

All REST API calls use these headers. Variables are loaded from `.di-agent.env`.

```
Authorization: Basic base64(WP_USERNAME:APP_PASSWORD)
Content-Type: application/json
```

**Reusable helper (JavaScript):**
```javascript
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

### Response ID Extraction & Idempotency

Every `POST` to `/wp/v2/*` returns the created object as JSON. The agent **must capture the `id` field** and append it to `.di-agent.env` for resumability.

Before creating any resource, check if it already exists by slug to avoid duplicates:

```javascript
const existing = await wpGet("/wp/v2/pages?slug=home&status=publish");
if (existing && existing.length > 0) {
  HOME_PAGE_ID = existing[0].id;
} else {
  const page = await wpPost("/wp/v2/pages", { title: "Home", slug: "home", ... });
  HOME_PAGE_ID = page.id;
}
fs.appendFileSync(".di-agent.env", `\nHOME_PAGE_ID=${HOME_PAGE_ID}`);
```

---

## Phase 0: Source Site Analysis

The agent reads all project files directly — no dev server is needed. The goal is to understand the site completely and produce a migration plan for user approval.

**What to discover in this phase:**

| Goal | Output |
|---|---|
| Page inventory and routes | `.di-agent/page-inventory.json` |
| Design tokens (colors, fonts, spacing) | `.di-agent/extracted-tokens.json` |
| Navigation structure | Stored in page inventory |
| Recurring components and patterns | `.di-agent/patterns.json` |
| Media assets | `.di-agent/media/` directory |
| Start command and port | Stored in `.di-agent.env` |

---

### 0.1. Understand the Project Structure

Read the project directory tree and key files to understand how the site is organized.

**Determine how pages are served:** If a `server.js` or `app.js` exists, read it to understand routing. A server that simply serves static files from a directory (e.g., `express.static('public')` or `fs.readFile`) should be treated identically to a static site — just note which directory contains the HTML. Only use Appendix C's routing extraction if the server has explicit route handlers (e.g., `app.get('/about', ...)`).

**Note the start command and port** from `package.json` scripts or the server file. These are needed for Phase 3 visual regression.

---

### 0.2. Build the Page Inventory

List all HTML files and determine the route for each.

**For static sites:** the filename maps directly to the route. `index.html` → `/`, `about.html` → `/about`, etc. If HTML files are inside a standard container directory (`public/`, `pages/`, `src/`, `views/`), strip the prefix.

**For nested files:** HTML files in subdirectories create sub-routes. For example, `articles/ocie.html` → `/articles/ocie`. Decide whether these are best modeled as WordPress pages (with a parent page) or as posts (if the pattern is blog-like — a listing page linking to individual articles).

**For server-routed sites:** Read the server file to map routes to HTML files (see Appendix C).

The agent writes `.di-agent/page-inventory.json` with an entry for each page. Example format:

```json
[
  { "route": "/", "slug": "home", "htmlFile": "./public/index.html", "wpType": "page" },
  { "route": "/about", "slug": "about", "htmlFile": "./public/about.html", "wpType": "page" },
  { "route": "/articles", "slug": "articles", "htmlFile": "./public/articles.html", "wpType": "page" },
  { "route": "/articles/my-story", "slug": "my-story", "htmlFile": "./public/articles/my-story.html", "wpType": "post" }
]
```

> The `wpType` field is the agent's recommendation. It is presented to the user for confirmation in the migration plan.

---

### 0.3. Read Each HTML File

For each file in the inventory, extract:

| What | Where to find it | Used for |
|---|---|---|
| Page title | `<title>` tag | WordPress page/post `title` field |
| Body content | Contents of `<main>`, `<article>`, or largest content container | WordPress `content` field (converted to blocks) |
| Navigation links | `<nav>` anchor tags — label + href | Building the `wp:navigation` post |
| Image src paths | All `<img src="...">` attributes | Media upload list |
| Navigation styling | Any nav items styled differently (CTA buttons, dropdowns) | Note for special handling in WP nav |

Navigation links are taken from the first page that contains a `<nav>`. The agent uses the same structure for all pages unless the nav differs between pages.

---

### 0.4. Extract Design Tokens

Design tokens define the site's visual identity — colors, fonts, spacing. They can live in many places. The agent checks all of these:

| Source | What to look for |
|---|---|
| CSS custom properties | `:root { --color-primary: #xxx; }` in any `.css` file or `<style>` block |
| Inline Tailwind config | `tailwind.config = { theme: { extend: { colors: {...} } } }` in a `<script>` tag |
| Tailwind config file | `tailwind.config.js` or `tailwind.config.ts` at project root |
| SCSS/LESS variables | `$color-primary: #xxx;` in `.scss` files |
| Google Fonts links | `<link href="fonts.googleapis.com/css2?family=...">` in `<head>` |
| Repeated inline values | If no structured tokens exist, scan for the most-used hex/rgb color values across all CSS and HTML |

The agent writes `.di-agent/extracted-tokens.json`:

```json
{
  "colors": { "primary": "#151646", "accent": "#ff661c", "secondary": "#864a9d" },
  "fonts": { "heading": "\"Inter Tight\", sans-serif", "body": "\"Inter\", sans-serif" },
  "spacing": {}
}
```

> If token extraction produces uncertain results (e.g., colors found only as repeated hex values), flag them for user confirmation before proceeding.

---

### 0.5. Catalog Media Assets

Find all image files across the project (PNG, JPG, JPEG, WebP, SVG, GIF). Stage them in `.di-agent/media/` for upload in Phase 2. Note which images are structural (logos, decorative overlays) vs. content (photos, illustrations).

---

### 0.6. Detect Recurring Components

Read every page and identify structural sections that repeat or that need special WordPress modeling. The agent should look for:

**Template part candidates** — elements identical across all pages:
- Site header (navigation bar)
- Utility bars (contact info strip, social links bar)
- Brand elements (gradient dividers, decorative lines)
- Site footer

**Block pattern candidates** — sections that appear on 2+ pages in similar form:
- Hero/banner sections
- Card grids (services, features, team members)
- Call-to-action sections
- Testimonial/quote sections
- Two-column feature splits (image + text)
- Stat/number highlight sections

**Special components** — elements needing custom block conversion:
- Contact forms → `wp:html` block or a form plugin shortcode
- Video embeds (YouTube, Vimeo) → `wp:embed` block
- Team member grids with varying data (some have LinkedIn, some don't)
- External links to third-party portals
- Nested article/blog listings

For each pattern and template part candidate, the agent notes:
1. What it is and where it appears
2. The proposed WordPress model (template part, block pattern, or inline content)
3. The source HTML section for conversion reference

Write findings to `.di-agent/patterns.json`.

---

### 0.7. Present the Migration Plan

The agent prints a structured summary and **waits for user confirmation** before proceeding to Phase 1. This is a full migration plan, not just a manifest.

```
Site Analysis Complete. Here is my migration plan:

PROJECT
  Type       : [Static HTML / Server-based]
  Start cmd  : [detected command]
  Local URL  : [detected URL]

PAGES ([count]):
  /              → index.html        "[title]"         → WP Page
  /about         → about.html        "[title]"         → WP Page
  /articles      → articles.html     "[title]"         → WP Page (listing)
  /articles/ocie → articles/ocie.html "[title]"        → WP Post

DESIGN TOKENS (from [source]):
  Colors  : [list with hex values]
  Fonts   : [heading font], [body font]
  Spacing : [if any extracted]

TEMPLATE PARTS (shared across all pages):
  - Top utility bar (email, phone, social links) → template part: "utility-bar"
  - Main navigation (6 links + CTA button) → template part: "header"
  - Footer (logo, contact info, social, copyright) → template part: "footer"
  - Brand gradient line → included in header/footer parts

BLOCK PATTERNS ([count]):
  - Hero banner (from index.html) → pattern: "di-theme/hero"
  - Service card grid (from index.html) → pattern: "di-theme/card-grid"
  - CTA banner (from index.html, about.html) → pattern: "di-theme/cta-banner"

SPECIAL HANDLING:
  - Contact form on contact.html → [proposed approach]
  - YouTube embed on about.html → wp:embed block
  - [any other items needing discussion]

MEDIA: [count] files staged

Does this look correct? Reply "yes" to continue, or describe corrections.
```

**Do not proceed until the user confirms.**

---

## Phase 1: Generating the `di-theme` with a Tailwind CSS Pipeline

> **All values in this phase are populated from Phase 0 analysis.** The file structures, code snippets, and markup below show the required format and structure. Colors, font names, spacing values, site title, copyright text, and all other content are derived from `extracted-tokens.json` and the source site — never hardcoded from this document.

### 1.1. Theme File Structure

```
/di-theme/
|-- assets/css/tailwind.css      # Tailwind input file (@tailwind directives)
|-- build/                       # Compiled CSS output (git-ignored)
|-- templates/
|   |-- index.html               # Required FSE fallback template
|   |-- front-page.html          # Homepage template
|   |-- page.html                # Inner pages template
|-- parts/
|   |-- header.html              # Header template part (placeholder until Phase 2)
|   |-- footer.html              # Footer template part (placeholder until Phase 2)
|-- patterns/                    # One .php file per pattern from Phase 0
|-- style.css                    # Theme metadata header (not a stylesheet)
|-- theme.json                   # Design tokens and editor settings (generated)
|-- functions.php                # Style enqueueing, pattern category registration
|-- package.json                 # Build dependencies
|-- tailwind.config.js           # Generated — reads theme.json for token sync
|-- postcss.config.js            # PostCSS plugin config
|-- screenshot.png               # 1200x900px theme preview
|-- .gitignore                   # node_modules/, build/
```

> WordPress 6.0+ auto-registers any `.php` file in `patterns/` as a block pattern. No `functions.php` registration code is needed for individual patterns — only the category declaration.

---

### 1.2. Tailwind Version Decision

**This playbook uses Tailwind v3.4.x (stable).** v4 uses a CSS-based config (`@theme {}`) that is incompatible with the `tailwind.config.js` approach used here. Switch to v4 only when it reaches a stable release.

---

### 1.3. Configure the Build Pipeline

**`package.json`:**
```json
{
  "name": "di-theme",
  "version": "1.0.0",
  "description": "Programmatically generated block theme with Tailwind CSS.",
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
  plugins: { tailwindcss: {}, autoprefixer: {} },
};
```

**`assets/css/tailwind.css`:**
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

### 1.4. Generate `theme.json` and `tailwind.config.js` from Extracted Tokens

Both files are **generated programmatically** from `.di-agent/extracted-tokens.json`. The agent runs `generate-theme-files.js` to produce them. This script:

1. Reads `extracted-tokens.json`
2. Maps colors → `theme.json` color palette + Tailwind color tokens
3. Maps fonts → `theme.json` fontFamilies (with `fontFace` for Google Fonts) + Tailwind fontFamily
4. Maps spacing → `theme.json` custom spacing + Tailwind spacing
5. Scans source HTML for CSS class names → builds the Tailwind `safelist`
6. Writes both `theme.json` and `tailwind.config.js` to the theme directory

The full `generate-theme-files.js` script is in **Appendix D**.

**Run it:**
```bash
THEME_DIR="${THEME_DIR}" node generate-theme-files.js
```

> **Safelist requirement:** Tailwind purges unused classes. Classes used only in block content sent via the REST API (stored in the database) are invisible to the scanner. The safelist preserves them. The generator script auto-populates this by scanning source HTML.

---

### 1.5. Theme Templates and Parts

These files define page layout shells in FSE. They are structural — the actual content comes from the REST API in Phase 2.

#### Template Files

All three templates follow the same structure: header part, main content area, footer part. The difference is the layout type.

**`templates/index.html`** — Required fallback:
```html
<!-- wp:template-part {"slug":"header","tagName":"header"} /-->
<!-- wp:group {"tagName":"main","layout":{"type":"constrained"}} -->
<main class="wp-block-group"><!-- wp:post-content /--></main>
<!-- /wp:group -->
<!-- wp:template-part {"slug":"footer","tagName":"footer"} /-->
```

**`templates/front-page.html`** — Homepage (when `show_on_front = page`):
```html
<!-- wp:template-part {"slug":"header","tagName":"header"} /-->
<!-- wp:group {"tagName":"main","layout":{"type":"full"}} -->
<main class="wp-block-group"><!-- wp:post-content {"layout":{"type":"constrained"}} /--></main>
<!-- /wp:group -->
<!-- wp:template-part {"slug":"footer","tagName":"footer"} /-->
```

**`templates/page.html`** — All inner pages:
```html
<!-- wp:template-part {"slug":"header","tagName":"header"} /-->
<!-- wp:group {"tagName":"main","layout":{"type":"constrained"}} -->
<main class="wp-block-group"><!-- wp:post-content /--></main>
<!-- /wp:group -->
<!-- wp:template-part {"slug":"footer","tagName":"footer"} /-->
```

> **Template hierarchy:** WordPress applies: `front-page.html` (homepage) → `page-{slug}.html` (if exists) → `page.html` → `index.html`. The agent creates additional templates (e.g., `single.html` for posts) if the migration plan includes posts.

#### Template Part Files (Placeholders)

These are overwritten via the REST API in Phase 2 once Navigation and media IDs are known. They must exist now so the theme zips correctly.

**`parts/header.html`** — Placeholder with site-logo and navigation blocks:
```html
<!-- wp:group {"align":"full","layout":{"type":"flex","justifyContent":"space-between"}} -->
<div class="wp-block-group alignfull">
  <!-- wp:site-logo /-->
  <!-- wp:navigation /-->
</div>
<!-- /wp:group -->
```

**`parts/footer.html`** — Placeholder with centered paragraph:
```html
<!-- wp:group {"align":"full","layout":{"type":"flex","justifyContent":"center"}} -->
<div class="wp-block-group alignfull">
  <!-- wp:paragraph {"align":"center"} -->
  <p class="has-text-align-center">Footer content derived from source site</p>
  <!-- /wp:paragraph -->
</div>
<!-- /wp:group -->
```

> The agent generates the **actual** header and footer block markup from the source site's header/footer HTML during Phase 2, including all real text, links, colors, and layout classes.

#### Pattern Files

One `.php` file per entry in `.di-agent/patterns.json`. WordPress auto-registers them from the `patterns/` directory.

**Format:**
```php
<?php
/**
 * Title: [Pattern title from patterns.json]
 * Slug: di-theme/[slug]
 * Description: [Description]
 * Categories: featured, di-theme-patterns
 * Keywords: [relevant keywords]
 * Viewport Width: 1440
 */
?>
<!-- Block markup converted from source HTML section -->
```

The block markup is converted from the source HTML using the mapping rules in Appendix A.

---

### 1.6. Theme PHP Files

**`style.css`** — Metadata only (not enqueued). The agent populates Theme Name, Author, Description, and URIs from the source site's identity:
```css
/*
Theme Name:   di-theme
Description:  Programmatically generated block theme with Tailwind CSS.
Version:      1.0.0
Requires PHP: 8.1
Requires at least: 6.4
License:      GPL-2.0-or-later
Text Domain:  di-theme
*/
```

**`functions.php`** — Enqueue compiled CSS + register pattern category:
```php
<?php
function di_theme_enqueue_styles(): void {
    $build_path = get_template_directory() . '/build/style.css';
    if ( ! file_exists( $build_path ) ) { return; }
    wp_enqueue_style( 'di-theme-style',
        get_template_directory_uri() . '/build/style.css', [],
        filemtime( $build_path ) );
}
add_action( 'wp_enqueue_scripts', 'di_theme_enqueue_styles' );

function di_theme_enqueue_editor_styles(): void {
    $build_path = get_template_directory() . '/build/style.css';
    if ( ! file_exists( $build_path ) ) { return; }
    add_editor_style( 'build/style.css' );
}
add_action( 'after_setup_theme', 'di_theme_enqueue_editor_styles' );

function di_theme_register_pattern_categories(): void {
    register_block_pattern_category( 'di-theme-patterns',
        [ 'label' => __( 'Site Patterns', 'di-theme' ) ] );
}
add_action( 'init', 'di_theme_register_pattern_categories' );
```

---

### 1.7. Build, Package, and Activate

```bash
cd "${THEME_DIR}"
npm install
npm run build
ls -lh build/style.css  # verify output

cd "$(dirname "${THEME_DIR}")"
zip -r di-theme.zip di-theme/ --exclude "di-theme/node_modules/*"

# Install and activate
wp theme install "$(dirname "${THEME_DIR}")/di-theme.zip" --activate --path="${FILE_PATH}"

# Verify
curl -s "${API_BASE}/wp/v2/themes?status=active" \
  -u "${WP_USERNAME}:${APP_PASSWORD}" | grep '"stylesheet"'
```

---

## Phase 2: Assembling the Site via REST API

### Execution Order (Required — Steps Are Interdependent)

```
Upload Media (logo, images) → store filename→ID map
     ↓
Create Pages/Posts (content uses media IDs) → store slug→ID and slug→link maps
     ↓
Create Navigation (uses page IDs + link URLs) → NAV_POST_ID
     ↓
Push/Update Template Parts: Header (ref: NAV_POST_ID), Footer
     ↓
Push/Update Templates: front-page, page (reference header/footer parts)
     ↓
Set Global Styles (optional)
     ↓
Set Homepage + Site Identity
```

> **Media first:** Images must be uploaded before pages so their WordPress IDs are available when converting `<img>` tags to `wp:image` blocks.

---

### 2.1. Upload Media

**Endpoint:** `POST /wp/v2/media` (multipart/form-data)

Upload every file from `.di-agent/media/`. Build a filename→ID map and save as `.di-agent/media-map.json`. Identify the site logo and store its ID separately.

```bash
curl -X POST "${API_BASE}/wp/v2/media" \
  -u "${WP_USERNAME}:${APP_PASSWORD}" \
  -H "Content-Disposition: attachment; filename=logo.png" \
  -H "Content-Type: image/png" \
  --data-binary @.di-agent/media/logo.png
```

After all uploads, set the site logo:
```bash
curl -X POST "${API_BASE}/wp/v2/settings" \
  -u "${WP_USERNAME}:${APP_PASSWORD}" \
  -H "Content-Type: application/json" \
  -d "{\"site_logo\": ${LOGO_MEDIA_ID}}"
```

---

### 2.2. Convert HTML to Blocks and Create Pages

The agent converts each page's extracted `bodyHtml` to Gutenberg block markup, then POSTs each page. The conversion uses:

- `.di-agent/page-inventory.json` (source HTML for each page)
- `.di-agent/media-map.json` (to replace `<img src>` with WP media URLs and IDs)
- The HTML→Block conversion mappings from Appendix A

A reference conversion script is provided in **Appendix D** (`convert-html-to-blocks.js`). For complex layouts (CSS Grid, nested flex, custom components), the agent should supplement auto-conversion with manual block markup adjustments.

**POST each page:**
```javascript
const created = await wpPost("/wp/v2/pages", {
  title:    page.title.replace(/ \|.*$/, "").trim(),
  slug:     page.slug,
  status:   "publish",
  content:  page.blockMarkup,
  template: page.slug === "home" ? "front-page" : "page",
});
```

For pages marked as `"wpType": "post"` in the inventory, use `POST /wp/v2/posts` instead.

Store all page IDs and URLs. Write `.di-agent/url-map.json` for Phase 3 visual regression.

---

### 2.3. Create the Navigation Menu

**Endpoint:** `POST /wp/v2/navigation`

Build `wp:navigation-link` blocks using the page IDs and URLs captured during page creation. The labels and order come from the nav structure extracted in Phase 0.

Key requirements for each `wp:navigation-link`:
- `label` — the visible link text
- `url` — the **full WordPress URL** (use the `link` field from page creation responses)
- `type` — `"page"` for pages
- `id` — the WordPress page ID
- `kind` — `"post-type"`

> **`url` is required** — omitting it causes broken links in the editor.

> If the source nav includes items with special styling (e.g., a CTA button), note this in the migration plan. These can be handled with a `className` attribute on the navigation-link or by placing a `wp:button` adjacent to the `wp:navigation` block.

Store `NAV_POST_ID` from the response.

---

### 2.4. Create/Update Template Parts

**Endpoint:** `POST /wp/v2/template-parts`

Template parts require `theme`, `slug`, `area`, and `content` fields. The `theme` value must match the theme folder name exactly (`di-theme`).

> Check for existing parts first (`GET /wp/v2/template-parts?theme=di-theme&slug=header`). If one exists, use `PUT` to update it.

**Header:** Build the actual header block markup from the source site's header HTML. Include the `wp:navigation` block with `"ref": NAV_POST_ID`. If the source has a utility bar above the nav, include it as part of the header or as a separate template part.

**Footer:** Build the actual footer block markup from the source site's footer HTML. Include all real text (copyright notice, tagline), contact info, social links, and the footer logo.

---

### 2.5. Push Templates via REST API

**Endpoint:** `POST /wp/v2/templates`

Push `front-page` and `page` templates. These usually match the file-based versions but the API push confirms WordPress recognizes them and creates a database record.

> **Template slugs** are bare names: `front-page`, `page`, `index`. The REST API ID uses the format `di-theme//front-page` (double slash).

**Idempotency:** `GET /wp/v2/templates/di-theme//front-page` first. If 200, update. If 404, create.

---

### 2.6. Set Site Identity and Homepage

Derive site title from the source site's `<title>` tag or main heading. Derive description from a meta description tag if present.

```javascript
await wpPost("/wp/v2/settings", {
  title: "Site Name From Source",
  description: "Tagline from source site.",
  show_on_front: "page",
  page_on_front: HOME_PAGE_ID,
});
```

---

## Phase 3: Validation & Visual Regression

### API Validation (Pre-Flight)

After all Phase 2 API calls, verify:

| Check | Endpoint | Expected |
|---|---|---|
| Theme is active | `GET /wp/v2/themes?status=active` | `stylesheet: "di-theme"` |
| Templates registered | `GET /wp/v2/templates?theme=di-theme` | front-page, page, index |
| Pages published | `GET /wp/v2/pages?status=publish` | All expected slugs |
| Navigation exists | `GET /wp/v2/navigation?status=publish` | At least one |
| Homepage set | `GET /wp/v2/settings` | `show_on_front: "page"` |
| CSS on disk | `ls ${THEME_DIR}/build/style.css` | File exists |
| Patterns on disk | `ls ${THEME_DIR}/patterns/` | `.php` files present |

### API Error Reference

| HTTP Code | Meaning | Resolution |
|---|---|---|
| `401` | Bad credentials | Verify username/password; confirm Application Passwords enabled |
| `403` | Insufficient permissions | Confirm user is Administrator |
| `404` | Endpoint not found | Confirm pretty permalinks; verify endpoint path |
| `409` | Conflict / duplicate | `GET` the existing resource; use `PUT` to update |
| `500` | WordPress error | Check `wp-content/debug.log` |

---

### Visual Regression Testing

Screenshot every page on both sites and compare pixel-by-pixel. **Pass criterion:** ≤ 2% pixel difference per page per viewport.

**Setup:**
```bash
cd "${NODEJS_SITE_PATH}/.di-agent"
npm install --save-dev playwright @playwright/test pixelmatch pngjs
npx playwright install chromium
```

**Start both sites:** Run the source site using the detected start command. WordPress should already be running (Local by Flywheel keeps it up).

**URL mapping:** Use `.di-agent/url-map.json` (written during page creation in Phase 2) to pair each source URL with its WordPress equivalent.

**Viewports:** Test at desktop (1440x900), tablet (768x1024), and mobile (390x844).

The full `visual-regression.js` and `generate-report.js` scripts are in **Appendix D**.

**Run:**
```bash
node .di-agent/visual-regression.js
node .di-agent/generate-report.js
open .di-agent/visual-regression/index.html
```

### Failure Triage

| Diff % | Likely cause | Action |
|---|---|---|
| 2–5% | Font rendering, anti-aliasing | Check font loading; increase pixelmatch threshold to 0.15 |
| 5–15% | Spacing/padding off | Inspect diff image; check Tailwind safelist |
| 15–30% | Wrong layout | Compare block markup against source HTML |
| 30%+ | Wrong content or missing image | Verify URL map and media uploads |

For each failure: log it, show the diff image, state probable cause, attempt an automated fix, re-test. If still failing after one fix attempt, flag for manual review.

### Manual Review Checklist

Present to the user after automated testing passes:

```
□ Hover states on navigation and buttons match
□ Animated elements (transitions, scroll effects) function
□ Forms validate correctly (if any)
□ External fonts load without flash
□ Mobile menu opens and closes correctly
□ All images have correct alt text
□ Page titles in browser tab match source
□ Footer copyright text is correct
□ Favicon matches
```

### Shut Down

```bash
kill "${NODEJS_PID}" 2>/dev/null
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
zip -r ".di-agent/regression-report-${TIMESTAMP}.zip" .di-agent/visual-regression/
```

---

## Complete Agent Workflow (Ordered)

```
SETUP
  1. Prompt user for WP_BASE_URL and FILE_PATH
  2. Derive all variables; detect start command and port from project files
  3. Generate APP_PASSWORD via WP-CLI
  4. Write .di-agent.env; verify WP-CLI + REST API connectivity

PHASE 0 — ANALYSIS (reads files directly; no server needed)
  5. Read project structure; understand how pages are served
  6. Build page inventory with routes and proposed WP types
  7. Read each HTML file → title, body content, nav links, images
  8. Extract design tokens from whatever source they live in
  9. Catalog and stage media assets
  10. Detect recurring components → template parts and block patterns
  11. Present migration plan; wait for user confirmation

PHASE 1 — THEME
  12. Generate theme.json + tailwind.config.js from extracted tokens
  13. Create di-theme directory structure with templates, parts, patterns
  14. npm install && npm run build → produces build/style.css
  15. Zip, install, and activate theme

PHASE 2 — CONTENT (order is mandatory; all IDs stored to .di-agent.env)
  16. Upload all media → filename→ID map
  17. Convert HTML to blocks; create pages and posts via REST API
  18. Create navigation menu → NAV_POST_ID
  19. Push template parts (header with NAV_POST_ID, footer with real content)
  20. Push templates (front-page, page)
  21. Set site identity, logo, and static homepage

PHASE 3 — VALIDATION
  22. Run API validation checks
  23. Start source site; run visual regression
  24. Triage failures; attempt fixes; re-test
  25. Present manual review checklist
  26. Archive report; shut down
```

---

## Appendix A: Block Markup Reference

### HTML → Block Conversion Mappings

| Source HTML | Gutenberg block | Notes |
|---|---|---|
| `<section>` or top-level `<div>` | `wp:group` | Set `tagName` to `section` if needed |
| `<h1>`–`<h6>` | `wp:heading` | Set `level` attribute |
| `<p>` | `wp:paragraph` | |
| `<img>` | `wp:image` | Replace `src` with WP media URL; add `id` |
| `<a>` styled as button | `wp:button` inside `wp:buttons` | Map color class to `backgroundColor` preset |
| `<ul>/<ol>` + `<li>` | `wp:list` + `wp:list-item` | |
| Sibling divs in a grid | `wp:columns` + `wp:column` | Or `wp:group` with grid className |
| `<blockquote>` | `wp:quote` | |
| `<hr>` | `wp:separator` | |
| Background image on section | `wp:cover` | Pass image `url` and `id`; set `dimRatio` |
| `<iframe>` (YouTube, etc.) | `wp:embed` | Use the embed URL; set `providerNameSlug` |
| `<form>` | `wp:html` | Preserve verbatim or replace with form plugin block |
| Unrecognized element | `wp:html` | Preserves markup; renders on frontend but not editable as native blocks |

### General Conversion Rules

- Preserve `class="..."` from source elements in the block's `className` attribute if the classes are Tailwind utilities or custom CSS classes.
- Map inline `style="color: ..."` to block `style` attributes or `theme.json` color presets.
- Rewrite internal `<a href="/page">` links to WordPress URLs from `url-map.json`.

### Block Markup Examples

**Group with grid layout:**
```html
<!-- wp:group {"className":"grid grid-cols-2 gap-medium","layout":{"type":"default"}} -->
<div class="wp-block-group grid grid-cols-2 gap-medium"><!-- content --></div>
<!-- /wp:group -->
```

**Columns:**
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

**Cover block (hero):**
```html
<!-- wp:cover {"url":"IMAGE_URL","id":MEDIA_ID,"dimRatio":40,"minHeight":500} -->
<div class="wp-block-cover" style="min-height:500px">
  <span class="wp-block-cover__background has-background-dim-40 has-background-dim"></span>
  <img class="wp-block-cover__image-background wp-image-MEDIA_ID" src="IMAGE_URL" data-object-fit="cover"/>
  <div class="wp-block-cover__inner-container">
    <!-- wp:heading {"level":1} -->
    <h1 class="wp-block-heading">Heading</h1>
    <!-- /wp:heading -->
  </div>
</div>
<!-- /wp:cover -->
```

**Pattern file (.php):**
```php
<?php
/**
 * Title: Hero Banner
 * Slug: di-theme/hero
 * Description: Full-width hero section.
 * Categories: featured, di-theme-patterns
 * Viewport Width: 1440
 */
?>
<!-- wp:group {"align":"full","layout":{"type":"constrained"}} -->
<div class="wp-block-group alignfull">
  <!-- Block markup converted from source HTML -->
</div>
<!-- /wp:group -->
```

---

## Appendix B: Common Pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Pretty permalinks off | REST API returns 404 for all endpoints | Enable any non-plain permalink structure; or `wp rewrite flush` |
| `build/style.css` missing | Tailwind classes not applied | Run `npm run build` before zipping; `functions.php` guards against missing file |
| Tailwind class purged | Class in page content but not rendering | Add to `safelist` in `tailwind.config.js` and rebuild |
| `url` missing from nav-link | Broken links in editor | Always include `url` and `kind` on every `wp:navigation-link` |
| Nav `ref` wrong ID | Header shows wrong menu or is empty | Capture `NAV_POST_ID` from Step 2.3 response |
| Duplicate template parts | Updating creates a second one | `GET` first; use `PUT` to update existing |
| Fonts not loading | Body text falls back to system font | Check `fontFace` in `theme.json` typography.fontFamilies |
| Tailwind v3/v4 mismatch | Build fails | Use v3.4.x with `tailwind.config.js`; v4 uses CSS-only config |
| Tokens in JS config, not CSS | Token extraction finds nothing | Check inline `<script>` Tailwind configs and JS config files |
| Nested pages (articles) not handled | Sub-pages missing | Check for HTML in subdirectories; consider posts for blog-like content |
| `filemtime()` fatal | White screen on activation | Guard with `file_exists()` (already in this playbook's `functions.php`) |
| Screenshot size mismatch | pixelmatch error | Set identical viewport in both source and WP screenshots |
| Complex layout flat after conversion | Nested structure lost | Inspect `bodyHtml`; manually adjust block markup for complex sections |
| `wp:html` blocks in editor | Unrecognized elements | These render correctly on frontend; extend conversion for specific patterns |
| Internal links to localhost | Links not rewritten | Ensure `url-map.json` exists before conversion; check `hrefToWp` map |
| Broken images after page creation | Media uploaded but IDs not matched | Confirm `media-map.json` written before conversion; check filename casing |
| Template not applied | Wrong template used | Include `template` field in page POST; verify slug is exactly `front-page` or `page` |
| `front-page.html` not activating | Homepage uses index fallback | Confirm `show_on_front = page` is set via settings API |
| Patterns not in editor inserter | Category missing | Confirm `register_block_pattern_category()` in `functions.php` |
| Template slug format wrong | REST 404 | Template slugs: bare names (`front-page`). REST IDs: `di-theme//front-page` (double slash) |

---

## Appendix C: Server-Based Routing Extraction

This appendix applies only when the server file contains **explicit route handlers** (not just static file serving).

Common patterns:

| Pattern | Route | HTML file |
|---|---|---|
| `app.get('/', (req,res) => res.sendFile('index.html'))` | `/` | `public/index.html` |
| `app.get('/about', ...)` | `/about` | `public/about.html` |
| `app.use(express.static('public'))` | All files in `public/` | Scan `public/*.html` |
| Template engines (`res.render('about')`) | `/about` | `views/about.ejs` or `.hbs` |

A server that **only** uses `express.static()`, `fs.readFile`, or similar to serve a directory should be treated as a static site. The agent just notes which directory contains the HTML and proceeds with filename-based routing.

---

## Appendix D: Reference Scripts

### `generate-theme-files.js`

Reads `.di-agent/extracted-tokens.json` and produces `theme.json` + `tailwind.config.js`.

```javascript
const fs   = require("fs");
const path = require("path");

const tokens = JSON.parse(
  fs.readFileSync(".di-agent/extracted-tokens.json", "utf8")
);

function toLabel(str) {
  return str.replace(/^--?(color|font|spacing)-?/i, "")
            .replace(/-/g, " ")
            .replace(/\b\w/g, c => c.toUpperCase())
            .trim() || str;
}

function toSlug(str) {
  return str.replace(/^--?(color|font|spacing|font-family|font-size)-?/i, "")
            .replace(/[^a-z0-9-]/gi, "-")
            .toLowerCase();
}

const colorPalette = Object.entries(tokens.colors).map(([key, color]) => ({
  slug: toSlug(key), color: color.trim(), name: toLabel(key),
}));
if (!colorPalette.find(c => c.slug === "white"))
  colorPalette.push({ slug: "white", color: "#FFFFFF", name: "White" });
if (!colorPalette.find(c => c.slug === "light-gray"))
  colorPalette.push({ slug: "light-gray", color: "#F5F5F5", name: "Light Gray" });

const fontFamilies = Object.entries(tokens.fonts).map(([key, fontFamily]) => {
  const slug = toSlug(key) || "sans";
  const name = toLabel(key) || "Sans";
  const firstName = fontFamily.replace(/["']/g, "").split(",")[0].trim();
  return {
    slug, name, fontFamily,
    fontFace: [{
      fontFamily: firstName, fontStyle: "normal", fontWeight: "100 900",
      src: [`https://fonts.googleapis.com/css2?family=${encodeURIComponent(firstName)}:wght@100..900&display=swap`],
    }],
  };
});
if (fontFamilies.length === 0)
  fontFamilies.push({ slug: "sans", name: "Sans", fontFamily: "system-ui, sans-serif" });

const spacingCustom = Object.entries(tokens.spacing || {}).reduce((acc, [key, val]) => {
  acc[toSlug(key) || key] = val.trim(); return acc;
}, {});
if (Object.keys(spacingCustom).length === 0) {
  spacingCustom.small = "1rem"; spacingCustom.medium = "2rem"; spacingCustom.large = "4rem";
}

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
        { slug: "small", size: "0.875rem", name: "Small" },
        { slug: "medium", size: "1rem", name: "Medium" },
        { slug: "large", size: "1.25rem", name: "Large" },
        { slug: "xl", size: "2rem", name: "XL" },
      ],
    },
    spacing: { customSpacingSize: true },
    custom: { spacing: spacingCustom },
  },
  styles: {
    typography: {
      fontFamily: `var(--wp--preset--font-family--${fontFamilies[0].slug})`,
      fontSize: "var(--wp--preset--font-size--medium)",
    },
    color: {
      background: "var(--wp--preset--color--white)",
      text: `var(--wp--preset--color--${colorPalette[0].slug})`,
    },
  },
};

const themePath = process.env.THEME_DIR || "./di-theme";
fs.mkdirSync(themePath, { recursive: true });
fs.writeFileSync(path.join(themePath, "theme.json"), JSON.stringify(themeJson, null, 2));

// Scan source HTML for utility classes → safelist
const { execSync } = require("child_process");
let rawClasses = "";
try {
  rawClasses = execSync(
    "grep -roh 'class=\"[^\"]*\"' *.html **/*.html 2>/dev/null || true"
  ).toString();
} catch {}

const wpBuiltins = /^(wp-block|wp-container|alignfull|alignwide|alignnone|has-|is-|entry-|site-|post-)/;
const extractedClasses = [...new Set(
  rawClasses.replace(/class="/g, "").replace(/"/g, " ")
    .split(/\s+/).filter(c => c.length > 1 && !wpBuiltins.test(c))
)].sort();

const tailwindConfig = `const fs = require("fs");
const path = require("path");
const themeJson = JSON.parse(fs.readFileSync(path.join(__dirname, "theme.json"), "utf8"));
const colors = (themeJson.settings.color.palette||[]).reduce((a,{slug,color})=>(a[slug]=color,a),{});
const spacing = themeJson.settings.custom?.spacing || {};
const fonts = (themeJson.settings.typography.fontFamilies||[]).reduce((a,{slug,fontFamily})=>(a[slug]=fontFamily,a),{});
module.exports = {
  content: ["./templates/**/*.html","./parts/**/*.html","./patterns/**/*.php","./*.php"],
  theme: { extend: { colors, spacing, fontFamily: fonts } },
  safelist: ${JSON.stringify(extractedClasses, null, 4)},
  plugins: [],
};
`;

fs.writeFileSync(path.join(themePath, "tailwind.config.js"), tailwindConfig);
console.log("theme.json and tailwind.config.js written");
```

### `convert-html-to-blocks.js`

Reference script for converting source HTML to Gutenberg block markup. See the conversion mappings in Appendix A for the rules this implements.

```javascript
const fs = require("fs");
const path = require("path");

const inventory = JSON.parse(fs.readFileSync(".di-agent/page-inventory.json", "utf8"));
const mediaMap = JSON.parse(fs.readFileSync(".di-agent/media-map.json", "utf8") || "{}");
const WP_BASE = process.env.WP_BASE_URL || "";

function htmlToBlocks(html) {
  html = html.replace(/\s+/g, " ").trim();
  const blocks = [];
  const pattern = /<(section|div|article|header|aside|footer|figure)[^>]*>[\s\S]*?<\/\1>|<(h[1-6]|p|ul|ol|blockquote|hr|img)[^>]*>(?:[\s\S]*?<\/\2>)?/gi;
  let match;
  while ((match = pattern.exec(html)) !== null) {
    const tag = (match[1] || match[2] || "").toLowerCase();
    blocks.push(convertElement(tag, match[0]));
  }
  return blocks.filter(Boolean).join("\n\n");
}

function convertElement(tag, html) {
  const classMatch = html.match(/class="([^"]*)"/);
  const classes = classMatch ? classMatch[1].trim() : "";
  const classAttr = classes ? `,"className":"${classes}"` : "";
  const inner = html.replace(/<[^>]+>/, "").replace(/<\/[^>]+>$/, "").trim();

  if (/^h[1-6]$/.test(tag)) {
    const level = parseInt(tag[1]);
    return `<!-- wp:heading {"level":${level}${classAttr}} -->\n<h${level} class="wp-block-heading${classes ? " " + classes : ""}">${inner}</h${level}>\n<!-- /wp:heading -->`;
  }
  if (tag === "p") return `<!-- wp:paragraph {${classAttr.slice(1) || ""}} -->\n<p${classes ? ` class="${classes}"` : ""}>${inner}</p>\n<!-- /wp:paragraph -->`;
  if (tag === "img") {
    const src = (html.match(/src="([^"]*)"/) || [])[1] || "";
    const alt = (html.match(/alt="([^"]*)"/) || [])[1] || "";
    const filename = path.basename(src);
    const wpId = mediaMap[filename] || 0;
    const wpUrl = wpId ? `${WP_BASE}/wp-content/uploads/${filename}` : src;
    return `<!-- wp:image {"id":${wpId}${classAttr}} -->\n<figure class="wp-block-image"><img src="${wpUrl}" alt="${alt}"/></figure>\n<!-- /wp:image -->`;
  }
  if (tag === "blockquote") return `<!-- wp:quote -->\n<blockquote class="wp-block-quote">${inner}</blockquote>\n<!-- /wp:quote -->`;
  if (tag === "hr") return `<!-- wp:separator -->\n<hr class="wp-block-separator"/>\n<!-- /wp:separator -->`;
  if (tag === "section" || tag === "div" || tag === "article") {
    const innerBlocks = htmlToBlocks(inner);
    return `<!-- wp:group {"layout":{"type":"constrained"}${classAttr}} -->\n<div class="wp-block-group${classes ? " " + classes : ""}">${innerBlocks}</div>\n<!-- /wp:group -->`;
  }
  return `<!-- wp:html -->\n${html}\n<!-- /wp:html -->`;
}

const pageBlocks = inventory.map(page => {
  const blockMarkup = htmlToBlocks(page.bodyHtml || "");
  console.log(`Converted: ${page.slug} (${blockMarkup.length} chars)`);
  return { ...page, blockMarkup };
});

fs.writeFileSync(".di-agent/page-blocks.json", JSON.stringify(pageBlocks, null, 2));
console.log("All pages converted → .di-agent/page-blocks.json");
```

> **Conversion quality note:** This script handles common patterns. For complex layouts (CSS Grid, nested flex, iframes, forms), the agent should inspect the output and manually adjust block markup before POSTing.

### `visual-regression.js`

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
  { name: "desktop", width: 1440, height: 900 },
  { name: "tablet", width: 768, height: 1024 },
  { name: "mobile", width: 390, height: 844 },
];
const DIFF_THRESHOLD = 0.02;

async function screenshotPage(page, url, filePath, viewport) {
  await page.setViewportSize(viewport);
  await page.goto(url, { waitUntil: "networkidle", timeout: 30000 });
  await page.evaluate(() => {
    document.querySelectorAll("[id*=cookie],[class*=cookie],[class*=overlay]")
      .forEach(el => el.remove());
  });
  await page.waitForLoadState("networkidle");
  await page.screenshot({ path: filePath, fullPage: true });
}

function compare(imgAPath, imgBPath, diffPath) {
  const imgA = PNG.sync.read(fs.readFileSync(imgAPath));
  const imgB = PNG.sync.read(fs.readFileSync(imgBPath));
  const width = Math.min(imgA.width, imgB.width);
  const height = Math.min(imgA.height, imgB.height);
  const diff = new PNG({ width, height });
  const numDiff = pixelmatch(imgA.data, imgB.data, diff.data, width, height, { threshold: 0.1 });
  fs.writeFileSync(diffPath, PNG.sync.write(diff));
  const ratio = numDiff / (width * height);
  return { numDiff, ratio, passed: ratio <= DIFF_THRESHOLD };
}

(async () => {
  const browser = await chromium.launch();
  const results = [];
  for (const { label, source, wordpress } of URL_MAP) {
    for (const vp of VIEWPORTS) {
      const slug = label.toLowerCase().replace(/\s+/g, "-");
      const prefix = `${slug}--${vp.name}`;
      const srcPath = path.join(OUT_DIR, `${prefix}--source.png`);
      const wpPath = path.join(OUT_DIR, `${prefix}--wordpress.png`);
      const diffPath = path.join(OUT_DIR, `${prefix}--diff.png`);
      const page = await browser.newPage();
      await screenshotPage(page, source, srcPath, vp);
      await screenshotPage(page, wordpress, wpPath, vp);
      await page.close();
      const r = compare(srcPath, wpPath, diffPath);
      const pct = (r.ratio * 100).toFixed(2);
      console.log(`[${r.passed ? "PASS" : "FAIL"}] ${label} @ ${vp.name}: ${pct}%`);
      results.push({ label, viewport: vp.name, status: r.passed ? "PASS" : "FAIL", diffPercent: pct, srcPath, wpPath, diffPath });
    }
  }
  await browser.close();
  fs.writeFileSync(path.join(OUT_DIR, "report.json"), JSON.stringify(results, null, 2));
  const failures = results.filter(r => r.status === "FAIL");
  console.log(`\nTotal: ${results.length} | Passed: ${results.length - failures.length} | Failed: ${failures.length}`);
  if (failures.length > 0) process.exit(1);
})();
```

---

## References

[1] WordPress Developer Handbook. *Theme Structure*. https://developer.wordpress.org/themes/core-concepts/theme-structure/

[2] WordPress Developer Handbook. *theme.json Reference*. https://developer.wordpress.org/themes/global-settings-and-styles/

[3] WordPress REST API Handbook. *Navigations Endpoint*. https://developer.wordpress.org/rest-api/reference/wp_navigations/

[4] WordPress REST API Handbook. *Template Parts Endpoint*. https://developer.wordpress.org/rest-api/reference/template-parts/

[5] WordPress REST API Handbook. *Global Styles*. https://developer.wordpress.org/rest-api/reference/global-styles/

[6] Tailwind CSS Docs. *Installation with PostCSS (v3)*. https://v3.tailwindcss.com/docs/installation/using-postcss

[7] WordPress Developer Handbook. *Application Passwords*. https://developer.wordpress.org/rest-api/using-the-rest-api/authentication/#application-passwords

[8] WordPress Developer Handbook. *add_editor_style()*. https://developer.wordpress.org/reference/functions/add_editor_style/

[9] WordPress Developer Handbook. *Block Patterns*. https://developer.wordpress.org/themes/features/block-patterns/

[10] WordPress Developer Handbook. *Template Hierarchy*. https://developer.wordpress.org/themes/templates/template-hierarchy/

[11] WordPress REST API Handbook. *Templates Endpoint*. https://developer.wordpress.org/rest-api/reference/templates/
