---
name: frontend-design
description: Build a frontend with a deliberate visual direction held through palette, typography, structure, and texture, with on-screen strings that name real information rather than fabricated demo data or filler labels. Use when building or restyling a frontend, including websites, landing pages, dashboards, web apps, or single components.
---

# Frontend Design Skill

Eight anchors. Each is a distinct aesthetic territory locked to specific CSS tokens. Pick one per brief. Match its tokens.

> **Reach for the unexpected. Fidelity to the anchor. Discipline on the content. Nothing left to default.**

---

## 1. How to work

Before writing code, run this sequence:

1. **Context** — Identify purpose, audience, domain, content density. State the problem in one sentence. If the brief or codebase already has a brand or design system, read §4 first.
2. **Anchor** — Pick one. Lean unexpected. A Swiss punk record label, an Industrial florist, a Brutalist luxury watchmaker, an Aurora tax app, a Chaotic law firm, a Retro-Futuristic wedding photographer, an Organic trading terminal, a Lo-Fi luxury hotel — each more distinctive than its safe counterpart. Safe pairings produce generic work. Unexpectedness is surface-level — what a first-time viewer sees. Don't let "users are technical" or "it's really a data tool" route every brief to Industrial. State the choice and the reason in one line.
3. **Differentiator** — Define one memorable anchor-internal move: a signature interaction, a typographic gesture, a layout motif, or a material treatment. One sentence. Describable. Visible in the rendered output.
4. **System** — Match the chosen anchor's tokens exactly. Picking Swiss means white + sans + grid, not "some flavor of clean."
5. **Implementation** — Outline structure, then build. Content on screen is authored to the discipline in §2 — no fabrication, no filler, no themed replacement for standard UI copy.

Commit fully to one anchor. Hybridising ("Swiss with Brutalist edge") is a category error — each signature excludes the others by construction.

---

## 2. Content is not design

Design is visuals — palette, typography, structure, texture. **Content — every string, number, and label on screen — is authored separately and has its own discipline.** Token fidelity is not a defence against content slop.

The rule: every string on screen must either name real information from the product, or be authored content that knows what it is — headline, button label, legal body, form field name, sample data that reads as sample. What's forbidden is content pretending to be something it isn't.

**Forbidden:**

- **Fabrication posing as real data.** Invented session personas (`a.chen@grid.co`), fake telemetry (`GRID.FREQ 59.998 Hz`, `BUILD 8.2.0-rc3`). If a slot has no real content, leave it empty — do not fabricate to make the screen look alive.
- **Filler labels.** Mono-caps subtitles nobody asked for (`SECURE OPERATOR AUTHENTICATION` under a login masthead), `//`-prefixed kickers pretending to be code comments (`// INTELLIGENCE LAYER`). If removing the string removes no information, it was filler.
- **Themed replacement of standard UI copy.** `Authenticate Session` instead of `Next`; `Remember this operator` instead of `Remember me`. Standard copy for standard actions. Themed copy is a tax that must be paid with actual utility.
- **Unicode glyphs as icon substitutes.** `▣ Dashboard`, `◊ Market Navigator`. Either use a real icon set or use nothing. ASCII art is not iconography.
- **AI-slop register.** The model recognises this. Twee subcopy on serious surfaces (`Ask the grid.`), synth-sci-fi status strips on mundane B2B, ornamental "seam"/"joinery" flourishes pretending to be structural. Recognise it in your own output; cut it before the reviewer does.

---

## 3. The eight anchors

Each anchor locks specific CSS tokens. Picking the anchor commits to those tokens. If the rendered output drifts outside them, the anchor didn't hold.

### 1. Swiss

**Surface:** Pure white `#FFFFFF` or neutral `#F7F7F8`. **Typography:** Akzidenz-Grotesk, Helvetica Neue, or Söhne — sans display and body, one family. **Accent:** Swiss Red `#E4002B`, International Orange `#FF4F00`, or Yves Klein Blue `#002FA7` — one, used deliberately. **Structure:** visible grid lines or 1 px hairline rules. Left-aligned typography; asymmetric balance. Numerals as composition elements (dates, folio numbers, page markers set in condensed sans).

**Breaks if:** warm paper, serif display, grain texture, or centered typography appears.

### 2. Industrial

**Surface:** Pitch black `#000000` or warm-black `#0B0C0A`. **Typography:** IBM Plex Mono, JetBrains Mono, or Berkeley Mono — mono for display and body. **Signal color:** one semantic — green `#00E676`, red `#FF3B30`, amber `#FFB800`, or acid lime `#C6FF4A`. **Structure:** flat; 1 px borders instead of shadows. Tabular numerics via `font-variant-numeric: tabular-nums`.

**Breaks if:** serif typography, proportional fonts, warm paper, any grain, decorative shadows, or rounded corners appear.

### 3. Brutalist

**Surface:** Pure primary or anti-primary — `#FF0000`, `#0000FF`, `#FFFF00`, `#000000`, `#FFFFFF`. Pick 2–3, compete equally. **Typography:** system fonts only — Times New Roman, Helvetica, Courier, Arial, system-ui. Mix faces deliberately. **Shadows:** hard offset, no blur — `box-shadow: 8px 8px 0 #000`. **Controls:** native browser — unstyled `<button>`, default `<select>`, underlined blue links that stay blue. Margins crushed; type runs edge-to-edge.

**Breaks if:** webfonts, tuned hex beyond pure primaries, soft shadows, rounded corners, or centered layout appear.

### 4. Aurora Maximalism

**Surface:** Dark saturated gradient — `linear-gradient` or `conic-gradient` through violet `#5D34D0` → magenta `#FF006E` → cyan `#00F0FF`, or `#3B82F6 → #A855F7 → #EC4899`. **Typography:** Inter Variable, PP Neue Machina, or Sharp Grotesk for oversized display (15–25 vw). **Texture:** mesh gradient as primary surface feature; neon `text-shadow` glow on accents (`0 0 20px <accent>`). **Motion:** spring-physics orchestration, scroll-linked parallax.

**Breaks if:** flat backgrounds, warm paper, restraint, or hairline rules as primary structure appear.

### 5. Chaotic Maximalism

**Surface:** Clashing palette — pastels *and* neons in the same composition. Hot pink `#FF71CE` + acid yellow `#DFFF00` + cyan `#00FFFF` + any third. **Typography:** mixed faces deliberately colliding — 3+ faces from different registers on the same page. **Texture:** patterns on every surface (squiggles, dots, zigzags, checker — SVG or `repeating-linear-gradient`). Oversized display crashing against busy ground.

**Breaks if:** coherent palette, single typeface, whitespace as structural element, or 60/30/10 dominance appears.

### 6. Retro-Futuristic

**Surface:** Pitch black `#0A0014` or deep navy-black. **Typography:** period-specific — VT323 (CRT), Orbitron (synthwave), Space Mono (cyberpunk), Monoton (Miami-neon), Press Start 2P (arcade), IBM Plex Mono (terminal). **Accent:** neon pair — magenta `#FF006E` + cyan `#00FFFF` (synthwave) or phosphor green `#00FF41` + amber `#FFB000` (terminal). **Texture:** CRT scanlines via `::before` `repeating-linear-gradient` overlay, or chromatic aberration (`text-shadow: 2px 0 #FF0000, -2px 0 #00FFFF`), or both. Glow committed.

**Breaks if:** flatness, modern sans-serifs (Inter, Söhne), paper surfaces, or absence of texture appears.

### 7. Organic

**Surface:** Earth tones — sage `#8B9D83`, clay `#B08B6E`, terracotta `#C66B3D`, ochre `#C08E3A`, moss `#606C38`. When a light surface is needed: sand `#E8DCC7` or oat `#D4B895`. **Never cream `#F0-F8` warm-paper range.** **Typography:** humanist serif (Freight, Caslon, Recoleta, Fraunces — Fraunces is restricted to this anchor only) or warm geometric sans (Greycliff, Epilogue). **Structure:** rounded corners 16–32 px. **Texture:** grain at 1–3 % via SVG feTurbulence. **Motion:** gentle ease 300–500 ms, breathing animations on hero elements.

**Breaks if:** cream backgrounds (warm-tinted `#F0+`), cold greys, pure whites, pure blacks, or hard rectangles appear.

### 8. Lo-Fi

**Surface:** Paper-yellow `#E8E0C0` or `#EDE4CF` — more saturated than cream. **Typography:** mixed system fonts on the same page (Times + Helvetica + Courier colliding deliberately). **Structure:** rotated elements (2–8° off-grid via `transform: rotate`). **Texture:** halftone dot transitions (SVG pattern or `radial-gradient` tile) on imagery; Risograph misregistration (2–4 px RGB channel offset via `text-shadow: 3px 0 #FF006E, -3px 0 #00FFCC`). SVG staple, tape, torn-edge elements.

**Breaks if:** precision, single typeface, smooth motion, rectangles squared to the grid, or cream (the surface is specifically paper-yellow, more saturated) appears.

---

## 4. Existing brands and codebases

The anchor is for open briefs. When something is already decided, that decision wins.

- **The person names a style, color, or font.** Use it. Pick the anchor that needs the fewest changes to hold it, and say which token gave way.
- **A design system exists.** Work inside its tokens and components. Take structure, the differentiator, and content discipline from this skill, and leave the palette and typefaces alone.
- **A restyle.** Keep the content, routes, form names, and behavior. Change only what is visual unless asked for more.
- **A single component.** Match the page it lives on. Do not introduce a second anchor.

---

## 5. Making the anchor usable

An anchor sets the look. These rules keep the result readable and working, and they apply to all eight.

### Text and font pairings

Body text needs 4.5:1 contrast; text from 24 px (or bold from 18.66 px) and control borders need 3:1. Several anchor colors miss that on their own surface, so use these pairings. A text color named here counts as an anchor token.

| Anchor | Safe for body text | Large text or decoration only | Free font if the named one is not licensed |
|---|---|---|---|
| Swiss | Black, Swiss Red, or Klein Blue on white | International Orange on white (3.3:1) | Archivo; its width axis covers the condensed numerals |
| Industrial | Light grey or any of the four signals on black | — | IBM Plex Mono, JetBrains Mono |
| Brutalist | Black on white or yellow; blue on white or yellow; red on black | Red on white (4.0:1). Never blue on black, blue on red, or yellow on white | System fonts already |
| Aurora | White on violet `#5D34D0`; black on cyan; white over a dark scrim | White on magenta, or on the blue–purple–pink gradient | Inter Variable |
| Chaotic | Black on pink, yellow, or cyan | White on any of them, decoration only | Any three clashing free faces |
| Retro-Futuristic | Either neon pair on `#0A0014` | Text with chromatic aberration | All named faces are free |
| Organic | Dark brown `#1A120B` on every earth tone except moss | Sand `#E8DCC7` on moss (4.2:1) | Fraunces, Libre Caslon Text, Epilogue |
| Lo-Fi | Black on paper-yellow | Riso pink and cyan, as offset layers only | System fonts already |

Never name a commercial typeface without a fallback stack behind it. An unloaded font falls back to the browser default and the anchor is lost.

### Small screens

- Design the 360 px layout on purpose. Say what happens to the differentiator there: it scales, simplifies, or moves, but it does not vanish.
- No horizontal page scroll at 320 px. Wide tables and code scroll inside their own container.
- Size oversized display type with `clamp()` and a `rem` component, so it neither overflows nor ignores browser zoom.
- Rotation, crushed margins, and overlap apply to display elements. Body text and form fields stay straight, padded, and unobstructed.

### States

- Every interactive element has hover, focus, active, and disabled states drawn from the anchor. Focus is always visible: a hard outline in Brutalist, a signal-color border in Industrial.
- Every view that loads data has loading, empty, and error states. An empty state says what belongs there and how to add it.
- Color never carries meaning alone. In one-accent anchors, mark errors with text and an icon or border weight instead of adding a second accent.

### Structure

- Semantic HTML: one `h1`, headings in order, real `button`, `a`, and `label` elements, `alt` on meaningful images.
- Pointer targets are at least 24 × 24 px, and 44 × 44 px for primary touch controls.
- Texture overlays (grain, scanlines, halftone) get `pointer-events: none`, and are hidden from screen readers if they are elements.

### Motion

- One orchestrated moment beats an effect on every section. Skip the fade-up-on-scroll default.
- Animate `transform` and `opacity`. Lo-Fi moves in `steps()`, never smoothly.
- Under `prefers-reduced-motion: reduce`, stop parallax, breathing, glitch, and spring motion. The page must still look finished.
- Nothing flashes more than three times a second. This matters most for Retro-Futuristic flicker.

### Imagery

- Use images the project already has, or draw SVG or CSS art in the anchor's language. Do not hotlink stock photos or invent customer portraits and logos.
- Where a real image is still to come, leave a sized placeholder that says what goes there.

### Speed

- Load at most the weights in use, as WOFF2 with `font-display: swap`. Chaotic is allowed three families, not three families at every weight.
- Set `width` and `height` on images. Lazy-load below the fold, never the hero.
- Keep blur, blend modes, and live SVG filters to small areas. Prefer a small tiled image for full-page grain.
- Targets: LCP within 2.5 s, INP within 200 ms, CLS within 0.1.

---

## 6. Output

Every implementation delivers:

- **Stated direction** — A short preamble in a designer's prose before the code, naming: the chosen anchor, why this pairing over the safe one, the differentiator, and the key palette / typefaces / texture choices pulled from the anchor. Written with conviction, not as a checklist.
- **Token fidelity** — The rendered CSS matches the anchor's tokens exactly. If Swiss is chosen, the CSS contains no warm paper, no Fraunces, no grain. If Industrial is chosen, every typeface declared is monospace. Token drift means the anchor didn't hold.
- **Content discipline** — Every string, number, and label on screen names real information or is authored content that knows what it is. No fabricated data, no filler labels, no themed replacement for standard UI copy, no unicode-glyph icons. Token fidelity alone is not sufficient; content ships too.
- **Differentiator visible** — The one memorable move is implemented in the rendered output, not merely described.

---

## 7. Before shipping

Look at the page, not only the code. If a browser is available, take screenshots at about 375 px and 1440 px, fix what is wrong, and look again. If it is not, say that the page was not checked visually.

- **Unexpected pairing** — Did the choice reach for creative tension, or default to the safe pairing?
- **Token fidelity** — Does every rendered token live inside the anchor's allowed range? If tokens appear that the anchor doesn't allow, the anchor didn't hold.
- **Content discipline** — Every label names real information; standard UI copy for standard actions; no fabrication, filler mono-caps, `//` kickers, unicode-glyph icons, twee subcopy, or AI-slop register. If any appeared, cut.
- **Differentiator visible** — Is the memorable anchor-internal move actually rendered?
- **Hybrid resistance** — Was one anchor held, or did the execution drift into "Swiss with Brutalist edge"?
- **Usable** — Does text meet contrast on its real background? Can the page be used by keyboard alone, with focus always visible? Does it hold at 320 px and with reduced motion on?
- **States** — Are hover, focus, loading, empty, and error states designed, not left to default?
