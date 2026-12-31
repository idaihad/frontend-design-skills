<div align="center">

# Frontend Design Skill

**Eight strict visual directions for AI coding agents, so every site they build looks designed.**

For Claude Code, Codex, and Gemini CLI

[Install](#install) · [Use](#use) · [The eight anchors](#the-eight-anchors) · [What it enforces](#what-it-enforces) · [Author](#author)

<img src="assets/anchors.png" width="100%" alt="Eight tiles, each naming one anchor in its own style: Swiss, Industrial, Brutalist, Aurora, Chaotic, Retro-Futuristic, Organic, and Lo-Fi.">

</div>

<br>

Left alone, coding agents tend to produce the same safe page. This skill makes the agent pick one of eight aesthetic anchors, lock its colors, type, structure, and texture to specific CSS tokens, and hold that direction to the end. It also keeps invented data and filler labels off the screen.

## Install

These commands work in bash, zsh, and PowerShell, and install the skill for all your projects.

**Claude Code**

```bash
git clone https://github.com/idaihad/frontend-design-skills.git "$HOME/.claude/skills/frontend-design"
```

**Codex**

```bash
git clone https://github.com/idaihad/frontend-design-skills.git "$HOME/.agents/skills/frontend-design"
```

**Gemini CLI**

```bash
gemini skills install https://github.com/idaihad/frontend-design-skills.git
```

<details>
<summary>Install for one project, or update</summary>

<br>

**One project only:** clone into the project instead of your home folder. Use `.claude/skills/frontend-design` for Claude Code, or `.agents/skills/frontend-design` for Codex and Gemini CLI.

**Update:** run `git pull` inside the cloned folder. For Gemini CLI, run `gemini skills uninstall frontend-design`, then install again.

</details>

## Use

Ask for what you want built. The skill loads when you ask to build or restyle a frontend.

```text
Build a landing page for a neighbourhood florist.
```

Name an anchor if you already know the direction:

```text
Restyle this pricing page. Use the Swiss anchor.
```

To call the skill directly, type `/frontend-design` in Claude Code or `$frontend-design` in Codex.

## The eight anchors

One anchor per brief, never mixed. Each lists what breaks it, so drift is easy to spot.

| Anchor | Color | Type | Signature |
|:--|:--|:--|:--|
| **Swiss** | White, one bold accent | One sans family | Visible grid, asymmetric balance |
| **Industrial** | Black, one signal color | Monospace throughout | Flat, 1 px borders |
| **Brutalist** | Two or three pure primaries | System fonts | Hard shadows, native controls |
| **Aurora Maximalism** | Violet, magenta, cyan | Oversized sans | Mesh gradients, neon glow |
| **Chaotic Maximalism** | Pastels against neons | Three or more clashing faces | Patterns on every surface |
| **Retro-Futuristic** | Near-black, neon pair | Period display faces | Scanlines, chromatic aberration |
| **Organic** | Sage, clay, terracotta, ochre | Humanist serif or warm sans | Soft corners, subtle grain |
| **Lo-Fi** | Paper-yellow | Mixed system fonts | Rotation, halftone, misprints |

Exact values are in [`SKILL.md`](SKILL.md).

## How it works

1. **Context.** State the purpose, audience, and content density.
2. **Anchor.** Pick one, leaning toward the unexpected pairing, and say why.
3. **Differentiator.** Define one memorable move that belongs to that anchor.
4. **System.** Match the anchor's tokens exactly.
5. **Implementation.** Outline the structure, build, then check the page at phone and desktop width.

If your project already has a brand or design system, that wins. The skill works inside its colors, fonts, and components.

## What it enforces

**Honest content**

- No invented users, metrics, or telemetry posing as real data
- No filler labels, and no Unicode glyphs used as icons
- Standard words for standard actions: `Next`, not `Authenticate Session`

**A usable page**

- Text and background pairings that stay readable in every anchor
- A deliberate phone layout
- Hover, focus, loading, empty, and error states
- Semantic HTML, reduced-motion support, and Core Web Vitals targets

## Fonts

No font files are included. Some named typefaces are commercial and need their own license, including Söhne, Berkeley Mono, PP Neue Machina, and Sharp Grotesk. [`SKILL.md`](SKILL.md) lists a free option for every anchor that names one.

## Author

Made by **Asfandyar Khan**, Senior Web Developer.

Portfolio and CV: **[aykhan.io](https://www.aykhan.io/)**

## License

[MIT](LICENSE.txt)
