---
version: alpha
name: Extrafazant
description: "Light interface from extrafazant.nl: Helvetica Now Subset + Serrif Subset, vivid blue accent, tonal surfaces, sharp-cornered boxes and buttons."
colors:
  background: "#F4F4F4"
  on-surface: "#101010"
  surface-container-low: "#FFFFFF"
  overlay: "#FFFFFF33"
  primary: "#3300FF"
  on-primary: "#FFFFFF"
  secondary: "#E277CE"
  orange: "#E0652B"
  cream: "#F2E58F"
  red: "#D64B3A"
  inverse-surface: "#101010"
typography:
  headline-display: {fontFamily: Helvetica Now Subset, fontSize: 96px, fontWeight: 500, lineHeight: 0.8, letterSpacing: -0.02em}
  headline-lg: {fontFamily: Helvetica Now Subset, fontSize: 72px, fontWeight: 700, lineHeight: 0.8, letterSpacing: -0.02em}
  headline-md: {fontFamily: Helvetica Now Subset, fontSize: 60px, fontWeight: 700, lineHeight: 0.8, letterSpacing: -0.02em}
  headline-sm: {fontFamily: Serrif Subset, fontSize: 21px, fontWeight: 500, lineHeight: 0.8, letterSpacing: -0.02em}
  body-md: {fontFamily: Serrif Subset, fontSize: 18px, fontWeight: 500, lineHeight: 1}
  label-lg: {fontFamily: Helvetica Now Subset, fontSize: 15px, fontWeight: 500, lineHeight: 1.4, letterSpacing: -0.04em}
  label-sm: {fontFamily: Helvetica Now Subset, fontSize: 12px, fontWeight: 500, lineHeight: 1.4, letterSpacing: -0.04em}
  headline-display-mobile: {fontSize: 45.5px}
  headline-lg-mobile: {fontSize: 39px}
rounded: {none: 0px}
spacing: {sm: 6px, md: 12px, lg: 18px, xl: 48px, gutter: 12px}
---
# Design system (Extrafazant)
Light, flat, tonal. Snow #F4F4F4 page, Charcoal #101010 text, Violet-blue #3300FF accent, Pink #E277CE, Orange #E0652B, Cream #F2E58F, Red #D64B3A. Alternates light (#F4F4F4) and black (#101010) sections.
Headlines: Helvetica Now Subset, uppercase, tight (-0.02em), line-height 0.8. Body 18px. Fallback: Helvetica Now Subset, Arial, sans-serif.
Breakpoints: 479, 767, 991px. Gap 12px. Motion: 0.03-0.45s, ease cubic-bezier(0.19,1,0.22,1); respect prefers-reduced-motion.
## Do
- Page #F4F4F4; lift surfaces one step to #FFFFFF.
- Blue for logo, ticker, arrows and frames.
- Buttons, boxes, frames and cards have sharp corners (0px). Headlines mix a bold condensed sans with a condensed serif. One photo follows the cursor in the hero; stacked work cards; scattered parallax photos; stickers that follow the cursor with eased lag, like the hero photo.
- Reuse spacing steps 6/12/18/48px.
## Don't
- No drop shadows; use tonal surfaces.
- No new font families.
- No body text in blue.
- No transitions slower than 0.45s.
