# 🏠 House at Treasure Hill Farm — Build Journal

A mobile-first PWA (Progressive Web App) photo and video timeline for sharing your build with family.

---

## 📁 File Structure

```
house-at-treasure-hill-farm/
├── index.html          ← The entire app (open this in a browser)
├── manifest.json       ← PWA config (app name, icon, colors)
├── sw.js               ← Service worker (enables offline/install)
├── media.json          ← YOUR CONTENT — edit this to add photos/videos
├── icons/
│   ├── icon-192.png    ← App icon (home screen)
│   └── icon-512.png    ← App icon (splash screen)
└── media/              ← PUT YOUR PHOTOS AND VIDEOS HERE
    ├── 001.jpg
    ├── 002.jpg
    ├── 003.mp4
    ├── 003_thumb.jpg   ← Video thumbnail (optional but recommended)
    └── ...
```

---

## ✏️ STEP 1 — Add Your Photos & Videos

1. **Rename your files** to match the IDs in `media.json`:
   - Photos: `001.jpg`, `002.jpg`, `003.jpg` ... `052.jpg`
   - Videos: `003.mp4`, `006.mp4` ... (check `media.json` for which IDs are videos)
   - Video thumbnails (optional): `003_thumb.jpg`, `006_thumb.jpg` ...

   > **Tip:** You can also keep your own filenames — just update the `"src"` fields
   > in `media.json` to match. For example: `"src": "media/IMG_4521.jpg"`

2. **Place all files** in the `media/` folder.

---

## ✏️ STEP 2 — Edit `media.json`

Open `media.json` in any text editor (Notepad, TextEdit, VS Code) and update each entry:

```json
{
  "id": "001",
  "type": "image",          ← "image" or "video"
  "src": "media/001.jpg",   ← path to your file
  "date": "2025-01-06",     ← actual date (YYYY-MM-DD format)
  "caption": "Your caption here",
  "tags": ["site-prep", "panorama"]
}
```

### Available Tags
| Tag | What it means |
|-----|--------------|
| `heavy-equipment` | Any big machine on site |
| `excavator` | Excavator/backhoe |
| `bulldozer` | Bulldozer/dozer |
| `dump-truck` | Dump trucks |
| `crane` | Crane (any type) |
| `compactor` | Compactor/roller |
| `concrete-truck` | Concrete mixer/ready-mix truck |
| `concrete-pump` | Concrete pump boom truck |
| `site-prep` | Land clearing, grading, staking |
| `excavation` | Digging the hole |
| `foundation` | All foundation work |
| `footings` | Footing pours |
| `slab` | Concrete floor slab |
| `framing` | Wall and floor framing |
| `roofing` | Roof shingles/structure |
| `windows` | Window installation |
| `plumbing-rough` | Rough plumbing |
| `electrical-rough` | Rough electrical |
| `panorama` | Wide/overview shots |
| `milestone` | ⭐ Key moments — shown with star badge |
| `delivery` | Material deliveries |
| `progress-shot` | General progress documentation |

Feel free to add your own tags — just add them to the `tags` array and optionally
add a filter button in `index.html` (look for `id="filterBar"` section).

### Adding a Video Entry
```json
{
  "id": "003",
  "type": "video",
  "src": "media/003.mp4",
  "poster": "media/003_thumb.jpg",   ← optional thumbnail image
  "date": "2025-01-08",
  "caption": "Bulldozer pushing through the tree line!",
  "tags": ["bulldozer", "heavy-equipment", "land-clearing"]
}
```

---

## 🚀 STEP 3 — Deploy to GitHub Pages

### First-time setup (do this once)

1. **Create a GitHub account** at https://github.com if you don't have one.

2. **Create a new repository:**
   - Go to https://github.com/new
   - Name it: `treasure-hill-farm` (or anything you like)
   - Set it to **Public**
   - Click **Create repository**

3. **Upload your files:**
   - On your new repo page, click **"uploading an existing file"** (or drag & drop)
   - Drag the entire contents of this folder into the upload area:
     - `index.html`
     - `manifest.json`
     - `sw.js`
     - `media.json`
     - The `icons/` folder
     - The `media/` folder (with all your photos/videos)
   - Scroll down, click **Commit changes**

   > ⚠️ **GitHub file size limit:** Individual files must be under 25MB.
   > For large videos (>25MB), see the "Large Video Files" section below.

4. **Enable GitHub Pages:**
   - Go to your repo → **Settings** → **Pages** (left sidebar)
   - Under "Source", select **Deploy from a branch**
   - Branch: **main**, Folder: **/ (root)**
   - Click **Save**
   - Wait ~2 minutes, then your site will be live at:
     `https://YOUR-USERNAME.github.io/treasure-hill-farm/`

5. **Share the link** with your sister! She can open it on any phone browser.

---

### Adding New Photos Later

1. Go to your GitHub repository
2. Click **Add file** → **Upload files**
3. Upload the new photo/video into the `media/` folder
4. Then click on `media.json`, click the **pencil ✏️ edit button**
5. Add a new entry at the bottom of the array (before the final `]`)
6. Click **Commit changes**
7. The site updates automatically in ~1 minute

---

## 📱 Installing as an App (for your sister)

When your sister opens the link on her phone:

**iPhone (Safari):**
1. Tap the **Share** button (box with arrow)
2. Scroll down and tap **"Add to Home Screen"**
3. Tap **Add**

**Android (Chrome):**
- A banner will appear automatically: tap **"Install"**
- Or: tap the 3-dot menu → **"Add to Home screen"**

The app will appear on their home screen with the house icon and work like a native app!

---

## 🎬 Large Video Files (>25MB)

GitHub has a 25MB file size limit. For large videos, upload them to:

**Option A — Amazon Photos (you already use this!):**
- Upload videos to your existing album
- Change the `"src"` in media.json to the direct video URL

**Option B — Cloudflare R2 (free, fast):**
- Sign up at https://cloudflare.com
- Create an R2 bucket, upload videos
- Use the public R2 URL as the `"src"` value

**Option C — Google Drive:**
- Upload video, get shareable link, convert to direct link format:
  `https://drive.google.com/uc?export=download&id=FILE_ID`

---

## 🔧 Customization

### Update the build progress percentage
In `index.html`, find this line and change `50%` to your current progress:
```html
<div class="progress-pct">50%</div>
```
And update the fill width in the CSS:
```css
.progress-fill { width: 50%; }   ← change both occurrences
```

### Add a new filter button
In `index.html`, find the `id="filterBar"` div and add:
```html
<button class="tag-btn" data-tag="your-tag">
  <span class="emoji">🔨</span> YOUR TAG
</button>
```

### Change the project name
Search and replace `House at Treasure Hill Farm` in `index.html` and `manifest.json`.

---

## 🛠️ Testing Locally

You need a local server to test (browsers block file:// for security).

**Option A — Python (if installed):**
```bash
cd house-at-treasure-hill-farm
python3 -m http.server 8080
# Open http://localhost:8080
```

**Option B — VS Code:**
Install the "Live Server" extension, right-click `index.html` → **Open with Live Server**

---

## 📊 Current Media Count: 52 items across 4 months

The `media.json` template is pre-loaded with 52 entries spanning a typical
house build timeline (site prep → excavation → foundation → framing → roofing).
Update each entry with your actual dates, captions, and file names.
