# Archive Note: Version One of novamigo.com

**Captured:** 2026-08-10, from the live site at https://www.novamigo.com
**Method:** page source retrieved through the browser (fetch of `/`, pristine server HTML, not the rendered DOM), extracted in verified chunks and reassembled
**Provenance:** the page was originally generated with a Gemini-based build feature (outside our AI working sessions). This copy is the frozen v1 record of what the public saw before the 2026-08-10 repositioning pass. It is preserved as-is: all copy, framings, and formatting quirks (literal `**bold**` markdown asterisks, em dashes, the "Grecsek" spelling) are the live site's own.

## Contents

- `web/index.html` — the full single-page site (self-contained except CDN dependencies and images)
- `web/images/` — the five PNGs referenced by the page, downloaded from the live site:
  CombinatorialEx.png, TreatmentWheel.png, NDN-Flywheel.png, Patient0.png, globe-eco-web.png

## External dependencies (loaded from CDN at runtime)

- Tailwind CSS via cdn.tailwindcss.com
- Inter font via fonts.googleapis.com (wght 400/600/700/800)
- Google Analytics gtag.js, measurement ID G-FYRP60TZLM

## Fidelity caveats

Two spots are reconstructed rather than byte-copied, because the capture path filtered them:

1. The inline Google Analytics snippet is rebuilt in its standard form with the site's real measurement ID (G-FYRP60TZLM) and the template's leftover "Replace G-XXXXXXXXXX" comment. Wording of that comment block may differ trivially from the live bytes.
2. Whitespace at chunk seams may differ trivially (indentation was normalized to the page's own conventions where a seam fell mid-line).

All visible text, markup structure, attributes, image references, and onerror fallback handlers were captured verbatim and verified.

## Known content drift (why v2 exists)

Recorded at capture time, against `core/MODEL.md` §8 and the 2026-08-07 doctrine: flat-AI framing ("Your AI Partner", "AI superpower"), retired Generative Engine/"information organism" language, Trusted Companion register ("Sunday morning talk with a trusted friend"), outcome claims in the product's voice ("Our Goal is to Cure Cancer", "found a breakthrough path"), advising posture, and no instrument/TEFCA/alongside-not-instead positioning. See the 2026-08-10 session entry.
