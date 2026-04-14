# App Store Static Site Deploy

This folder is ready to be deployed as a static site to any of:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages

## Required public URLs

After deployment, you need two working HTTPS URLs:

- Support URL: `https://<your-domain>/support/`
- Privacy Policy URL: `https://<your-domain>/privacy-policy/`

If the hosting platform automatically removes the trailing slash, that is fine as long as the page loads publicly.

## Contents

- `index.html`
- `support/index.html`
- `privacy-policy/index.html`

## Fastest deploy options

### Netlify / Cloudflare Pages / Vercel

Deploy the entire `site/` directory as the publish directory.

### GitHub Pages

1. Create a new repository such as `ripple-support-site`
2. Upload the contents of this `site/` folder
3. Enable GitHub Pages
4. Use the Pages URL as your temporary support/privacy domain

## App Store Connect fields

After deployment, update:

- `Support URL`
- `Privacy Policy URL`
- `App Description` to include:
  - `Privacy Policy: <privacy-policy-url>`
  - `Terms of Use: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/`

## Recommended final values

If you later fix your main domain, the ideal URLs are:

- `https://www.ripple-diary.com/support`
- `https://www.ripple-diary.com/privacy-policy`
