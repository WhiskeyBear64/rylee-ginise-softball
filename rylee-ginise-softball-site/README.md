# Rylee Ginise Softball Recruiting Site

Static one-page recruiting website for Rylee Ginise.

## Files

- `index.html` — main site page
- `styles.css` — styling
- `assets/hero-catcher.jpg` — hero image
- `assets/action-catcher.jpg` — secondary action image
- `assets/rylee-ginise-profile.pdf` — recruiting profile PDF
- `assets/profile-sheet-preview.png` — profile sheet preview image

## Deploying to Cloudflare Pages

1. Upload these files to the `rylee-ginise-softball` GitHub repo.
2. In Cloudflare, go to **Workers & Pages → Create application → Pages → Connect to Git**.
3. Select the GitHub repo.
4. Use these settings:
   - Framework preset: **None**
   - Build command: leave blank
   - Build output directory: `/`
5. Deploy.

## Updating videos

Find the `#video` section in `index.html` and replace the placeholder text/links with live YouTube, Hudl, SportsRecruits, Google Drive, or Vimeo links.
