# FRAME7X — Portfolio & Commission Website

A self-contained website with real portfolio videos. No build tools needed.

## Files
```
index.html
assets/
  videos/   → your 6 real work clips
  img/      → poster thumbnails for each clip (auto-extracted frames)
```
Keep this folder structure intact when you upload — `index.html` refers to
the videos/images with relative paths like `assets/videos/3d-sakura-grove.mp4`.

## Deploy to GitHub Pages (2 minutes)
1. Create a new repo on GitHub (e.g. `frame7x-site`).
2. Upload the **whole outputs folder contents** — `index.html` AND the `assets` folder — to the root of the repo.
3. Go to **Settings → Pages**.
4. Under "Build and deployment", set **Source: Deploy from a branch**, branch **main**, folder **/ (root)**.
5. Save. Your site goes live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## What's in the site now
- **3D Works**: Sakura Grove, Backstreet Bloom (your two 3D render clips)
- **Product Animation** (new section, added to nav): Pulse Phone Reveal, Just Do — Sneaker Drop, Built for Speed — Gaming Mouse
- **Motion Design**: Not Crying — Kinetic Type
- **Music Videos**: set to "Coming Soon" as requested
- **Palette**: black & white throughout, with sakura-pink petals as the one accent color
- **Commission form**: sakura petals fall inside the form card while it's on screen; submitting opens a popup that says *"FRAME7X will contact you as soon as possible"* and also drafts an email to frame7xwork@gmail.com

## What to customize before launch
- Titles/descriptions for each piece are in the `works3d`, `productWorks`, and `motionWorks` arrays near the top of the `<script>` tag — edit freely.
- **PayPal link**: search `paypal.me/frame7x` in the footer and swap in your real link.
- **Social links**: `IG` / `X` / `YT` / `AS` icons in the footer currently point to `#` — add your real profile URLs.
- **Pricing**: the `commissionTypes` array holds starting prices, deliverables, and timelines per commission type.

## Notes
- Fully responsive, keyboard-accessible, and respects `prefers-reduced-motion` (disables petals/embers for users who prefer reduced motion).
- Videos autoplay muted/looped as thumbnails; clicking a card opens a modal where they play with sound.
