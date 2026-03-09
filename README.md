# AI Styler — Outlook Add-in

Rewrite your emails in the voice of Ryan Reynolds, Mark Carney, George R.R. Martin,
or Neil deGrasse Tyson — directly inside Outlook's compose window.

---

## How It Works

- A task pane opens beside your compose window
- You pick a writing style (or type your own)
- Click **Rewrite Email** — Claude rewrites your draft
- Review the result, then **Accept**, **Decline**, or **Rewrite** again

No backend needed. The Claude API is called directly from the task pane.

---

## Setup (One-Time)

### Step 1 — Fork & Enable GitHub Pages

1. Fork this repo to your GitHub account
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder `/`
4. Your add-in will be live at: `https://YOUR-USERNAME.github.io/outlook-ai-styler/`

### Step 2 — Update the Manifest

Open `manifest.xml` and replace every instance of `YOUR-USERNAME` with your actual
GitHub username. There are 5 places to update (icon URLs + taskpane URL).

### Step 3 — (Optional) Add Icons

Drop 3 PNG files into an `/assets` folder:
- `icon-16.png` (16×16 px)
- `icon-32.png` (32×32 px)  
- `icon-80.png` (80×80 px)

Or remove the icon references from the manifest — Outlook will use a default.

### Step 4 — Sideload the Add-in into Outlook

#### Outlook Desktop (Windows/Mac)
1. Open Outlook → New Email (compose window)
2. Click **Get Add-ins** (or **Store**) in the ribbon
3. Click **My Add-ins** → **Add a custom add-in** → **Add from file…**
4. Select your `manifest.xml`
5. Done — the **AI Styler** button will appear in your compose ribbon

#### Outlook Web (OWA)
1. Go to [outlook.office.com](https://outlook.office.com)
2. New Email → click **···** (More options) → **Get Add-ins**
3. **My Add-ins** → **Add a custom add-in** → **Add from URL**
4. Paste: `https://YOUR-USERNAME.github.io/outlook-ai-styler/manifest.xml`

---

## Usage

1. Open a new compose window in Outlook
2. Write your email (or even just a rough draft / bullet points)
3. Click **AI Styler** in the ribbon → the task pane opens on the right
4. Click the ⚙ gear icon → paste your Anthropic API key → Save
5. Select a persona (or type a custom style)
6. Click **✦ Rewrite Email**
7. Review the preview → **Accept** to replace your draft, **Decline** to discard,
   or **↻ Rewrite** to try again

---

## Getting an Anthropic API Key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign in → **API Keys** → **Create Key**
3. Copy the key (starts with `sk-ant-...`)
4. Paste it into the ⚙ settings panel in AI Styler

The key is stored only in your browser session memory — it's never sent anywhere
except directly to `api.anthropic.com`.

---

## Files

```
outlook-ai-styler/
├── manifest.xml      ← Install this into Outlook
├── taskpane.html     ← The full add-in UI + logic
├── commands.html     ← Required stub (no UI)
└── assets/
    ├── icon-16.png
    ├── icon-32.png
    └── icon-80.png
```

---

## Local Development / Testing

You can test without GitHub Pages using a local HTTPS server:

```bash
# Install a simple local SSL server
npx office-addin-dev-certs install
npx http-server . --ssl --port 3000
```

Then update `manifest.xml` URLs to `https://localhost:3000/...` and sideload locally.

---

## Personas

| Style | Vibe |
|---|---|
| **Ryan Reynolds** | Witty, self-aware, disarmingly funny |
| **Mark Carney** | Authoritative, measured, intellectually precise |
| **George R.R. Martin** | Rich narrative, dramatic weight, vivid detail |
| **Neil deGrasse Tyson** | Cosmic curiosity, scientifically grounded |

Or type any custom style in the text input — e.g. *"terse military briefing"* or
*"friendly startup founder"*.
