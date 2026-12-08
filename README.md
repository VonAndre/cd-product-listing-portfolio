# Von Andre Balaoro | Product Listing Portfolio

Static website (HTML5, CSS3, vanilla JavaScript). No build step or framework.

## Open in Visual Studio Code
1. Unzip `Von_Andre_Balaoro_Product_Listing_Portfolio.zip`.
2. In VS Code choose **File > Open Folder** and select `product-listing-portfolio`.
3. Install the **Live Server** extension (Ritwick Dey).
4. Right-click `index.html` and choose **Open with Live Server**.

No extension? Double-click `index.html`, or run `python -m http.server 8000` in the folder and visit http://localhost:8000.

## Customize
- Email, LinkedIn and GitHub placeholders: search the HTML files for `your.name@example.com`, `your-profile` and `your-username`.
- Profile photo: replace `images/profile.png` (keep the file name).
- Sample catalog: edit `data/products.json` and the matching `window.DEFAULT_PRODUCTS` line at the top of `js/products.js`.
- Project content: edit the `P` array in `js/portfolio.js`.

## Notes
- All five projects are **sample work**, not client assignments. Items marked "verify" need a trusted source before use.
- The four product images are original illustrations generated for this project, not product photos. Swap in licensed photos of the same names if you like.
- Icons are from Lucide (ISC license), embedded locally. Fonts load from Google Fonts and fall back to system fonts offline.
- Catalog edits are stored in your browser (localStorage). Use **Reset** to restore the sample data.
- The contact form opens your email app (mailto); a static site cannot send mail by itself.
