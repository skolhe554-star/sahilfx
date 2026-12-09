# sahilfx portfolio

Static website (no build step). Open `index.html` to preview locally.

## Deploy on GitHub Pages
1. Create a new GitHub repository and upload everything in this folder (keep the `assets` folder).
2. Repo **Settings > Pages**: Source = **Deploy from a branch**, Branch = **main**, folder = **/ (root)**, Save.
3. Your site goes live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Connect your own domain
1. In **Settings > Pages > Custom domain**, enter your domain (for example `sahilfx.com`) and save. GitHub creates a `CNAME` file for you.
2. At your domain registrar, add these DNS records:
   - Four **A** records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One **CNAME** record for `www` pointing to `YOUR-USERNAME.github.io`
3. Wait for DNS to update (minutes to a few hours), then tick **Enforce HTTPS** in Pages settings.

## Edit
- Text, links and colors: `index.html`
- Contact links: search for `mailto:`, `instagram.com` and `wa.me`
- Videos: `assets/video/` (replace files, keep names). Posters: `assets/posters/`. Graphics: `assets/images/`
