# Edibaby's Birthday Website

A personal birthday website for Edith Anurika Monday (Edibaby). It is a single HTML file, `index.html`, with its styles, scripts and images built in.

## Stack

- **HTML5**, semantic markup with accessible labels and focus states
- **CSS3**, flexbox layouts, CSS custom properties for colours and fonts
- **Vanilla JavaScript**, no frameworks or libraries
- **Supabase**, a hosted Postgres database that stores form entries
- **Google Fonts**: Instrument Serif (headings), Inter (body text) and Elsie Swash Caps (decorative accents)

## Features

- **Homepage**
  - Hero section with a birthday flyer
  - Countdown to 25 December 2026. When it reaches zero, the flyer switches to the birthday version.
  - About section
  - Gallery of 20 photos, revealed by a button, with a full-screen viewer that supports arrow keys and swiping
  - Birthday wish form, with an envelope that opens to a thank-you letter and confetti
  - Account details with a copy button
  - "Let's talk business" section and a discount code with a copy button
- **Services page**
  - Six services and a request form
- **Navigation**
  - Desktop menu bar
  - Mobile menu that slides in from the right, closes with the X, Escape, a tap outside or a link
- **Accessibility**
  - Keyboard navigation and visible focus
  - Respects the reduce-motion setting: no confetti or sliding animations

## Code overview

```html
<!-- Settings, edit these -->
<script>
const SITE_CONFIG = {
  birthday: "2026-12-25T00:00:00+01:00",
  supabaseUrl: "",   // your Supabase Project URL
  supabaseKey: "",   // your publishable key only
  // ... links, bank details, gallery count
};
</script>
```

- **Forms:** submissions are sent to Supabase's REST API. The site only shows a success message once Supabase confirms the save.
- **Database rules:** visitors can add entries but cannot read, change or delete them.
- **Gift amounts:** these are notes typed by visitors. They are not verified payments.

## Setup

1. Fill in `SITE_CONFIG` in `index.html`, especially the Supabase URL and publishable key.
2. Never put the `secret` or `service_role` key in this file. Anyone can read a website's code.
3. Upload `index.html` to any static host.

## Notes

- Without Supabase details, the forms show "This form is not connected yet, so nothing was sent."
- The forms have no spam protection yet. Add a CAPTCHA if junk entries appear.
- Fonts load from Google Fonts, so an internet connection is needed to see them as designed.

## Author

Edith Anurika Monday (Edibaby), frontend developer and web educator.

- LinkedIn: https://www.linkedin.com/in/edith-anurika-monday
- GitHub: https://github.com/Edith-Anurika-Monday1
- Email: edith.anurika.dev@gmail.com
