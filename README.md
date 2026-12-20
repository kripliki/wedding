# Petr & Worarat — Wedding Website

The website for Petr & Worarat's wedding on **January 17, 2027**, at their home in Udon Thani, Thailand (368 Supalai Pride, Street 7). It gives family and friends everything they need to know about the day.

The whole site is a single self-contained `index.html` file: styles, scripts and photos are all inside it. There is no build step and nothing to install.

## What's on the site

- **Envelope intro**: guests open a sealed envelope to reveal the invitation
- **Hero**: names, date, a couple photo and a live countdown (Thailand time, UTC+7)
- **Our Story**: how we met, the years between Thailand and the Czech Republic, and the house we made our home
- **Photos**: polaroid-style snapshots between sections, plus a pair of larger wedding photos
- **Details**: the private morning Thai ceremony (family and close friends) and the afternoon ceremony and reception, with map links
- **Schedule**: running order for the morning and afternoon programs
- **Our colours**: the palette from our invitation, for guests who'd like to match
- **Registry**: a note on gifts
- **Footer**: `#PetrAndWorarat2027`

## Languages

The site is in **Thai (default)**, **English** and **Czech**. Guests can switch with the flag buttons in the menu.

To send someone a link in a specific language, add `?lang=` to the address:

| Link | Language |
|---|---|
| `https://<site-address>/` | Thai |
| `https://<site-address>/?lang=en` | English |
| `https://<site-address>/?lang=cs` (or `?lang=cz`) | Czech |

When a guest taps a flag, the address updates to match, so a copied link opens in the same language. Thai text uses the Noto Serif Thai / Noto Sans Thai fonts.

## Viewing it locally

Open `index.html` in any browser. You need an internet connection for the Google Fonts.

## Hosting on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under "Build and deployment", set **Source** to "Deploy from a branch", choose `main` and the `/ (root)` folder.
4. Save. The site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

After that, every push to `main` updates the live site.

## Editing

Everything lives in `index.html`:

- **Text in all three languages**: elements have `data-i18n` keys, and each key has an entry in the `translations` object (`en`, `th`, `cs`) in the `<script>` section. Change the text there, not only in the HTML.
- **Wedding date / countdown**: search for `2027-01-17` in the `<script>` section.
- **Times and program**: the `card…` and `m…` / `t…` entries in `translations`.
- **Address and map links**: search for `Supalai Pride`.
- **Colours**: the `:root { … }` block at the top of the `<style>` section.
- **Photos**: they're embedded as `data:image/jpeg;base64,…`. To replace one, swap in a new base64 image, or put an image file next to `index.html` and point `src` at it.

## Sharing the link

The live site is **https://kripliki.github.io/wedding/**. To open it in a set language, add `?lang=en` or `?lang=cs`.

When you paste the link into LINE, WhatsApp, Messenger or Facebook, it shows a preview card titled **"Wedding Petr & Worarat"** with `wedding-preview.jpg` as the picture. The card's tags are the `og:` lines at the top of `index.html`. If you move the site to another address, update `og:url` and `og:image` to match. Apps cache previews, so a change can take a while to show up. Facebook's Sharing Debugger can refresh it.
