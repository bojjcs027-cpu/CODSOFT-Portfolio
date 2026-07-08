# Alex Rivera — Personal Portfolio

A single-page personal portfolio built with plain HTML, CSS, and JavaScript — no
frameworks or build step required. Styled as a "technical spec sheet": corner-bracket
figure labels, a faint blueprint grid, and an indigo/ochre palette.

## Live sections

| # | Section  | What it contains                                                   |
|---|----------|---------------------------------------------------------------------|
| 00| Header   | Name/logo, nav, tagline, hero intro                                  |
| 01| About    | Portrait, bio, quick stats                                           |
| 02| Skills   | Languages / Frameworks / Tools, with animated proficiency bars       |
| 03| Projects | 4 project cards — image, description, tags, links                   |
| 04| Resume   | Download panel linking to a real PDF                                 |
| 05| Contact  | Email, phone, location, social links                                 |
|   | Footer   | Copyright + quick links                                              |

## Project structure

```
portfolio/
├── index.html              Main page markup
├── css/
│   └── style.css           All styling (design tokens at the top)
├── js/
│   └── script.js           Mobile menu, scroll-reveal, active-nav-on-scroll
├── assets/
│   ├── img/
│   │   ├── profile.svg      Placeholder portrait — replace with your photo
│   │   ├── project-1.svg    Placeholder project thumbnails — replace with
│   │   ├── project-2.svg    real screenshots
│   │   ├── project-3.svg
│   │   └── project-4.svg
│   └── resume/
│       └── resume.pdf       Sample resume — replace with your own
└── README.md
```

## How to view it

No build tools needed. Just open `index.html` in a browser, or serve the folder locally:

```bash
cd portfolio
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Customizing it

1. **Name & branding** — update the `<title>`, the `.logo` text, and the hero
   heading in `index.html`.
2. **Photo** — replace `assets/img/profile.svg` with your own photo (any
   filename/format works, just update the `src` on the `.portrait` `<img>` in
   the About section). A square-ish image around 600×660px works best.
3. **Projects** — for each `.card`, swap the `assets/img/project-N.svg` for a
   real screenshot, and update the title, description, tag pills, and links.
4. **Resume** — replace `assets/resume/resume.pdf` with your actual resume,
   keeping the same filename (or update the `href` in the Resume section).
5. **Skills** — edit the list items and `width` percentages on the `.bar i`
   elements in the Skills section.
6. **Contact info** — update the email, phone, and social links in the
   Contact section.
7. **Colors & type** — all design tokens (colors, fonts) live at the top of
   `css/style.css` under `:root`, so you can re-theme the whole site by
   changing a handful of variables.

## Notes

- Fully responsive, with a mobile hamburger menu below 720px.
- Respects `prefers-reduced-motion` (disables scroll-reveal animation).
- No external JS dependencies — just Google Fonts for typography.
