# AUREN TILES

A one-page website for AUREN TILES, a ceramic and porcelain tile manufacturer, distributor and exporter based in Morbi, Gujarat. The page lives in a single file, `index.html`, with inline CSS and scripts. There is no build step and no JavaScript library.

The layout, scroll scenes, section order and interactions are adapted from the 8B Resin Cabinet template. All visible copy, colour tokens, photography and contact content have been replaced for AUREN TILES.

## View the site

From this folder:

```bash
python -m http.server 8123
```

Then open <http://localhost:8123/index.html>.

Opening `index.html` directly also works, but a local server gives the most reliable font and image loading.

## What is on the page

- **Opening:** “Surfaces That Define Spaces.” with two floating material cards, an arch photograph, the ink-dome transition and the four finish strips.
- **Inspired by Nature:** six material families — marble, stone, large format, wood, full body and terrazzo.
- **Beyond Ordinary Surfaces:** the company story, manufacturing in Morbi since 2018, and the distribution and export footprint.
- **The Collection:** four finish collections — marble-finish, stone-finish, terrazzo and wood-finish.
- **Crafted to Inspire:** the making story, with the split-photo accord scene.
- **Made for Every Space:** residential, commercial and outdoor applications.
- **Designed for Living:** three room settings in arched windows.
- **Frequently Asked Questions:** six native `<details>` items.
- **Find Your Perfect Surface:** the six-surface sample set and its widening-aperture scene.
- **Let’s Build Something Beautiful:** a validated enquiry form beside the corporate office, manufacturing location and contact details.
- **Footer:** company description, five section links, address, email and social links.

## Form

The enquiry form validates its fields in the browser but is **not connected to a backend**. On submit it says clearly that nothing was sent. To collect enquiries, connect the form to a service such as Formspree or Netlify Forms, or replace it with a mailto link. Read `section-script:visit` in `index.html` before changing the behaviour.

## Motion

The scroll choreography is CSS scroll-driven animation, gated by `data-8b-live` on `<html>`, with a small inline motion kit. A second, lighter layer sits in `section:extras` and in `section-script:extras`:

- menu links rise in sequence when the menu opens
- a small pointer parallax moves the opening cards, arch and thread
- photographs zoom gently on hover
- the form rule draws in and the field label lifts on focus
- buttons and links make a short upward move on hover
- a thin amber scroll-progress line runs at the top of the window
- the thread lines breathe very slightly
- the shelf and applications photographs unclip as they enter

New motion uses the individual `translate` and `scale` properties so it composes with the existing `transform` keyframes. The image clip reveals use named view timelines. With `prefers-reduced-motion: reduce` all of this layer is off, the progress line is hidden, and the page keeps its static layout. Browsers without `::details-content` or `interpolate-size` keep the native instant FAQ open and close.

## Placeholders to replace

The following are intentionally marked with `data-8b-placeholder` because the real values were not supplied:

- street address in the corporate office block
- telephone number
- WhatsApp number
- email address
- Instagram and LinkedIn links
- favicon

Search for `data-8b-placeholder` and replace each value, then remove the attribute. The form itself is also marked, because its endpoint is unknown.

## Files

| File | Purpose |
|---|---|
| `index.html` | The complete site. This is the deliverable page. |
| `assets/img/` | 24 local photographs used by the page. |
| `CREDITS.md` | Photo, font and library credits. |
| `LICENSE` | MIT license for the template code. |
| `index.gsap.html` | Original GSAP reference build from the template. Not used by this site. |
| `AGENTS.md`, `README.md`, `previews/` | Inherited template documentation and previews. Not part of the served page. |

## Credits and license

The code is adapted from the MIT-licensed 8B Resin Cabinet template. Photographs are used under the Unsplash License, and the fonts are Host Grotesk and Kalnia from Google Fonts under the SIL Open Font License. See `CREDITS.md` for the local image list and license links.

The “Design: 8B” link in the footer is retained as the template credit. Remove it only if the site owner asks.
