# yoga-website

A personal website for a yoga teacher. It shows who she is, her classes and events, her pictures, and how to book her.

Plain HTML and CSS. Nothing to install. Open `index.html` in a browser to see it.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `about.html` | About: her story and her training in India |
| `classes.html` | Group classes, private classes, events, prices |
| `gallery.html` | Pictures from group classes and private classes |
| `contact.html` | Booking by email and contact |
| `css/style.css` | Colours and layout for all pages |
| `images/` | Pictures. Now grey placeholder pictures |

## To fill in before the site goes live

Search all files for `[` in VS Code (Ctrl+Shift+F). Every `[...]` is a fact that is still missing:

- `[Teacher name]` on every page
- School, city, year, hours and certificates in `about.html`
- Days, places, events and prices in `classes.html`
- City in `contact.html`

Also:

- Replace `name@example.com` with her real email in all files (Ctrl+Shift+H).
- The text under "My story" in `about.html` is sample text. Replace it with her own story.
- Replace the placeholder pictures in `images/` with real photos, and change the file names in `src` and the `alt` texts.

## Later

- Online booking and payment: she makes her own account at a booking or payment service, and the booking buttons in `contact.html` get that link.
