Titan Switchgear Website
A responsive product-catalogue website for Titan Switchgear, an electrical switchgear supplier based in Nashik, Maharashtra.

The website helps customers browse photographed products, filter the catalogue by category or manufacturer, view product details, and contact Titan Switchgear directly for quotations.
Features
- Responsive layout for desktop and mobile screens.
- Four main sections: Home, Catalogue, About, and Contact.
- Product catalogue with 32 photographed products across five categories.
- Search products by name, manufacturer, or category.
- Filter products by category and manufacturer.
- Product detail dialog with photograph and manufacturer information where listed.
- Direct Call, WhatsApp, and Email links.
- Quotation form that prepares a WhatsApp message; the website does not store submitted messages.
- Mobile quick-action bar for Call, WhatsApp, and Quote.
- SEO metadata, Open Graph tags, robots.txt, and sitemap.xml.
- Security-related response headers in _headers.
- Lazy-loaded product images and reduced-motion support.
Product categories
Category	Products
Spring Charging Motors	16
Protection Relays	4
Vacuum Circuit Breakers (VCB)	2
Transformer Accessories	4
Components & Spares	6
Total	32
Manufacturers named in the catalogue include ABB, Siemens, Schneider, L&T, CG, C&S, Ashida, Avana, and Popular. Four transformer accessories are listed without a manufacturer name.
Project structure
site/
├── index.html       # Website layout, styling, catalogue data, and JavaScript
├── images/          # Product photographs (p0.webp to p31.webp)
├── favicon.svg      # Browser tab icon
├── og-image.jpg     # Social sharing preview image
├── _headers         # Static-host response header rules
├── robots.txt       # Search-engine crawling instructions
├── sitemap.xml      # Sitemap
└── README.md        # Project documentation
Technology
This is a static website built with:
- HTML5
- CSS3
- Vanilla JavaScript
- WebP product images and SVG favicon
There is no separate backend, database, package installation, or build step in this project. Catalogue data and website behavior are defined in index.html.
Run locally
1. Download or clone this repository.
2. Open the site folder.
3. Open index.html in a web browser.
For a local web server, you can use Python:
cd site
python3 -m http.server 8000
Then open:
http://localhost:8000
Stop the server with Ctrl + C.
Deploy the website
You can deploy the site folder to a static hosting provider.
Cloudflare Pages (Git integration)
1. Push the project to a GitHub repository.
2. In Cloudflare, open Workers & Pages and create a Pages project connected to the repository.
3. Set the Build command to exit 0 (or leave it empty if the dashboard allows it).
4. Set the Build output directory to site.
5. Deploy the project.
6. Add your custom domain in the Pages project settings, if you have one.
Because this is a static HTML/CSS/JavaScript site, no framework build is required.
Before publishing
Update the placeholder domain YOURDOMAIN.in wherever it appears. At minimum, check:
- The canonical URL and Open Graph URLs in index.html.
- The structured-data website URL and image URL in index.html.
- The sitemap URL in robots.txt.
- The URLs listed in sitemap.xml.
Use the final HTTPS domain consistently. Also verify that the telephone number, email address, GSTIN, product photographs, and product descriptions are correct before making the site public.
Contact details shown on the website
- Business: Titan Switchgear
- Location: Nashik, Maharashtra, India
- Contact person: P.S. Jadhav, Managing Partner
- Phone / WhatsApp: +91 91852 58851
- Email: titanswitchgear@gmail.com
- GSTIN: 27HYXPB6418K1ZO
Updating the catalogue
The product and category information is stored in the JavaScript constants CATS and P inside index.html.
- Add or edit a category in CATS.
- Add or edit a product in P.
- Place the corresponding image in images/ and set its relative path in the product's img field.
- Use a unique product id.
- Update FEAT if you want to change the products shown in the home-page featured section.
Keep image paths relative to index.html, for example images/p32.webp.
