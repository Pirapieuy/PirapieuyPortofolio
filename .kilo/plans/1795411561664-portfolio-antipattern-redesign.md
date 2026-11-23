# Portofolio Redesign — Anti-Slop, Non-Generic

## Context

Existing portfolio (`index.html`, `css/style.css`, `js/script.js`, `galeri.html`) works but carries
generic-AI aesthetics: SVG noise overlay, radial spotlight following cursor, scroll progress bar,
metal-gradient text clips on logos/numbers, placeholder project copy ("Nama Proyek Utama",
"Preview Proyek"), and cliché footer line "Dibuat dengan HTML, CSS & JavaScript".

Goal: rewrite into a clean, opinionated, non-marketing visual identity. No invented metrics, no
copywritten filler, no decorative clutter. Real content (photo, hobbies, organisasi, projects)
stays; placeholder project blocks stay as clearly-labeled empty slots the owner fills.

## Design Direction

- **Aesthetic**: editorial / monospace-tinged, asymmetric layout, one accent color, generous whitespace.
- **Palette**: near-black `#0a0a0a`, off-white `#f4f4f2`, single accent (to be confirmed —
  recommended: muted copper `#b07a3e`). No multi-stop metallic gradients.
- **Type**: keep Space Grotesk (display) + Inter (body). Tighter tracking, larger scale steps.
- **Motion**: subtle, respects `prefers-reduced-motion`. No continuous looping animations.
- **Cursor**: single small dot following pointer on desktop only — replaces spotlight.

## Scope of Changes

### `css/style.css` — full rewrite
- Remove: `.noise`, `.scroll-progress`, `.hero::before` spotlight, `--gradient-metal*` tokens,
  `.frame-corner` (replace photo frame with single thin border + offset shadow),
  `.outline-text` stroke effect.
- New tokens: accent color, mono font token, stricter spacing scale.
- Layout: asymmetric hero (text left, photo offset right/down), stat row as a labeled strip,
  projects as a two-column editorial grid with large numbered index instead of cards,
  timeline as a vertical rule with offset labels.
- Footer: minimal — logo, year, socials as plain underlined links. Remove CTA "Mari terhubung"
  banner; keep only the contact line.

### `index.html` — copy + structure
- Hero: remove "— Halo, selamat datang di ruang saya" eyebrow (too warm/generic). Keep name + tagline
  as-is (real). Replace outline name treatment with plain weight 700.
- About: keep text. Replace stat cards "01/02/03" with a compact fact strip (focus, learning,
  principle) — no invented numbers.
- Hobi: keep 6 cards, simplify hover (border shift only, no lift).
- Organisasi: keep timeline, remove italic org line styling, use mono year labels.
- Proyek: keep 3 cards but rewrite placeholder copy to explicit empty-slot labels
  ("Proyek 1 — awaiting screenshot"), remove "Live Demo / Source Code" arrows (replace with plain
  underlined links).
- Footer: rewrite to minimal.

### `js/script.js` — trim
- Remove spotlight handler, progress bar listener.
- Keep: year, scroll navbar class, mobile toggle, active-link observer, reveal observer (simplified
  to fade only, no staggered delay), to-top button.

### `galeri.html` — style alignment
- Replace inline `<style>` block with a small set of tokens matching `style.css` (remove
  `rgba(255,255,255,0.05)` glassmorphism, rounded-12px cards). Use border + aspect-ratio grid.

## Decisions Made

1. Accent color: muted copper `#b07a3e` (owner approved default).
2. Photo frame: thin 1px border + offset shadow, no corner brackets.
3. Gallery cards: rectangular 4/3, no zoom-on-hover (replaced by border-color shift).
4. Project placeholders: kept as labeled empty slots (owner fills later).
5. Profile photo: render `images/Rafifoto.jpeg` directly (file exists on disk).

## Validation

- Open `index.html` and `galeri.html` directly in browser (no server needed).
- Check mobile nav, tablet 3-col hobby grid, desktop 2-col project grid.
- Verify no console errors, no broken image placeholders (photo frame renders even if image missing).
- Confirm `prefers-reduced-motion` disables all animation.

## Open Questions

None remaining. Owner confirmed: copper accent, render `images/Rafifoto.jpeg` directly.