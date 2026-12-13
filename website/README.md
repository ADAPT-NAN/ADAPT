# ADAPT-Nan website draft

A responsive, local website based on the two documents supplied in the parent ADAPT folder. The original Word files are unchanged.

## Address

The public site is https://adapt-nan.github.io/ (repository ADAPT-NAN/adapt-nan.github.io). It used to be https://adapt-nan.github.io/ADAPT/; `404.html` sends old links, including links to PDF files, to the same page at the new address.

## Preview

Open `index.html` directly in a browser, or run `npm start` from this folder and visit http://localhost:4173. Node.js is needed only for the preview server; there are no package dependencies to install. The server listens only on this computer. To change the port, use `PORT=4174 npm start`.

## Included

- Homepage and project overview
- Nine research topics with full source descriptions, theme filters, and keyword search
- University, high school, and community learning pathways
- 2026 publication outline, clearly identified as planned
- Searchable directory of 27 team members and their institutions
- Supplied project logo, partner artwork, and curriculum illustration
- Mobile navigation, keyboard focus styles, skip link, and search result announcements

## Files to edit

- `index.html`: header, navigation, and footer (shared by every page)
- `app.js`: page templates, one labeled section per page (home, about, research, learning, resources, learning media, team), plus pop-up windows, routing, the Back link, and language switching
- `content/data.js`: English research descriptions, the team directory (roles, photos, bios), and the institution list with logos
- `content/media.js`: resources listed on the Learning media page (`#media`)
- `content/th.js`: Thai research translations, Thai research-card summaries, and Thai team names
- `content/translations.js`: Thai translations of interface and page text, keyed by the English wording
- `i18n.js`: language persistence, localized data, and text translation
- `styles.css`: design and responsive layouts, in labeled sections that follow the page order
- `assets/`: logo, artwork, icons, team photos (`assets/team/`), institution logos (`assets/logos/`), learning media covers (`assets/media/`), and documents (`assets/docs/`)
- `EDITING-GUIDE.md`: step-by-step guide for project members who update research pages and learning media on GitHub
- `content/architecture.txt` and `content/publication-plan.txt`: extracted source text for reference

## Common changes

- **Change page text:** edit the English in `app.js` (or `index.html` for the header and footer), then update the same key in `content/translations.js` so the Thai still appears. Keys match regardless of letter case, spacing, and punctuation, but a reworded sentence needs its key updated.
- **Add or edit a team member:** add an entry to `team` in `content/data.js` and the Thai name at the same position in `names` in `content/th.js`. Use `"role": "leader"` or `"role": "assistant"` to feature someone at the top of the page, with optional `"email"` and `"photo"` (e.g. `assets/team/name.jpg`). Everyone else is listed under their `org`.
- **Add an institution or logo:** add it to `institutions` in `content/data.js` (the order there is the order on the team page) and add its Thai name to `content/translations.js`. Without a logo, its initials are shown.
- **Publish a resource collection:** give its card a `link` and `linkLabel` in `resourceCards` in `app.js`; cards without a link show "Coming soon".
- **Change colors:** edit the variables in `:root` at the top of `styles.css`.

After editing, run `npm run check`, then `npm start` and switch between EN and ไทย to confirm both languages.

The website uses plain HTML, CSS, and JavaScript, with hash-based routes so all pages also work without a hosting rewrite configuration. Google Fonts supplies DM Sans and Manrope when online; local fallback fonts are included in the styling. Core functionality does not require an external service.

## Source and editorial notes

Primary sources:
- `../ADAPT-Nan Website Architecture.docx`
- `../ADAPT Publication Plan_2026.docx`

Research descriptions and English team names follow the architecture document. Website summaries are adapted from those documents. The publication cover uses illustrative working wording, not an approved book title. The supplied curriculum graphic describes 45 hours, 3 credits, 16 online hours, and a 29-hour field block across seven days; enrollment details remain unconfirmed.

The supplied URL https://en.ird.fr/psf-adaptmod-2025-2027 was checked on 22 September 2026. It describes ADAPTMOD in Côte d’Ivoire, a different project. Its project information and contacts were not incorporated into ADAPT-Nan.

## Visitor and download statistics

The footer shows the number of visitors and the total number of PDF downloads, and each PDF link shows how many visitors downloaded it. Counting uses GoatCounter (https://www.goatcounter.com), which is free for non-commercial sites, uses no cookies, and keeps no personal data. To turn it on:

1. Sign up at https://www.goatcounter.com/signup and choose a site code. The ADAPT-Nan site uses `adapt`, so the statistics are at https://adapt.goatcounter.com.
2. In GoatCounter, open **Settings** and turn on **Allow adding visitor counts on your website**, then save.
3. In `app.js`, set `GOATCOUNTER_CODE` to the site code, currently `const GOATCOUNTER_CODE = 'adapt';`, and publish.

To make the numbers on the website update live (within about a minute instead of up to four hours), create a GoatCounter API key with **only** the "Read statistics" permission (GoatCounter → Settings → API) and set it as `GOATCOUNTER_API_KEY` in `app.js`. The key is visible to anyone who reads the website's code, which is why it must not have any other permission; if it is ever misused, delete it in GoatCounter and create a new one. Without a key, the website falls back to GoatCounter's public counter.

While `GOATCOUNTER_CODE` is empty, nothing is counted and no numbers are shown. Each page visit and each click on a PDF (named `download-<file name>`) is counted. The numbers on the website can lag by up to four hours, and visits from a local preview are not counted. The GoatCounter dashboard shows the full detail: visits per page and day, downloads per document, countries, and referring sites.

## Contact form

The "Contact us" button on the team page opens a form that sends messages to adaptnan@gmail.com through FormSubmit (https://formsubmit.co), a free service for static websites. The first message sent from the live website triggers a one-time confirmation email to adaptnan@gmail.com; click its link to activate delivery. The address is set in `CONTACT_EMAIL` in `app.js`.

## Awaiting content

- Pictures and bios for the other team members
- More papers and videos for the Learning media page (videos link to the ADAPT-Nan YouTube channel)
- High school curriculum documents
- Approved publication title, release details, and downloadable materials
- Project field photographs, if desired in place of the landscape illustration

These areas are explicitly marked as coming soon. No simulated submissions, invented contact details, or placeholder external links are used. Use the EN / ไทย switch in the header to change language. The preference is saved locally when browser storage is available. Switching preserves the current page, search text, research filter, and expanded publication sections. Search accepts Thai and English in either language. Thai team names follow the source document. Original logos and the curriculum artwork retain their embedded text; the curriculum content and image description are translated alongside the original English image.

## Validation

Run `npm run check` for JavaScript syntax checks.

Checked in the Codex browser: research filtering and keyword search, research detail navigation, 27-member team directory and institution search, learning pathway navigation, publication accordion, and mobile menu. Mobile layouts at 390 px were checked for horizontal overflow on the homepage, overview, research, a research detail, all learning pathways, resources, and team page. No broken loaded images or browser console errors were observed. The desktop homepage was visually reviewed at 1440 px.

This is a local draft; it has not been published and has no backend, CMS, or email sending service. For static hosting, upload `index.html`, `styles.css`, `app.js`, `i18n.js`, `assets/`, and all three JavaScript files in `content/`; the source-text reference files and preview server are not required.

Bilingual validation: checked translation coverage across all pages and all nine research articles, Thai/English switching, reload persistence, bilingual research and institution searches, and preservation of search/filter state. Thai browser title, document language, placeholders, accessible labels, and image descriptions are localized.

Serious games links to https://gamerepocu.github.io/gamerepocu/ in a new tab, with Thai and English link labels.
