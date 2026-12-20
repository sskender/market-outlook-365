# Market Outlook 365

Periodic market updates, kept as a dated track record. Live at <https://sskender.com/mo365/>.

## How it works

- Static HTML and CSS only. No JavaScript, no build step. Long posts collapse with native `<details>`.
- All posts are in `index.html`, newest first, one `<article>` each. The `POST TEMPLATE` comment holds the markup to copy.
- A post's id is its publish date, `YYYY-MM-DD` (one post per day). It is used in `id`, the title link `href="#..."` and the image folder.
- Images live in `img/posts/YYYY-MM-DD/` as `1.jpg`, `2.jpg` ... and show as thumbnails under the text.

## New post

The author provides the text, links and images. Turn them into one new post:

1. **Text:** use it as given. Fix only spelling and grammar. Do not rephrase, shorten, add to it or change its meaning. Posts are short; if the text seems long, say so instead of cutting it.
   More than 3 paragraphs: keep the first paragraph visible and put the rest inside the `<details>` block ("Read more"). Otherwise remove the `<details>` block and keep all paragraphs directly in `post-body`.
2. **Title and date:** use the author's. If no title is given, ask. Date defaults to today.
3. **Links:** one `<li>` per link in `<ul class="links">`, labelled with the author's label or the linked page's title. No links: remove the whole `<ul class="links">` block.
4. **Images:** resize to max 1200px on the long side, save as JPEG (quality about 80), remove metadata (EXIF, GPS), aim for under 300 KB each. Number them in the given order. Write a short, factual `alt` for each. No images: remove the whole `<div class="gallery">` block and create no folder.
5. Paste the filled template directly below `NEW POSTS GO HERE`.

## Rules

- A new post adds only its `<article>` and its image folder. Do not change existing posts, other files or other parts of the page unless explicitly asked.
- Corrections are new posts that link back to the old one (`href="#YYYY-MM-DD"`).
- Relative paths only (`img/...`, not `/img/...`).
- One post per commit: `Post: <title>`.
