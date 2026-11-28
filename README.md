# Andrea Cortese — website

Artist website for **Andrea Cortese**, with **Onyx Track** as the sound-design
store / sound-production brand and **Neural Form** for musical releases.
Movies will be added later (there is a placeholder Film section).

Dark, minimal, experimental — black, charcoal, muted silver. Plain static
HTML + CSS, no build step, no dependencies, no tracking.

## What's here

- `index.html` — the homepage: hero with a "Listen on" dropdown menu
  (Spotify, Bandcamp, Apple Music, Amazon Music), Music releases (Neural Forms
  album with Spotify player; La Giant and The Void EPs as small cards with
  their covers and Spotify / Bandcamp / Apple Music links; singles), Sound
  Library (Onyx Track store: Moog Matriarch, Novation Peak II and Arturia
  MicroFreak III patch collections), Reviews (5.0 from 18 verified Gumroad
  reviews, all 8 written reviews shown in a compact masonry layout),
  Videos (343 Labs interview first, then the most-viewed live set and the
  Matriarch patches demo, all as black thumbnail cards; Instagram synth
  jams as black cards — only the 3 pinned reels), Studio, Film (coming
  soon), Contact.
- `style.css` — all styling.
- `assets/hero.jpg` — the first-page background: the black & white photo
  Andrea sent Nov 27 (his @onyx_ktrack profile picture, full size),
  brightened slightly and kept black & white under a dark overlay so the
  text stays readable. `assets/profile.jpg` is the small 150px Instagram
  download it replaced.

All content is real: the Neural Forms album (Spotify / Bandcamp / Apple
Music), La Giant and The Void EPs, the Gumroad preset collections, the
343 Labs interview and other videos on YouTube, Instagram @onyx_ktrack reels.
Video and reel thumbnails are saved locally in `assets/` (downloaded from
YouTube / Instagram Nov 27) so the cards never depend on expiring links.
YouTube videos are thumbnail cards that open on YouTube, NOT iframes:
every YouTube embed (all 3 videos, both youtube.com and
youtube-nocookie.com) showed "Error 153 — Video player configuration
error" when tested Nov 27, so iframes were removed rather than ship a
broken player. If the embeds work once the site is hosted, they can be
swapped back in.
Nothing is invented — no made-up prices, links or releases. The OP-1 plugin
projects are deliberately NOT on this site (Andrea's call, Nov 27).
Amazon Music artist page: https://music.amazon.com.au/artists/B0798RNDNX
(sent by Andrea Nov 27). The YouTube channel is @onyx_track, confirmed by
Andrea Nov 27 (verified: the channel shows his Matriarch / Peak /
Octatrack / OXI videos).

## Preview

Open `index.html` in any browser. That's it — no server needed.

## Publish for free (GitHub + Cloudflare Pages)

1. Create a new repository on GitHub (e.g. `andrea-cortese-website`) and
   push these files to it.
2. In Cloudflare, go to Workers & Pages → Create → Pages → Connect to Git.
3. Pick the repository. Framework preset: **None**. Build command: leave
   empty. Output directory: leave empty (or `/`).
4. Deploy. Cloudflare gives you a free `*.pages.dev` address.
5. Optional: buy a domain (~$12–15/year) and add it as a custom domain in
   Cloudflare Pages. SSL is free.
6. Every time you push a change to GitHub, Cloudflare redeploys automatically.

## Selling patches

The store section links to the existing Gumroad preset collections for now.
The plan is to move patch sales to **Payhip** (free to start, 5% per sale,
handles US sales tax) and link the Payhip products from this site instead.
No Payhip store exists yet — set one up and swap the links in `index.html`.

## Still needed

- Patch prices (the Gumroad product pages list them; not recorded here).
- The store actually has 6 products (Nov 27): 3 MicroFreak collections
  (I: 20 presets $7.99+, II: 30 presets $8.99+, III: 39 presets $13.99+),
  2 Peak collections (I: 50 presets $17.99+, II: 59 patches $18.99+) and
  the Matriarch (17 patches $19.99+). The site shows 3 of them. NOTE: the
  old Gumroad slugs from the Linktree (moogmatriarchpatches,
  novationpeakpatchesII, novationpeakpatches) are DEAD (404) — the live
  URLs are moogmatriarchI, novationpeakII, ijcjw, JzYHa, lswuz, ycwdq.
- More pages later: Music, Sound Library, Videos, Journal, About.
