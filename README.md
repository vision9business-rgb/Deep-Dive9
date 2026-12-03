# Deep Dive Studio

Single-page static site for Deep Dive Studio (Belagavi). No build step.

- `index.html` is the whole site (photos are embedded in the file)
- `DESIGN.md` is the design system reference
- Fonts load from Google Fonts

## Run locally
Open `index.html` in a browser.

## Deploy on Vercel
Import this repo in Vercel, Framework Preset: Other, leave Build Command and Output Directory empty, then Deploy.

## Edit
- Enquiry form sends to the email address near the bottom of `index.html` (search for `mailto:`).
- Photos are CSS variables `--i1` to `--i7` in the second `<style>` block.
