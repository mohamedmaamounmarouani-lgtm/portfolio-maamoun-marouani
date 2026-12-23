# Mohamed Maamoun MAROUANI: engineering portfolio

Industrial Electronics Engineering | Renewable Energy & Electric Mobility | Embedded Systems | Electronics | Robotics | Automation

This is a static website: one `index.html` with its styles, fonts and scripts inside, and an `assets` folder. It needs no build step and loads nothing from external servers.

## Preview on your computer

Extract the ZIP and open `index.html` in a browser.

## Publish with GitHub Pages

1. On GitHub, create a public repository. Name it `<your-username>.github.io` for a site at that address, or choose any other name.
2. Upload the contents of this folder, not the folder itself. `index.html` must be at the root of the repository, next to `assets`.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, then the `main` branch and the `/ (root)` folder. Save.
5. Wait a few minutes. The address appears at the top of the same page.

To update an existing portfolio, replace the repository contents with these files and commit.

File names are case-sensitive on GitHub Pages. Keep them exactly as they are.

## Structure

| Path | Content |
|---|---|
| `index.html` | Complete site: text, styles, scripts |
| `assets/*.pdf` | CV, EPLAN portfolio, SYSTELEM case study |
| `assets/images/` | Photos, drawings, cover image |
| `assets/videos/` | Demonstration videos |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Common changes

- **CV**: replace `assets/Mon_cv.pdf` and keep the same name.
- **Cover**: replace `hero-engineering-ecosystem.jpg` (desktop, 2400 x 1224) and `hero-engineering-ecosystem-mobile.jpg` (tablet and phone, 1200 x 912) in `assets/images/`.
- **BMS photos**: they are illustrations. When you have photos of your own prototype, replace them and edit the captions in `index.html`.
- **Link preview image**: social networks need a full address. Once the site is online, replace the `og:image` value in `index.html` with the complete URL of the cover.

## Credits

- `bms-carte-libre-solar-c1.jpg` and `bms-essai-libre-solar-c1.jpg`: [Libre Solar](https://libresolar.org), CC BY-SA 4.0. Keep the credit in the captions.
- `hero-engineering-ecosystem*.jpg`: 3D render created for this portfolio.
- `couverture-mobilite-energie.jpg` and `hero-mobility-engineering.png`: earlier covers, kept but not displayed.
- Barlow typeface: SIL Open Font License 1.1.
