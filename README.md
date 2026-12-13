# lukasschaller.de

A responsive personal website built with plain HTML, CSS and JavaScript. No build step or framework is required.

## Check before publishing
- Confirm the Cambridge dates and thesis wording.
- Add the year for the Deutsche Bank Quantitative FX Internship if desired (currently shown simply as “Internship” to avoid guessing).
- Confirm the LinkedIn profile URL. It is currently set to `https://www.linkedin.com/in/lukas-schaller/`.
- Confirm the contact email.
- `CNAME` contains `lukasschaller.de`; change it if your domain differs.

## Publish with GitHub Pages
1. Create a public GitHub repository.
2. Upload `index.html`, `style.css`, `script.js`, `CNAME` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, branch **main**, folder **/(root)**, then save.
5. Under **Custom domain**, enter `lukasschaller.de`.
6. At your registrar, configure the DNS records from GitHub's current documentation:
   https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site
7. Once DNS and the certificate are ready, enable **Enforce HTTPS**.

Do not remove MX records if you use email on the domain. Disable any old URL-forwarding rule to Google Sites when switching the domain to GitHub Pages.
