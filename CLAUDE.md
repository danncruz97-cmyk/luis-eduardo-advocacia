# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page marketing site for Luis Eduardo Rodrigues de Melo, a Petrolina-PE (Brazil)
attorney specializing in Direito Previdenciário (INSS benefits: aposentadoria rural, auxílio-doença,
BPC/LOAS, pensão por morte, revisão de benefício). Portuguese (pt-BR), targeted at an older,
often rural, non-technical audience — copy and UI decisions should keep that in mind (large
body text, plain language, no jargon).

There is no framework, build step, package manager, or test suite. It is one static HTML file
plus an `assets/` folder, deployed as-is.

## Commands

- **Preview locally**: open `index.html` directly in a browser (`xdg-open index.html`), or serve
  the folder with any static file server (e.g. `python3 -m http.server`) — no build step exists
  or is needed.
- **Deploy**: `git push origin main`. The GitHub repo
  (`https://github.com/danncruz97-cmyk/luis-eduardo-advocacia`) is connected to Vercel, which
  auto-deploys every push to `main` with zero config (static site, no build command).
- There is no lint/test/build command — do not invent one or add tooling unless asked.

## Architecture

Everything lives in `index.html` (~1300 lines): `<style>` in `<head>`, all markup in `<body>`,
one `<script>` before `</body>`. It's organized with numbered `====` comment banners in both the
CSS and the body — when adding a section, follow that numbering convention and place new CSS in
the matching numbered block rather than appending to the end of the stylesheet.

**Design tokens** — all colors/fonts/radii/shadows are CSS custom properties in `:root`
(`--azul-*`, `--ouro*` for the navy/gold brand palette, `--verde*` for WhatsApp green, `--display`
/`--corpo` for fonts). Change the palette or type scale by editing tokens, not individual rules.

**Icon system** — icons are inline `<symbol>` defs in a hidden `<svg>` block near the top of
`<body>` (ids like `#i-zap`, `#i-trator`, `#i-amparo`), referenced elsewhere via
`<svg><use href="#i-name"></use></svg>`. Add new icons as a new `<symbol>` there rather than
inlining raw `<path>` markup at the call site.

**WhatsApp link system** — any element with a `data-zap="<message>"` attribute is turned into a
`https://api.whatsapp.com/send?phone=...&text=...` link by the script at the bottom of the page,
using the phone number and default message in the `CONFIG` object. To add a new WhatsApp CTA,
just add `data-zap="..."` to an `<a>` — don't hand-write the `wa.me`/`api.whatsapp.com` URL.
`CONFIG.whatsapp` (currently `5587988348187`) is the single source of truth for the phone number;
it's also duplicated as plain `tel:` links (footer, CTA final) and in the JSON-LD `telephone`
field — update all three together if the number ever changes.

**Repeating interactive pattern** — accordions (the "situações" pain-point cards and the FAQ)
share one JS helper, `ligarSanfona(seletorBotao, seletorPai, classeAberta)`, which enforces
"only one open at a time" and animates via `max-height`. Both card types and both new-card
patterns should keep the same three-part markup (`.dor__botao` / `.dor__resposta > div`, and the
FAQ equivalent) so this helper keeps working without changes.

**Scroll-reveal** — any element with class `revelar` fades/slides in via an `IntersectionObserver`
in the script; add that class to new sections/cards to keep the entrance animation consistent.

**Image assets** (`assets/`) — filenames are meaningful, not arbitrary:
- `luis-eduardo-web.jpg` — the one real professional photo, used in both the hero and the "sobre" section (compressed from the original `luis-eduardo.png`, which is kept as source).
- `luis-eduardo-comunidade.jpeg` — a community/event photo, used in the Instagram ("acompanhe") section.
- `logo-marca-header.png` — cropped gold-icon-on-transparent + light wordmark lockup, used in the header and footer (only variant tested against the site's dark navy backgrounds).
- `favicon.png` / `favicon-512.png` — cropped, squared-up icon-only mark for the favicon/apple-touch-icon.
- The numbered files (`2.png`–`10.png`) and `Cópia de LOGO 02.png` are unused alternate logo color/background variants from the client's brand pack (navy-on-white, all-white, watermark, icon-only, etc.) — kept for future use, not referenced by the page. Before wiring one in, check its background assumption (several are only visible against a dark backdrop).

## Known placeholders still pending real data

These were never provided and still hold placeholder values — don't treat them as real, and flag
if asked to "finalize" or "launch" the site:
- Domain: `https://www.seudominio.com.br/` (canonical URL, OG tags, JSON-LD `url`)
- Email: `contato@seudominio.com.br` (footer + JSON-LD)
- `politica-de-privacidade.html`, linked from the footer, does not exist yet.

The office address is now real: `R. Dr. Júlio de Melo, 102 - An 1 - Centro, Petrolina - PE,
56302-150` (footer + JSON-LD). The office also has physical presence in Km 25 — Projeto Maria
Tereza, Dormentes-PE, and Afrânio-PE (mentioned in the credibility bar, footer, and "o advogado"
section), though no street addresses were given for those three.

## Content/compliance constraint

This is an attorney's site, subject to the OAB (Brazilian Bar) Code of Ethics, which forbids
promising or guaranteeing case outcomes. Avoid copy that implies the office "garante" (guarantees)
a result/benefit — prior revisions in this file were specifically reworded for this reason
(e.g. "Garantir seu benefício..." → "Dar entrada no seu benefício..."). Framing help/effort/rights
is fine; framing a promised result is not. The footer disclaimer already states the site is
informational and not a promise of results — keep it intact.
