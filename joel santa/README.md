# ClausFundMe — Indie Christmas Comeback

> *"When the North Pole won't, the internet might."*

**ClausFundMe** is a single-file, satirical GoFundMe/Kickstarter parody web application built in [index.html](index.html). After 1,700+ years of service, Nicholas "Santa" Claus has been laid off by **Santa Inc.** ("pivoting to drone-based joy delivery"), had his sleigh repossessed, and is crowdfunding his **Indie Christmas** comeback from his mom's basement.

---

## How to Run

No build tools, package managers, or backend servers are required.

### Option 1: Open Directly in a Browser
1. Navigate to the project folder (`c:\Users\anant\Downloads\joel santa`).
2. Double-click `index.html` (or drag it into Chrome, Edge, Firefox, or Safari).
3. An internet connection is recommended so the CDN fonts, Tailwind script, Lucide icons, and `canvas-confetti` load—though an embedded `<style>` stylesheet ensures the full layout and styling work even offline.

### Option 2: Serve Locally (Optional)
Run a quick static HTTP server in PowerShell from the project directory:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## Features & Page Breakdown

### 1. Sticky Navigation Bar
- **Brand & Tagline:** `ClausFundMe` logo with *"When the North Pole won't, the internet might"*.
- **Live Comment Search (`#comment-search` / `#comment-search-mobile`):** Typing filters backer comments by name, role, or message and automatically switches to the **Backer Comments** tab.
- **Goodwill Wallet Pill (`#wallet-pill`):** Displays your live balance (starts at `$500.00 Goodwill Coins`) with an **`+ Add`** button to mint more funds anytime.

### 2. Interactive Editorial Hero Diorama (`#hero-diorama`)
- **4-Layer Mouse Parallax:** Moving your cursor across the room shifts background walls, window props, Nicholas, and foreground items at different depths (automatically disabled when `prefers-reduced-motion: reduce` is enabled).
- **Animated Details:** Falling snow outside the paned window, warm lamp glow, draped fairy lights, and rising ramen steam.
- **6 Clickable Hotspots** (tracked by the `0/6` discovery counter in the top-right pill):
  1. **Studio Window:** Triggers a **Santa Inc. Delivery Drone** (`#santa-inc-drone`) flyby dropping a 10% off gift card.
  2. **Joy Leader Plaque:** Reveals how 1,700+ years of service were replaced by a Q4 cron job.
  3. **Repo Notice Flyer:** Shows North Pole Impound Lot #9 details with a **"Bail Out Rudolph ($500)"** shortcut.
  4. **Nicholas ("Santa"):** Cycles through 3 floating speech-bubble quotes (`#santa-bubble`).
  5. **Spicy Instant Ramen:** Triggers a `+10 Morale, -5 Sodium Tolerance!` toast and a **"Send Survival Pack ($2)"** shortcut.
  6. **Pink "FIRED" Slip:** Includes a **"Read Full HR Email"** button that switches to *The Story* tab and scrolls to Exhibit A.

### 3. Organizer Bar & Tabbed Content
- **Organizer Card:** Features *Nicholas Claus • Former Chief Joy Officer*, residing at *Mom's Basement, South of the Circle*.
- **Tab 1 — The Story:** Displays **Exhibit A: Termination Notice** from *Santa Inc. HR* (`synergy@santainc.io`) followed by Nicholas's Indie Christmas pitch.
- **Tab 2 — Stretch Goals:** Vertical roadmap (`$100` Garage Sale of Extra Velvet Belts, `$500` Wi-Fi for Santa's Twitch Stream, `$2,000` Used 2004 Honda Civic painted red) that dynamically unlocks as `totalRaised` passes each milestone.
- **Tab 3 — Backer Comments:** Pre-populated with comments from *Barnaby - Senior Toy QA*, *Rudolph_Official*, *Mrs. Claus*, and *Grinch_Investments*. New donations prepend immediately at the top.

### 4. Sticky Funding Sidebar & Reward Tiers
- **Live Funding Card:** Starts at `$47.50 raised of $10,000 goal`, `14 Donors`, and `3 Days left before rent` with an animated emerald progress bar (`#02A95C`).
- **Donate Goodwill Coins (`#donation-modal`):**
  - Supports quick preset amounts (`$2`, `$15`, `$50`, `$150`, `$500`) or any custom amount.
  - Validates against your remaining wallet balance (shows *"Easy there, Scrooge's opposite. You're as broke as Santa now!"* if you exceed it).
  - Deducts from your wallet, updates the progress bar and donor count, prepends your comment, fires `canvas-confetti`, and shows a toast notification.
- **Top Up Goodwill Wallet (`#wallet-modal`):** Accessible from the navbar **`+ Add`** button or the **`+ Add cash`** link inside the donation modal, with `+$25`, `+$100`, `+$250`, `+$500` presets and custom input.
- **Share Campaign:** Copies `https://clausfundme.com/c/indie-christmas-pls-help` to the clipboard and displays a toast.
- **5 Clickable Reward Tiers:**
  - `$2` — *The Survival Pack*
  - `$15` — *Duct Tape & Cardboard*
  - `$50` — *UberPool for One*
  - `$150` — *Reindeer Chow (Bulk)*
  - `$500` — *Bail Out Rudolph*
- **Easter Egg (`Report Campaign`):** Opens `#report-modal` with a **Naughty List Alert**: *"Nice try, Santa Inc. Legal Team. You've been permanently added to the Naughty List."*

---

## Tech Stack & Persistence
- **Single-File Architecture:** Pure HTML, CSS, and vanilla JavaScript in [index.html](index.html).
- **CDN Libraries:**
  - Tailwind CSS (`https://cdn.tailwindcss.com`) + complete embedded CSS fallback
  - Lucide Icons (`https://unpkg.com/lucide@latest`)
  - Google Fonts (`Inter` & `Plus Jakarta Sans`)
  - `canvas-confetti` (`https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js`)
- **State Persistence (`localStorage`):** Saves `wallet`, `totalRaised`, `donorCount`, and `comments` under the key `clausfundme_state_v1`. Click **Reset Demo** in the footer at any time to restore the initial state (`$500.00` wallet, `$47.50` raised, `14` donors, and the 4 default comments).
