# Peter & Wendy — Wedding Website

A single-page wedding website for Peter & Wendy's wedding on September 12, 2026, in Udon Thani, Thailand. Built as one self-contained HTML file — no build step, no dependencies to install.

## Features

- Illustrated hero with a countdown timer to the big day
- Our Story, Ceremony & Reception details, and evening schedule
- RSVP form (client-side only — see note below)
- Language switcher: English, Thai (ไทย), and Czech (Čeština)
- Fully responsive, works on mobile and desktop

## Viewing it locally

Just open `index.html` in any browser. An internet connection is needed for the Google Fonts to load correctly.

## Hosting on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under "Build and deployment", set **Source** to "Deploy from a branch", pick your default branch (e.g. `main`) and the `/ (root)` folder.
4. Save. Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Important: the RSVP form doesn't send anywhere yet

Right now, submitting the RSVP form just shows a thank-you message in the browser — it doesn't email or save the response anywhere. To actually collect RSVPs, you'll need to connect it to a form backend, for example:

- [Formspree](https://formspree.io) — easiest option, works with static sites
- [Netlify Forms](https://docs.netlify.com/forms/setup/) — if you host on Netlify instead of GitHub Pages
- A Google Form embedded or linked instead

## Customizing

Everything — colors, fonts, text, the wedding date, translations — lives in the single `index.html` file:

- Wedding date/countdown: search for `2026-09-12` in the `<script>` section
- Colors: the `:root { ... }` block near the top of the `<style>` section
- Text content: search for `data-i18n` attributes; each has a matching entry in the `translations` object in the `<script>` section (English, Thai, and Czech)
- Address/map links: search for `Udon Thani` in the Details section

## License

This is your template to use, modify, and share as you like for your wedding.
