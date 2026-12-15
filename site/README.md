# Titan Switchgear website - deploy

1. Find & replace `https://YOURDOMAIN.in` with your real domain in: index.html, robots.txt, sitemap.xml
2. Upload this whole folder to a GitHub repo (index.html must be at the root).
3. Cloudflare Pages > Create project > connect repo. Build command: none. Output directory: /
4. Add your custom domain in Pages > Custom domains (SSL is automatic).
5. Add the site in Google Search Console, submit /sitemap.xml; create a Google Business Profile.

When you add or change a product photo, save it as .webp in /images and update its "img" path inside the P=[...] list in index.html.
