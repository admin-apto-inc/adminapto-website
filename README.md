# Admin Apto, Inc. website

Static rebuild of www.adminapto.com. It was rebuilt from the Squarespace site in December 2026, after the Squarespace plan expired.
Plain HTML, CSS and a little JavaScript: no build step, no framework, so it can be hosted for free on GitHub Pages.

## Pages

| URL | What it is |
|---|---|
| `/` | Home: hero, intro, client logos, reviews |
| `/services/` | Six service areas with their sub-services |
| `/how-it-works/` | The three-step hiring process |
| `/rates/` | Membership plans, direct hire fee, new member discounts |
| `/about/` | Mission and leadership |
| `/contact-us/` | Contact form (JotForm) |
| `/schedule/` | Booking calendar (Calendly) |
| `/careers/` | EA application form (JotForm) |
| `/terms/`, `/privacy/` | Legal pages |
| `/thank-you/` | Shown after a form is sent |
| `/1027/`, `/2565/`, `/9677/`, `/301-job-closed/` | Old job post URLs, now showing "this role is no longer accepting applicants" |
| `404.html` | Not-found page |

All links between pages are relative, so the site works both at a custom domain and at `https://<user>.github.io/<repo>/`.

## Editing

Each page is a single `index.html` in its folder. Shared styles are in `assets/css/site.css` (colors are at the top), and images are in `assets/img/`.
The header and footer are repeated in every page. To change a menu item, update it in each `index.html`, for example with find-and-replace in your editor.

The forms and the calendar are hosted by JotForm and Calendly, so they keep working here.
Change them in those services, not in this repo:

- Contact form: https://form.jotform.com/243235619813155
- Application form: https://form.jotform.com/243234496801154
- Booking page: https://calendly.com/adminapto/30min

## Preview locally

```powershell
python -m http.server 8765 --directory .
```

Then open http://127.0.0.1:8765/.

## Publishing on GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, and select `main` and `/ (root)`.
3. The site appears at `https://<user>.github.io/<repo>/`.

### Custom domain (www.adminapto.com)

Email for adminapto.com runs on Zoho through the same DNS. Only add or change the records below, and **do not touch the MX, SPF (TXT) or DKIM records**.

1. In **Settings → Pages → Custom domain**, enter `www.adminapto.com`. GitHub adds a `CNAME` file to the repo.
2. At your DNS provider, add the following:
   - `CNAME` record: `www` pointing to `<user>.github.io`.
   - For the bare domain, four `A` records: `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`.
   - Remove any old Squarespace `A` or `CNAME` records for `@` and `www` first.
3. Once the certificate is issued, tick **Enforce HTTPS**.

## What was left out on purpose

These items are kept in the private backup, not in this repo:

- **EA Basics** and **Core Responsibilities** articles. They were unpublished drafts, mostly lorem-ipsum placeholder.
- **Available Executive Assistants** profiles. These are personal profiles, and the page was already turned off.
- The older "Rates" page and the placeholder FAQ page.
