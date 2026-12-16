# Paglu's Universe ✦

A personalised, interactive cosmic birthday website — seven clickable stars, a
memory gallery, a locked secret letter, and a cinematic final surprise.

**One file does everything:** `index.html` (HTML + CSS + JavaScript, no build step,
no frameworks, no paid services). Works on Android Chrome and desktop.

---

## ▶️ Preview it right now

Double-click `index.html`, or serve the folder:

```bash
cd paglus-universe
python -m http.server 8000
# then open http://localhost:8000
```

## 🌌 How the experience flows

1. **Cinematic intro** — starfield, glowing planet with orbital rings,
   "Paglu ✦", and the **ENTER YOUR UNIVERSE ✧** button.
2. **The Galaxy** — tap all **7 glowing stars** (reason, memory, your magic,
   secret, promise, wish, always). Progress (`3 of 7`) is tracked and saved
   on her phone, so closing the page doesn't lose her place.
3. **Our Memories** — photo gallery with purple-glow frames. Tap **＋ Photo**
   on any frame to put your own picture there.
4. **Secret Letter** — stays locked (its text isn't even on the page) until
   all 7 stars are opened, then animates open.
5. **Final Surprise** — full-screen cinematic reveal:
   *"A universe can be endless... But my choice will always be you. ❤️"*

Music toggle (bottom-right) never autoplays sound — it starts only when tapped.

---

## ✏️ Personalise it (only edit ONE place)

Open `index.html`, scroll to the block marked
**`✦ PAGLU'S UNIVERSE — EDIT EVERYTHING PERSONAL HERE`**. Everything lives there:

| What | Where in CONFIG |
|---|---|
| Her name | `herName` |
| The 7 star messages | `stars[]` — title + text for each |
| Photos | `photos[]` — `src`, `caption`, `date` |
| The secret letter | `letter[]` (one paragraph per line) + `letterSignOff` |
| Final surprise lines | `finale.line1/2/3`, `finale.motto` |
| Background song | `musicUrl` (see below) |

> ⚠️ The star/letter texts are loving placeholders — **replace the
> `[bracketed]` bits with your real reasons, memories and inside jokes**
> before sending her the link. Nothing personal was invented for you.

### Photos — permanent, hosted version
The demo pictures are star photos. Tap **＋ Photo** and yours will show on that
device instantly, but for the *hosted* link everyone sees the same pictures:

1. Put your photos in the same folder as `index.html` (e.g. `photo1.jpg` …).
2. In CONFIG set e.g. `{ src: "photo1.jpg", caption: "Our first trip", date: "June 2025" }`.
3. Or paste any image URL / base64. Full web links work too.

### Music — your romantic song
- `musicUrl: ""` (default) → soft ambient tones generated in the browser. Always works, no file needed.
- Or set `musicUrl: "our-song.mp3"` with the MP3 in the same folder, or a full URL.
  Use a song you have the rights to use (your own recording, or a royalty-free track).
  The toggle then plays/pauses your song instead.

### Reset her progress (e.g. to test again)
On her phone's browser console, or simply clear that site's data:
`localStorage.clear()` then reload. (Devs: keys are `paglu_opened_stars`,
`paglu_letter_opened`, `paglu_photo_N`.)

---

## 🚀 Put it online — free, public HTTPS link (pick one)

### Option A · Netlify Drop (fastest, ~1 minute)
1. Go to **app.netlify.com/drop**
2. Drag the whole `paglus-universe` folder onto the page.
3. Done — you get a link like `your-site.netlify.app`. Send it to Paglu. 📲

### Option B · GitHub Pages
1. Create a free repo (e.g. `paglus-universe`) and upload `index.html`
   (plus any photos / MP3 you referenced).
2. Repo **Settings → Pages → Source: Deploy from branch → `main` / `/ (root)` → Save**.
3. Your link: `https://<username>.github.io/paglus-universe/` 🎉

### Option C · Cloudflare Pages
1. **dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets**
2. Upload the folder/zip → Deploy. You get a `*.pages.dev` HTTPS link.

No app, no install, no login for her — she just taps the link.

---

## ✅ Already handled for you

- Mobile-first responsive layout; big touch targets for every star/button
- Twinkling + shooting stars, nebula clouds, planet orbits, constellation lines
- Smooth scroll, modal + letter-unlock + finale animations
- `prefers-reduced-motion` respected (calm/static mode)
- Keyboard support: Tab to a star, Enter to open, Esc to close
- Screen-reader labels, progress announcements, visible focus outlines
- Lightweight: one canvas animation loop, no heavy libraries — kind to mid-range Android phones
- Letter text is injected into the page **only after unlocking**

## 💜 Project motto

> “Out of all the places in this endless universe, my favourite place is wherever you are.”
