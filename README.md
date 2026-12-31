# A garden that never wilts ✦

A single-file Three.js + GLSL New Year surprise website: sunset-to-night sky shader, 200,000 wind-swept grass blades, 950 glowing flowers, 120 curl-noise fireflies that morph into a heart and then cursive **"for you"**, ending on a personal message with a **"Wish same to u 💌"** WhatsApp button.

## Run locally

```bash
npm run dev
# open http://localhost:3000
```

No build step or dependencies — `index.html` is completely self-contained (Three.js and fonts load from CDN).

## Background music

The site looks for a song in `audio/hangover.m4a` (`.mp3`, `.wav`, `.ogg` also auto-detected). Drop your file in there and it just works — no code changes needed.

**Getting the audio from a YouTube Short:** YouTube blocks direct downloads, so grab it with one of:
- a browser extension like *YouTube Video Downloader* or *Save from YouTube*
- an online converter (ytmp3, snapinsta, etc.) — pick the **audio/m4a** output
- `yt-dlp -x --audio-format m4a "https://youtube.com/shorts/Rgr-5s1Jj2U"` on your own computer

Then name the file `hangover.m4a` and place it in `audio/`.

How it behaves: browsers block autoplay with sound, so on **mobile the first tap anywhere starts the song** (with a "Tap anywhere to play the song 🎵" hint). On desktop it tries to autoplay; a **♪ 🎵 Music off/on** button (top-left, always above the message card) toggles playback at any time. If no song file is found, the button quietly disappears.

## Edit the surprise

All the personal bits are near the top of the `<script type="module">` in `index.html`:

| Constant | What it changes |
| --- | --- |
| `FINAL_WISH` | The message shown at the end |
| `FINAL_TITLE` | Heading above the message |
| `WA_REPLY` | Prefilled text on the WhatsApp button |
| `DURATION` | Seconds of animation before the message (default `20`) |
| `#waBtn` href | Add a phone number like `https://wa.me/91XXXXXXXXXX?text=` to open one specific chat |

## Push to GitHub

```bash
git init
git add .
git commit -m "Add New Year garden surprise"
git remote add origin https://github.com/<you>/<repo>.git
git branch -M main
git push -u origin main
```

## Deploy to Vercel

**Option A — Dashboard (easiest):** Import the GitHub repo at [vercel.com/new](https://vercel.com/new). Vercel auto-detects the static `index.html` at the root — just click **Deploy**.

**Option B — CLI:**

```bash
npm run deploy
```

## Optional: auto-deploy on every GitHub push

Add these repository secrets in GitHub → Settings → Secrets and variables → Actions:
`VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` (from `npx vercel link` and your Vercel account settings). The included workflow at `.github/workflows/deploy.yml` will then deploy every push to `main`.
