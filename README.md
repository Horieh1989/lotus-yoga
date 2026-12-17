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
| `info.html` | Good to know: first class tips, questions and answers |
| `contact.html` | Booking by email and contact |
| `css/style.css` | Colours and layout for all pages |
| `images/` | Pictures. Now grey placeholder pictures |

## To fill in before the site goes live

Search all files for `[` in VS Code (Ctrl+Shift+F). Every `[...]` is a fact that is still missing:

- School, city, year, hours and certificates in `about.html`
- Places in the weekly schedule in `classes.html`
- City in `contact.html`

Also:

- The text under "My story" in `about.html` is sample text. Replace it with her own story.
- The prices in `classes.html` are sample prices, based on usual yoga prices in Sweden in December 2026. She must check them, and say if tax (moms) is included.
- The kinds of yoga and the weekly schedule in `classes.html` are samples. Keep only what she really teaches, and write her real days and times.
- The rule for cancelling in `info.html` (24 hours) is a sample. She must decide her own rule.
- Replace the placeholder pictures in `images/` with real photos, and change the file names in `src` and the `alt` texts.

## Later

- Online booking and payment: she makes her own account at a booking or payment service, and the booking buttons in `contact.html` get that link.
