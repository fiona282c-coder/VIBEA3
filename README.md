# VIBEA

VIBEA is a GitHub-Pages-friendly bilingual beauty web app prototype with real camera capture and client-side face landmark analysis.

## Features

- Camera capture + upload
- On-device face landmark analysis with MediaPipe Face Landmarker
- Approximate symmetry, proportions, bone/jaw, visible skin-tone evenness and feature-harmony scores
- Makeup Top 1 recommendation
- 8 makeup styles with the requested finish tips
- Makeup tutorials with external links
- Simple virtual lipstick/blush try-on
- After-makeup image check
- Personal makeup bag + compatible-look matching
- Semi-automatic makeup bag photo intake (user confirms categories to avoid false brand recognition)
- Product filters by budget, style, skin type and category
- Outfit recommendations with official brand links
- Product reviews with obvious sponsored-content heuristics
- Learning/progress tracking
- Beauty ingredient/safety news links
- Chinese / English switch
- Local-only storage for progress, bag and reviews

## Privacy / important limitation

This GitHub Pages version does **not** upload photos to a VIBEA server. Photos are processed in-browser. Analysis reports, progress, reviews and bag contents use `localStorage`; the original face photo is not persisted after refresh.

Face scores are image-based 2D estimates and are **not** biometric identification, medical diagnosis, or an objective measure of attractiveness. Golden-ratio references are approximate only.

## Run locally

Because the face analysis module loads an ES module and model assets, use a local web server rather than opening `index.html` with `file://`.

```bash
cd vibea-web
python3 -m http.server 8000
```

Then open:

`http://localhost:8000`

Camera access works on `localhost` and HTTPS. GitHub Pages uses HTTPS, so camera access is supported there.

## Publish on GitHub Pages

1. Copy all files in this folder into your `glowly-web` repository (you can keep that repository name even though the brand is now VIBEA).
2. Commit and push to `main`.
3. Repository → Settings → Pages.
4. Source: `Deploy from a branch`.
5. Branch: `main`, folder: `/ (root)`.
6. Save.

Your current repo URL would normally publish to:

`https://fiona282c-coder.github.io/glowly-web/`

## Files

- `index.html` — app structure
- `style.css` — responsive editorial UI
- `data.js` — looks, products, outfits, news, translations
- `face-analysis.js` — MediaPipe face analysis logic
- `script.js` — navigation, camera, try-on, filters, reviews, progress, localStorage

## External services

Face landmarks load the MediaPipe model from Google/CDN at runtime. If the user is offline or the CDN is blocked, face analysis will not run.

## V3 additive upgrades (existing features preserved)
- Makeup bag now includes photo-based starting shade suggestions and official product links.
- Outfit page uses a Pinterest-like masonry layout with clickable product hotspots on images.
- Outfit recommendations are prioritized from the user's recent makeup style.
- Makeup tutorial cards now open playable Vimeo videos inside VIBEA (no YouTube redirect).
- Tutorial modal supports comments, result-photo sharing, and Web Share API.
- Shade matching is explicitly labeled as a photo-based starting estimate and should be confirmed with official try-on/in-store matching.


## VIBEA3 Complete Pinterest Edition
- Restores tutorial video modal, comments and result sharing.
- Keeps makeup, celebrity looks, reviews, shopping, bag, face analysis and bilingual UI.
- Adds mobile wardrobe entry and Pinterest-style two-column fashion feed with item hotspots and saved pins.


## V3 fix
- Outfit makeup-match badges are now tappable.
- Tapping a match sets the corresponding makeup as the recent style and jumps to that makeup card.
- The top makeup recommendation pill is also tappable.

## V4 fixes
- Replaced the broken Clean Fit makeup image with a stable image source.
- Added automatic fallback images for makeup, celebrity and outfit cards.
- Removed clothing-image hotspot annotations from the Pinterest wardrobe feed.
- Kept makeup-match buttons, save-heart buttons and product links below cards.


## V5 — Endless Pinterest-style wardrobe
- Expanded the built-in wardrobe pool to roughly 35–40 outfit ideas across Korean, Clean, Japanese, French, Editorial, Thai and Y2K.
- Added automatic infinite scrolling with IntersectionObserver.
- The next batch loads automatically before the user reaches the bottom.
- After all built-in outfits are shown, the feed reshuffles and continues, so the static GitHub Pages experience has no visible end.
- Existing makeup matching, saved-heart buttons and product links are preserved.
- Clothing hotspot annotations remain removed.


## V6 — Clean Pinterest feed
- The masonry feed is now image-first, like Pinterest.
- Outfit cards no longer show titles, descriptions or product links under every image.
- Tap an outfit image to open a detail modal.
- The detail modal contains the outfit title, description, matched makeup and product/brand links.
- Save-heart buttons remain directly on the masonry image.


## V7 — centered mobile + button
- The mobile bottom navigation + button is now absolutely centered at 50% of the navigation bar.
- It remains centered across different iPhone widths.
- Neighboring navigation items keep extra spacing so they do not collide with the center button.

## V8 — Bilingual home quick cards
Cards 06–08 now use the same i18n system as cards 01–05.
English mode now correctly shows:
- Outfit Recommendations
- Makeup Tutorials
- Smart Shopping
and their English subtitles.


## V9 — Editorial navigation + cover/photo refresh
- Replaced 7 makeup cover images with the user-provided files; French cover remains unchanged.
- Removed the celebrity-inspired page, navigation entry, data, and rendering code.
- Replaced the desktop/mobile navigation with one right-side drawer in the requested order.
- Added official-brand product images to Shopping and a visual product picker in Makeup Bag.
- Reduced AI-template styling: flatter surfaces, fewer giant rounded cards, fewer gradients/shadows, more editorial spacing and hairline rules.
- Product image sources use official brand/CDN URLs when available; local fallback is included for broken remote images.

## V10 — code audit fixes
- The seven uploaded makeup covers are embedded directly into data.js, so they display even if the assets folder is not uploaded.
- Product photos use official-image URLs through an image proxy to avoid hotlink blocking.
- Product fallback is inline, not dependent on assets/product-fallback.svg.
- Face analysis uses one real camera button: first tap opens the front camera, second tap takes the photo.
- Mobile makeup cards are one per row, with much more spacing.
- Product and makeup-bag grids retain two columns but use larger gaps.
- The four home TODAY'S VIBE cells are separated into a cleaner 2×2 grid.

## V11 — makeup interaction fix
- “加入學習 / Track” now visibly toggles to “✓ 已加入學習 / ✓ Tracking”.
- “設為近期風格 / Use as recent style” now visibly toggles to “✓ 目前風格 / ✓ Current style”.
- Added a confirmation toast after each action.
- Learning and recent-style actions are now separate: adding a look to learning no longer silently changes the recent style.
- Learning page counters and outfit recommendations stay synchronized.

## V12
Makeup and tutorial covers preserve original proportions. Single-column makeup library through 980px. CSS and entry script cache version updated.


## V13 — CANMAKE image
Replaced outdated CANMAKE image with verified official Cream Cheek 05 promotional photograph. Direct image first, proxy retry on failure; external availability remains a dependency. No other features changed.
Source: https://www.canmake.com/wp-content/uploads/2025/12/2026_3_rilakkuma_pce_cc_web_news_0206-04-1.jpg

## V14
Align the two-line menu icon vertically with MENU text; preserve mobile icon-only layout.

## V16
- Unified mobile spacing for home and makeup cards.
- Fixed camera placeholder overflow and honored hidden state during capture.
