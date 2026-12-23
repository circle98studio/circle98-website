# circle98-website

Website for Circle98 Studio. Plain HTML and CSS: no build step, no scripts, no trackers, nothing loaded from other sites.

Everything that gets published is in `docs/`.

## Preview

    python3 -m http.server 8000 --bind 127.0.0.1 --directory docs

Then open http://localhost:8000.

## Add a product

Copy the `<li class="product">` block in `docs/index.html`, change the icon, name, one-line description and status. Icons are square, 192 px, in `docs/assets/images/`.

## Rules

- Say only what is true today. A product is "In development" until it can really be played or downloaded.
- Footer links appear only when their page or address works.
- No personal contact details, credentials or private notes in this repository. It is public.

Font: Montserrat, SIL Open Font License (`docs/assets/fonts/OFL.txt`). Names, logos and artwork © 2026 Circle98 Studio, all rights reserved.
