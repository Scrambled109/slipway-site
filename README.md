# Slipway Automation website

One-page static site for **slipwayautomation.com**, hosted on GitHub Pages.
Plain HTML and CSS: no framework, no build step, no JavaScript, no trackers,
no third-party requests (fonts are self-hosted).

```
index.html        the whole site
404.html          "page not found"
css/style.css     all styles (colors and fonts at the top)
assets/fonts/     Source Sans 3 (all text) + JetBrains Mono (wordmark only), woff2, SIL Open Font License
assets/img/       favicon, apple-touch-icon, logo, share image (og-image.png)
CNAME             slipwayautomation.com (tells GitHub Pages the custom domain)
.nojekyll         serve files as-is, skip Jekyll
robots.txt, sitemap.xml
```

## Preview on your computer

```bash
cd slipway-site
python -m http.server 8000
```

Then open http://localhost:8000.

## Editing copy

All text is in `index.html`, in section order: nav, hero, problem, case study
(`#work`), services (`#services`), how it works, tools, about (`#about`),
contact (`#contact`), footer. Colors and fonts are CSS variables at the top of
`css/style.css`.

Optional bits left as HTML comments in `index.html`:

- **Macros repo link** on the Job Assistant card. Check the repo's data-tools
  folder for real job numbers or network paths before turning it on.
- **Headshot** in About.

House rules for copy: claims are about time saved and consistency only; the
client is always "a Hampton Roads shipyard"; no prices on the site; no phone
number or street address.

## Publishing (your steps, in this order)

GitHub recommends verifying the domain before pointing DNS at Pages, so nobody
else can claim it in the gap.

1. **Screenshot your current Porkbun DNS** (slipwayautomation.com → DNS).
   Add records by hand. Skip Porkbun's "Quick DNS Config → GitHub" button,
   because it can replace the Zoho mail records.
2. **Verify the domain with GitHub.** Profile picture → Settings → Pages
   (account settings, not the repo's) → Add a domain → `slipwayautomation.com`.
   Add the TXT record GitHub shows in Porkbun, click Verify, and keep that
   record forever.
3. **Create the repo and push.** A new public repo (for example `slipway-site`;
   free accounts need public repos for Pages). From this folder:

   ```bash
   git init -b main
   git add .
   git commit -m "Slipway Automation site"
   git remote add origin https://github.com/<your-username>/slipway-site.git
   git push -u origin main
   ```

   Then repo Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
   Custom domain should fill in from the `CNAME` file; if not, enter
   `slipwayautomation.com` and save.
4. **Remove parking records only.** If Porkbun has an ALIAS or CNAME on the root
   or `*` pointing at its parked page (`pixie.porkbun.com`), delete those.
5. **Add the site records in Porkbun** (host blank = the root domain):

   | Type  | Host                                       | Answer                         |
   |-------|--------------------------------------------|--------------------------------|
   | A     | (blank)                                    | 185.199.108.153                |
   | A     | (blank)                                    | 185.199.109.153                |
   | A     | (blank)                                    | 185.199.110.153                |
   | A     | (blank)                                    | 185.199.111.153                |
   | AAAA  | (blank)                                    | 2606:50c0:8000::153            |
   | AAAA  | (blank)                                    | 2606:50c0:8001::153            |
   | AAAA  | (blank)                                    | 2606:50c0:8002::153            |
   | AAAA  | (blank)                                    | 2606:50c0:8003::153            |
   | CNAME | www                                        | `<your-username>.github.io`    |
   | TXT   | `_github-pages-challenge-<your-username>`  | code from step 2               |

6. **Turn on HTTPS.** Repo Settings → Pages → tick Enforce HTTPS once it's
   offered. DNS and the certificate can each take up to 24 hours.
7. **Check mail still works.** Send a test to and from philip@slipwayautomation.com.

### Never edit or delete these Zoho records

- the MX records pointing at Zoho
- the TXT starting `v=spf1`
- the TXT on the `zmail._domainkey` host (DKIM)
- the TXT on `_dmarc`
- any `zoho-verification` TXT

Web records (A, AAAA, www) and mail records (MX, TXT) live side by side without
conflict.

Sources: GitHub Docs, "Managing a custom domain for your GitHub Pages site" and
"Verifying your custom domain for GitHub Pages"; Porkbun KB, "How to connect
your domain to GitHub Pages".
