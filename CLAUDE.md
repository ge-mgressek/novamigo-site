# Novamigo Website

Public marketing site for Novamigo. Static HTML served by Cloudflare Pages from the `web/` folder. No build step, no bundler, no node_modules. (Tailwind and the Inter font load from CDN at runtime; there is no local toolchain.)

## Deployment — read before pushing

Cloudflare Pages is connected to this repo with build output directory `web/`. **Every push to `main` deploys to production (novamigo.com) immediately.** Push work to a non-`main` branch first (each branch gets a preview URL) and get Matthew's explicit approval before anything merges to `main`.

Repo structure follows the root README's plan: `web/` is the deployed site; `app/` and `api/` are reserved for the future patient-facing application and backend.

`ARCHIVE-NOTE.md` documents version one (tag `v1`): the pre-repositioning page captured from the live site 2026-08-10. It is a frozen record; never edit it.

## Voice and copy

This site is a public-facing output of the Novamigo project. Canonical sources live in the parent project (`~/Projects/Novamigo/`): `core/SPINE.md` (the value proposition), `core/VOICE.md` (prose rules), `core/CARRIES.md` (register: what may appear in print), `core/BRAND-ANCHORS.md` (why lines carry), `core/DESIGN.md` (visual identity, applies at the full rebuild). **No copy change ships without the five-step Public-Facing Output Gate in the parent project's CLAUDE.md.**

Non-negotiables for any visitor-facing text:

- The product's voice is railed: expiry and tempo, never outcome. Verbs: shows, surfaces, holds, lights, reads, keeps. Never recommends, advises, decides.
- Founder conviction appears only in first person, signed or attributed (the founder's-testimony register). The product's voice never inherits it.
- No em dashes; restructure instead.
- At most 3 print jewels on the page (serif italic lines meant to be carried).
- The AI answer is two-layer, never a flat yes or no: AI where reading is the work; deterministic written-down logic where the reasoning must be checkable.
- Never: "malpractice", band percentages, forecast language, "informed" (use "knew"), outcome claims in the product's voice.

## Conventions

- All git happens host-side (Matthew, in Terminal). The sandbox runs no git here, same as the parent project (VirtioFS lock constraint).
- Asset paths are root-relative to `web/` (`/styles.css`, `/images/foo.png`), matching how Pages serves the folder. Preview via local HTTP server from inside `web/`, not `file://`.
- Images get long browser caches (`web/_headers`): when an image changes, change its filename.
- Commit prefix is `WEB:` (parent project convention).
- No emojis in source files.
