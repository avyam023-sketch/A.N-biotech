# A N Biotech website

Static website for A N Biotech, Panchkula. The HTML files are generated, so edit the sources below rather than the HTML.

| To change | Edit |
| --- | --- |
| Products, prices, specifications | `data/products.js` |
| Company details, page text and layout | `build.js` |
| Styles | `css/site.css` |
| Scroll animations and page transitions | `js/motion.js` (GSAP and ScrollTrigger are in `js/vendor/`) |
| The 3D blood cells in the home page hero | `js/hero-model.js` |
| Photos | `assets/products/` (`<slug>-<n>.jpg` and a `<slug>-<n>-t.jpg` thumbnail) |
| Award photo and icon | `assets/about/`, `favicon.ico` and `assets/favicon*` |

After editing, regenerate the pages:

```bash
npm run build
```

To preview at http://localhost:3000:

```bash
npm start
```

The live site is at https://an-biotech.com/, hosted on Netlify (project `keen-elf-c80258`). The domain and its email are managed at Hostinger. To publish, run the build, then make a zip of the public files:

```bash
/c/Windows/System32/tar.exe -a -c -f ../an-biotech-site.zip index.html products.html enquiry.html 404.html favicon.ico robots.txt sitemap.xml css js assets products
```

Drop the zip on the project page in Netlify and keep that page open until it says the site is live. Leaving early cancels the publish.

An older copy is at https://avyam023-sketch.github.io/A.N-biotech/, served from the `gh-pages` branch.

Search keywords are in `build.js` (`categoryKeywords`). The build also writes `sitemap.xml` and `robots.txt`. The site is verified in Google Search Console through a TXT record at Hostinger, so keep that record.
