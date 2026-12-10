# lukasschaller.de — personal website

A lightweight, responsive personal portfolio built with plain HTML, CSS and JavaScript. No build step, framework, paid hosting or dependencies required.

## Before publishing: personalise these details

Open `index.html` and review:
- The contact email (`hello@lukasschaller.de`) — replace it if needed.
- The GitHub link (`href="#"` on the GitHub line) — replace with your actual profile.
- The education and experience wording, especially the Cambridge and QuantCo references.
- The projects and interests — remove or rewrite anything that does not represent you.
- The `<title>` and meta description if you want different wording.

The `CNAME` file is prefilled with `lukasschaller.de`. Keep it only if this is the exact domain you own and intend to connect. Otherwise replace it with your domain, without `https://` or a trailing slash.

## Publish with GitHub Pages

1. Sign in to GitHub and create a **new public repository** named `lukasschaller.de` (or any repository name).
2. Upload all five files from this folder to the repository's root:
   - `index.html`
   - `style.css`
   - `script.js`
   - `CNAME`
   - `README.md`
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. GitHub will publish the site at `https://YOUR-USERNAME.github.io/REPOSITORY/`.

### Connect your own domain

1. In **Settings → Pages → Custom domain**, enter your domain (for example `lukasschaller.de`) and save.
2. At your domain registrar, change the DNS records to the values currently recommended in GitHub's documentation. For an apex/root domain, GitHub Pages normally uses four A records pointing to GitHub Pages IP addresses; `www` can use a CNAME pointing to `YOUR-USERNAME.github.io`. Check the current official list before changing DNS:
   https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site
3. If you want both `lukasschaller.de` and `www.lukasschaller.de`, configure both as described by GitHub. Avoid keeping a registrar-level URL redirect to the old Google Sites address.
4. Back in **Settings → Pages**, enable **Enforce HTTPS** once GitHub has finished issuing the certificate. DNS propagation and certificate setup can take some time.

## Updating the site

Edit the files locally or directly on GitHub. Commit/push the changes to `main`; GitHub Pages will deploy the updated site automatically.

## Notes

- This is a static website. It does not need a database or server-side code.
- GitHub Pages is free for public repositories on GitHub Free.
- The Google Fonts import in `style.css` is optional. If you prefer no external font request, remove the `@import` line; the page will fall back to Georgia and Arial.
- Add a real `impressum.html` and `datenschutz.html` if you use the site publicly and German legal requirements apply. Consider having the legal text checked for your situation.
