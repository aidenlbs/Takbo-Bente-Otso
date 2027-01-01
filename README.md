# Takbo, Bente Otso! (Fun Run 2027 sample site)

A static multi-page website for the Batch 2028 (PSHS-MC) fun run, styled as **liquid glass × Frutiger Aero** to match the brand kit. It's plain HTML, CSS and JavaScript, with no build step and nothing to install.

## Run it locally in VS Code

Pick **one** of these:

**A. Live Server extension (easiest)**
1. Open this folder in VS Code (`File → Open Folder…`).
2. Install the **Live Server** extension (by Ritwick Dey).
3. Right-click `index.html` and choose **Open with Live Server**. It opens at `http://localhost:5500`.

**B. Node (built-in server, no packages)**
1. Install Node.js if you don't have it (nodejs.org).
2. In the VS Code terminal (`` Ctrl+` ``), run:
   ```
   npm start
   ```
   or `node server.js`, then open **http://localhost:5500**.
   To use another port, run `PORT=3000 node server.js` (on Windows PowerShell: `$env:PORT=3000; node server.js`).

**C. Python**: `python -m http.server 5500`

> An internet connection is needed for the fonts (loaded from Google Fonts).

## Pages

| File | Page |
|---|---|
| `index.html` | Home: hero, countdown, race cards, cause, schedule teaser |
| `races.html` | Races & Fees: tabs for fees, inclusions, course maps, rules |
| `race-day.html` | Race Day: full schedule timeline, kit claiming, reminders |
| `about.html` | About, cause, organizers, sponsors |
| `faq.html` | Searchable FAQ |
| `register.html` | **Mock** 5-step registration wizard with live bib preview |

## Where to edit things

- **Event info, categories, prices, slots, schedule, contacts, socials** → `assets/js/data.js`.
  Anything set to `null` shows a yellow **TBA** tag, so filling in a value updates every page at once.
  - Prices: `prices: { early: 499, regular: 599, late: 699 }`
  - Slots: `slots: 300, slotsLeft: 120` (the blue progress bar fills itself)
  - Venue / deadline: `event.venue`, `event.registrationDeadline`
- **Navigation, header & footer** → top of `assets/js/main.js` (`NAV`) and the header/footer templates in that file. They're shared by every page.
- **Colors & fonts** → `:root` at the top of `assets/css/style.css`.
- **Page copy** → directly in each `.html` file.
- **Images** → `assets/img/` (cut from the brand kit PDF).

### Placeholders to replace
- The cause **"Project Lab-in-a-Box"** is made up (`data.js → cause`, plus copy in `index.html` / `about.html`).
- Contact details and socials for Bea Moritcho and Robbie Magsino.
- Payment account details (GCash number, bank account), plus waiver text, in `register.html`.
- Inclusions, size chart, course maps, kit claiming, age ranges for the kids' categories.

### Using the real SCR-N Seven Tight font
Pixelify Sans stands in for it right now. When you have the font file:
1. Put it in `assets/fonts/` (e.g. `SCRN-SevenTight.woff2` or `.ttf`).
2. Add this at the top of `style.css`:
   ```css
   @font-face { font-family: "SCR-N Seven Tight"; src: url("../fonts/SCRN-SevenTight.woff2") format("woff2"); font-display: swap; }
   ```
3. Change `--f-body` in `:root` to `"SCR-N Seven Tight", "Pixelify Sans", monospace`.

### Connecting the real registration form
`assets/js/register.js → finish(data)` receives all form fields as an object (it also logs them to the browser console). Replace its body with your real submit, e.g. a `fetch()` to your backend, a Google Apps Script, or Formspree. Or simply link the Register buttons to an external platform instead.

## Deploying
It's a static folder, so drag-and-drop it onto Netlify, push it to GitHub Pages, or upload it to any web host. No build command is needed; the publish directory is the folder root.

## Fun stuff built in
Clickable bubbles to pop (with achievements), a road-and-shoe scroll progress bar, swimming goldfish, a cursor sparkle trail, a mascot that talks when clicked, tilt and shine on cards, a dodging "Maybe later" button in the home popup, draggable retro windows, an installer-style submit animation, and a live race bib that updates as you type.
All motion switches off for visitors who've set "reduce motion" on their device.
