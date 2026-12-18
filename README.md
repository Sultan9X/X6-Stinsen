# X6 COWORKING website

Static site (plain HTML/CSS/JS, no build step) for X6 COWORKING, coworking space and office hotel.
Customers: artists and painters, DJs, musicians, creatives and game studios. Spaces: art studio, music room,
desk, team office, meeting room. Plans: Desk, Studio, Team office.
Built from the X6 STUDIO design system: sky-blue background `#cae7f7`, chrome grey `#c3c7cb`, mahogany `#48261d`, train red `#cc3d2d`
(one red thing per view, fill only), BigBoss Crew for the wordmark and page titles (h1), Comico for section titles (h2) and the short
loud bits (nav, buttons, labels, card titles, the departure board, times), Zodiak for reading text.

## Run locally

    node serve.js        # http://localhost:8060

## Structure

- `public/` is the website and the only folder Netlify publishes (`netlify.toml`).
- `public/index.html` one page: hero, spaces (departure board), the X6 story, membership, hours, tour form.
- `public/style.css` all styles, colour/type tokens at the top. `public/site.js` menu, Stockholm clock, year.
- `public/thanks/` form thank-you page, `public/404.html`.
- The tour form is a Netlify Form (`name="visit"`, honeypot `bot-field`). Turn on email notifications in the Netlify UI.

## Before going live

- **Font licence:** BigBoss Crew is the demo version (personal use only). Buy the standard or extended licence
  at gassstype.com before publishing. Zodiak is free for commercial use (ITF Free Font License).
- **Placeholders to check:** hours (members 24/7, reception 08:00–17:00, tours 10:00 and 15:00, meeting rooms
  07:00–22:00), what each membership includes, "Price on request". No address, phone or email yet.
- No photos yet. No logo: the wordmark is set in BigBoss Crew.
