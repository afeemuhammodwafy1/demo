# WafyShop — static demo website

A responsive, dark-themed one-page personal/digital showcase. This is a demo website, not a functioning online shop. It has no backend, checkout, user accounts, analytics collection, or payment processing.

## Deploy with GitHub Pages

1. Create a GitHub repository (for example `wafyshop`).
2. Upload the contents of this folder to the repository root. Keep `index.html`, `assets/`, and `CNAME` at the root.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. In the Pages custom domain field, enter `wafyshop.nl8.eu` if it is not populated automatically from `CNAME`.
6. Configure the DNS record at the provider that controls `nl8.eu`. For a subdomain, the usual record is a `CNAME` with host/name `wafyshop` pointing to `<your-github-username>.github.io`. Follow the DNS values GitHub Pages shows for your repository/provider; do not replace the parent domain's nameservers or unrelated records.
7. Once DNS is verified in GitHub Pages, enable **Enforce HTTPS**.

DNS control for `nl8.eu` is required. If you do not control DNS for that subdomain, GitHub Pages cannot connect it just by uploading the files.

## Local preview

Open `index.html` in a browser, or serve this directory with any static HTTP server.
