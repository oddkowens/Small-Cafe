# Small Cafe B&B — smallcafebandb.com

Static site on Cloudflare Workers (Worker `small-cafe`, account `landman`), deployed on every push to
`main`. Built from the old Squarespace site; see README.md for the full picture. This file is the
working brief for the **weekly Novels & Nibbles specials editor** (Pages CMS) and its automation,
and for general website updates (section near the end). Kyle and his sister **Ellen** run it; Ellen posts almost every special (Tuesdays, for a
Wednesday–Sunday special), from a different computer, entirely in the browser.

## How the pieces fit

- **Editor**: Pages CMS — https://app.pagescms.org/github/oddkowens/Small-Cafe/main/collection/specials,
  configured by `.pages.yml`. One JSON file per special in `specials/`; uploads go to `images/specials/`
  (website photos) and `_video/uploads/` (cover, audio, stickers — not published).
- **Site build**: `.github/workflows/build-specials.yml` → `_build/build_specials.py` (stdlib + optional
  Pillow). Regenerates only the parts between `<!-- specials:… -->` markers in `novels-nibbles.html`
  (current + previous), `menu.html` (current text) and `index.html` (hero photo). Section layout:
  `_build/special-section.html`. Photo copies → `images/specials/web/{,750/}<name>.webp`.
- **Video**: saving the newest special (or any with cover/audio/audio_link/a sticker) →
  `auto-video.yml` → `render-video.yml` → `_video/render.mjs` (Remotion, 1080×1080 MP4) → GitHub
  release `video-<slug>` (`video-<branch>-<slug>` off main) → link + picks + notes written into the
  entry. Template: `_video/src/SpecialClip.tsx`, `PageFlip.tsx`, `themes.tsx`; decorations
  `_video/decorations.mjs` (Fluent Emoji 3D, MIT). Entry buttons: **Make video**, **Practice only:
  publish to live site** (`publish-special.yml`, copies ONE practice entry + its files to main; on a
  main entry it succeeds and does nothing — Ellen kept pressing it after saving and got "failed"). Collection button:
  **Reset practice** (`reset-practice.yml`).
- **Practice**: branch `practice` → https://practice-small-cafe.landman.workers.dev. Test every editor
  change there first (push the change to practice, save a test entry the way Pages CMS would, check
  the site + video), then put it on `main`, then reset practice (`git push -f origin main:practice`).

## Rules learned the hard way

- **Never write back into a special's JSON from the build.** Pages CMS refuses to save an entry that
  changed since it was opened ("File has changed since you last loaded it") and the user loses their
  typing. Dates and photo copies are computed on every build. Only the render writes, and only the
  video link / picks / notes, and only when they changed (stable link, no cache-buster).
- **Dates**: both fields default to "" in `.pages.yml` (Pages CMS otherwise pre-fills TODAY). Empty
  start = Wednesday of the week in the filename date (render puts "Dates on the
  website: …" in the Notes field so Ellen needn't type them); Mon/Tue start with no later end → that Wednesday;
  empty or ≤start end → following Sunday. Four oldest specials carry `hide_dates: true`. Hidden `added`
  date (pre-filled today) only sorts the editor list.
- **Pages CMS uploads fail above ~3 MB** (its host's request limit + base64). Long audio goes in the
  `audio_link` field (Google Drive / Dropbox / direct link), downloaded at render time.
- **Cover is exactly the upload** (an automatic Google Books lookup used to replace small uploads —
  removed on purpose). No cover → the clip starts on the dish.
- **`.assetsignore` is gitignore syntax: anchor patterns** (`/specials`, not `specials`, which also hid
  `images/specials/` and broke every uploaded photo).
- Uploaded filenames keep spaces — URL-encode paths in HTML (srcset is space-separated).
- `wrangler.jsonc` needs `"previews": {}` or Cloudflare's practice-branch deploys fail.
- A commit touching many `specials/*.json` (e.g. adding a field to all) re-renders every touched video
  with video fields. Use `[skip ci]` in the head commit when that's not wanted.
- `render-video.yml` concurrency is per special; a shared group made GitHub cancel queued renders.
- Remotion is free for companies of ≤3 people (ODD qualifies). Remotion's bundled ffmpeg can't write
  `.m4a` (use wav/mp3 in tests).
- Squarespace-era components rely on `static-shim.js/.css` (gallery reel, masonry, banner slideshow,
  section dividers, fit-mode images, card image blocks stacked on phones via `.sqs-narrow-width`).
  Third-party widgets (Elfsight Google Reviews on What People Say) need their own script tags.

## General website updates (non-specials)

Client contact: Robert (owner). Requests usually arrive as forwarded emails/screenshots via Kyle.

- Pages are hand-kept HTML converted from Squarespace (`index`, `b-and-b`, `menu`, `novels-nibbles`,
  `photos`, `famous-eats`, `eating-america`, `around-the-world-new`, `what-people-say`). Header/footer
  are repeated in every page: a change to hours, phone, address or nav must be made in all 9 files,
  including the JSON-LD structured data (`openingHours`, 24h format). Hours today: weekends 8:00–2:00.
- Never edit inside `<!-- specials:… -->` markers by hand; the specials build overwrites them.
- Squarespace's JavaScript is gone. `static-shim.js` / `static-shim.css` re-create what pages need
  (gallery reel, masonry, banner slideshow, section-divider shapes, fit-mode images, scroll fade-in,
  `.sqs-narrow-width` stacking of card images on phones). A component that looks invisible, squeezed
  or overlapped usually needs a shim rule, not a page edit. The same shim is the master copy in
  `~/Documents/Claude/squarespace-tools/` (with the converter `sqs2static.py`): port shim fixes there.
- Third-party widgets need their own script tag: Elfsight Google Reviews on What People Say
  (`apps.elfsight.com/p/platform.js`); homepage: Elfsight Facebook Feed `c1153f63…` (Dec 2026, replaced the disabled `eb4a87dd…`),
  floated over the hero on ≥768px so it doesn't stretch the menu box (`.sc-fb-slot` in `index.html`).
- Images: originals in `images/`, `.webp` + `750/` variants; keep `srcset` working, URL-encode spaces.
- `_redirects` holds old Squarespace URLs → new pages; add one when renaming/removing a page.
- Before calling a change done: check the live page at phone (390), tablet (768) and desktop (1280)
  widths for squeezed text, horizontal overflow and hidden/broken images. Push to `practice` first for
  anything risky; `main` deploys to the live site in ~1 minute.
- Not done yet (Kyle's call): cancelling the Squarespace website plan (save the unlisted Careers and
  Location pages first) and transferring the domain to Cloudflare before its renewal (late April 2027).

## Working here

- Repo lives in `~/Developer/GitHub/Small-Cafe` (outside iCloud — iCloud-evicted files used to stall
  git). Pull first: Ellen's saves and the bots commit to `main` constantly.
- Two GitHub accounts are signed in; the active `gh` one may be `kyle38120`, which can't write here.
  `git push` is pinned to `oddkowens` in this repo's config. For `gh` commands that write (runs,
  releases, workflow dispatch) prefix `GH_TOKEN=$(gh auth token --user oddkowens)`.
- Local checks: `python3 _build/build_specials.py` (should say "pages already up to date" on a clean
  tree); `cd _video && npm ci && node render.mjs ../specials/<file>.json --still 300 out/f.png`.
- Test against real data: copy a special to `_video/out/` with edits rather than editing
  `specials/` on main.
- After changing the editor, tell Kyle what Ellen will see (reload Pages CMS to pick up `.pages.yml`).
