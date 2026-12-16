# Ameena Nisri &amp; Ahsanudheen — Wedding Invitation

Digital wedding invitation website. Six full-screen pages, built on the artwork you supplied.
Plain HTML + CSS + JavaScript — no build step, no npm install, no backend required.

```
index.html      the whole site (design + config + logic)
img/            the six page artworks (WebP, ~1.1 MB total)
vercel.json     caching rules
```

---

## Pages

| # | Page | What it is |
| --- | --- | --- |
| 1 | Greeting | Your golden-butterfly artwork + "scroll down" |
| 2 | Invitation | Your couple artwork |
| 3 | Wedding Ceremony | Date, time, venue + **Get Directions** and **Save the Date** buttons |
| 4 | Counting Days | Live countdown inside the burgundy oval |
| 5 | Send a wish | Wish form; every wish appears instantly in the slider below |
| 6 | See you there! | Closing blessing + Surah Ar-Rum 30:21 |

---

## Edit the details

Open `index.html`, scroll to the bottom, find the `CONFIG` block inside `<script>`:

```js
var CONFIG = {
  coupleShort:   "Ameena & Ahsanudheen",
  venue:         "Atland Convention Centre, Kakkancheri, Pulparambu, Kerala",
  directionsUrl: "https://maps.app.goo.gl/f3hNuDYpiVi7hAem9",
  startIso:      "2027-01-16T11:00:00+05:30",
  endIso:        "2027-01-16T15:00:00+05:30",
  wishesApi:     "",
  audioSrc:      "",
  audioVolume:   0.35
};
```

Date, time, venue, map link — ellam ivide maathram maatiyaal mathi.

### Replacing a page artwork

Drop the new file into `img/` with the same name (or change the path in the matching
`#p1 { --bg: url('img/...') }` rule near that page's markup).

---

## Wishes — two modes

**Default (`wishesApi: ""`)** — a guest's wish appears in the slider immediately and is saved
in that guest's own browser. Nobody else sees it. Good for testing.

**Shared (recommended before you send the link out)** — all guests see all wishes. Free, 5 minutes:

1. [console.firebase.google.com](https://console.firebase.google.com) → **Add project** (no billing needed).
2. Left menu → **Build → Realtime Database** → **Create Database** → choose a location →
   start in **test mode**.
3. Copy the database URL shown at the top, e.g.
   `https://ameena-wedding-default-rtdb.asia-southeast1.firebasedatabase.app`
4. Paste it into `CONFIG.wishesApi` and redeploy.

Wishes are then stored under `wishes/` in that database and refresh for everyone every 20 seconds.
Firebase console-il poyi ethelum wish delete cheyyanum pattum.

**Note on test mode:** test-mode rules expire after 30 days and allow anyone with the URL to
write. Before the wedding, set the rules to:

```json
{ "rules": { "wishes": { ".read": true, ".write": "!data.exists()" } } }
```

This lets anyone add a wish but nobody edit or delete existing ones.

---

## Background music

`audioSrc` is empty, so the audio button stays hidden. To switch it on, put a file at
`audio/nasheed.mp3` and set `audioSrc: "audio/nasheed.mp3"`. Use a track you have the right to use.

---

## After deploying: fix the WhatsApp preview link

`img/og-preview.jpg` is the picture that shows when the link is shared on WhatsApp, Facebook
or Instagram. WhatsApp needs the **full** address, so once you know your live URL, open
`index.html` and change these two lines:

```html
<meta property="og:image" content="https://YOUR-SITE.vercel.app/img/og-preview.jpg">
<meta name="twitter:image" content="https://YOUR-SITE.vercel.app/img/og-preview.jpg">
```

Deploy cheythathinu shesham ee randu line maathram maattiyaal mathi. Push cheythu 1 minute
kazhinju WhatsApp-il link ayachu nokkuka.

---

## Deploy to Vercel

**Drag and drop (fastest)**

1. Go to [vercel.com/new](https://vercel.com/new).
2. Drag this whole folder onto the page.
3. Framework preset: **Other**. No build command. Output directory: leave empty.
4. **Deploy** → you get a `*.vercel.app` link in under a minute.

**From GitHub**

```bash
git init
git add .
git commit -m "Ameena & Ahsanudheen — Wedding invitation"
git branch -M main
git remote add origin https://github.com/<your-username>/ameena-nikah.git
git push -u origin main
```

Then vercel.com/new → **Import** the repo → Framework preset **Other** → Deploy.
Every `git push` after that redeploys automatically.

**From the terminal**

```bash
npm i -g vercel
vercel --prod
```

**Custom domain** — Vercel project → *Settings → Domains*.

No environment variables are needed.

---

## Testing locally

Open `index.html` in a browser, or:

```bash
python3 -m http.server 8080
# http://localhost:8080
```
