# দৈনিক হৃদয়বার্তা — Vintage Bengali Newspaper Maker

A free, single-page static website that turns your words and photos into an
8-page vintage Bengali newspaper in Sadhu bhasha (সাধু ভাষা) — made as a
surprise gift for someone you love.

## Features

- **8 editable pages** — headline + body for every page, prefilled with Sadhu
  sample stories. Use `{name}` (rotates through her names), `{reporter}`
  (rotates through reporter names), `{editor}` and `{title}` tokens.
- **Automatic Bengali date** — pick a Gregorian date; the Bangladesh revised
  Bengali calendar date (1 Boishakh = 14 April) is printed in Bengali
  numerals with weekday in Bengali + English.
- **Up to 6 photos** with a sepia old-press filter and editable captions.
  Photos are held only as in-memory object URLs — **never uploaded, never
  stored**. Closing the page erases them.
- **Demo edition** — one click loads 3 fictional AI-generated portraits
  (labelled "DEMO AI image") so you can see the finished look.
- **3 paper tones** — sepia, rose, grey. Crisp broken-ink speckle overlay,
  no blur, exactly like an old letterpress sheet.
- **Overflow warning** if a page's text gets too long to fit.
- **Two print outputs, zero cost, no server:**
  - **A3 booklet** — imposed sheets `8|1, 2|7, 6|3, 4|5`. Print double-sided
    on 2× A3, *flip on short edge*, fold, nest, staple → a real 8-page paper.
  - **A4 reading PDF** — 8 pages in order, for screens and sending.
  Both use the browser's print dialog ("Save as PDF", margins None,
  scale 100%, background graphics on).
- **Optional draft saving** — only if you tick the box, the *text* (never
  photos) is kept in your browser's localStorage. Unticking erases it.
- **Optional login** — guests get everything. Supabase magic-link login is
  wired (same project as KothayPorBo?) and loads lazily only when used;
  it is never required.

## Run locally

No build step. Any static server works:

```bash
cd hridoybarta
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly from disk also works, except the demo images
and fonts need the folder structure / internet respectively.

## Deploy (free)

Static hosting anywhere: GitHub Pages, Cloudflare Pages, Netlify.
Update the placeholder domain in `sitemap.xml` and `robots.txt` after
deploying, and set the Supabase Auth redirect URL to your domain if you
want magic-link login to return to the site.

## Privacy

Everything happens in the visitor's browser. There is no backend, no
analytics, no image upload, and no image storage of any kind. The only
network requests are Google Fonts and (only on login) Supabase.

## License

Free for personal, noncommercial use under the
[PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use is not
permitted. Newspapers you create with it are entirely yours.
