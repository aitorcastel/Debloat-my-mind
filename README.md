# Debloat my mind

<p align="center">
  <img src="enigmatriz-ascii-02.avif" alt="Debloat my mind" width="420">
  <br>
  <sub><i>Image via <a href="https://kottke.org/25/09/hybrid-ascii-art">kottke.org — Hybrid ASCII Art</a></i></sub>
</p>

A personal [uBlock Origin](https://github.com/gorhill/uBlock) filter list that strips the attention-grabbing, algorithm-driven noise out of YouTube and Instagram — so these sites become tools you use on purpose instead of feeds that use you.

The goal is simple: **keep the content you actually came for, remove the bottomless-scroll bait.**

> This started as a random Sunday experiment. It's not a polished project, just something that works for me right now. I'll probably keep tweaking it over time as the sites change and as I think of new things to cut. If it's useful to you too, great.

## What it does

### YouTube
- Hides all **Shorts** — thumbnails with the Shorts indicator, the Shorts shelf, rich-grid Shorts sections, the Shorts button in the sidebar (desktop and tablet), the Shorts tab on channel pages, the Shorts filter chip, and Shorts on the search page.
- The generic Shorts shelf is still shown on your **History** page, so you can review what you've watched.
- Removes **games (Playables)** — the "Playables" and "Gaming" entries in the sidebar, the games shelves on the home page and in search (desktop and mobile), and blocks the `/playables` page if opened directly.

### Instagram
- Removes the **Reels** button from the sidebar / bottom nav and the Reels tab on profile pages.
- Hides **Reels in the home feed and on the Explore grid** — but keeps them working inside the reel viewer, so reels sent by friends still play.
- Hides **"Suggested for you"** posts and the suggested-accounts box in the home feed.
- Hides feed posts from **accounts you don't follow** (anything showing a "Follow" button).
- Hides **sponsored posts / ads** in the feed.

## Installation

1. Install [uBlock Origin](https://github.com/gorhill/uBlock) in your browser.
2. Open the uBlock Origin dashboard → **Filter lists** tab.
3. Scroll to the bottom and expand **Import…** under *Custom*.
4. Add the raw URL of [`ublock.txt`](ublock.txt) (or paste its contents directly into **My filters**).
5. Click **Apply changes**.

To add the rules manually instead, copy the contents of [`ublock.txt`](ublock.txt) into the **My filters** tab of the dashboard.

## Files

- [`ublock.txt`](ublock.txt) — the filter list.

## Notes & maintenance

- These are **cosmetic filters** that match YouTube's and Instagram's current DOM structure. When those sites change their markup, individual rules may stop working and need updating.
- The Instagram rules deliberately scope themselves with `:matches-path(...)` so they only act on the home feed / explore / profile pages and leave the reel viewer and direct links intact.
- The YouTube Shorts rules are adapted from [gijsdev/ublock-hide-yt-shorts](https://github.com/gijsdev/ublock-hide-yt-shorts).

## License

The YouTube Shorts rules originate from [ublock-hide-yt-shorts](https://github.com/gijsdev/ublock-hide-yt-shorts/blob/master/LICENSE.md); refer to that project for their license. The Instagram rules and this collection are provided as-is for personal use.
