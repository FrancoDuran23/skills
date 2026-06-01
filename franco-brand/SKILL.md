---
name: franco-brand-styles
description: Apply the Franco Duran brand system to UI. Trigger: redesigning, styling, or creating new UI components for any product in the Franco Duran brand family (prepara, TalentBase, AIRgent).
version: 1.0.0
scope: project
trigger: redesign, estilo, brand, UI styling, new styles, estilos nuevos, brand system, estilos nuevos
---

# Franco Duran Brand System — UI Styles Skill

Source of truth: `D:\prepara\franco-duran-brand (2).md`

## When to use

Invoke when: creating new pages, redesigning existing UI, adding components, or ensuring visual consistency with the Franco Duran brand system across any product in the family.

---

## Core Design Principles

1. **Intentional** — every element has a purpose; no filler, no decoration for its own sake
2. **Warm, not corporate** — human tone; technology without distance
3. **Gray structure + atmospheric color** — all UI structure is gray scale; color only appears as a diffuse atmospheric background gradient

---

## Color System

| Role | CSS var | Hex |
|---|---|---|
| Base / page background | `--fd-base` | `#EAEAE8` |
| Alt surface (panels, sidebar) | `--fd-surface` | `#E0E0DE` |
| Ink (text, buttons, icons) | `--fd-ink` | `#26262A` |
| Muted text | `--fd-muted` | `#6A6A70` |
| Accent interactive | `--fd-accent` | `#5E5E64` |
| Accent dark (text accent) | `--fd-accent-dark` | `#44444A` |
| Atmospheric orange (gradient only) | — | `#E8755C` |
| Atmospheric blue (gradient only) | — | `#5E8FBF` |

**Rule:** All UI structure uses grays. Orange and blue only appear as diffuse radial gradients in the page background — never as solid fills, borders, or component colors on Franco's personal brand.

Product exception:
- TalentBase → coral `#E8755C` may appear on component accents
- AIRgent → blue `#5E8FBF` may appear on component accents

---

## Background Atmosphere

Apply to `body` or the root layout wrapper:

```css
background-color: #EAEAE8;
background-image:
  radial-gradient(ellipse 65% 55% at top left, rgba(232,117,92,0.16) 0%, transparent 60%),
  radial-gradient(ellipse 65% 55% at bottom right, rgba(94,143,191,0.16) 0%, transparent 60%);
min-height: 100vh;
```

---

## Typography

| Usage | Font | Weights | Rule |
|---|---|---|---|
| All display + body + UI | Bricolage Grotesque | 300, 400, 600, 800 | Headlines, labels, body copy |
| Emotional accent ONLY | Fraunces Italic | 300–400 | The "human twist" at end of headlines. Never in paragraphs. |

Google Fonts import (add to `<head>`):
```html
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,300;12..96,400;12..96,600;12..96,800&family=Fraunces:ital,opsz,wght@1,9..144,300;1,9..144,400&display=swap" rel="stylesheet" />
```

CSS:
```css
--fd-font-sans: 'Bricolage Grotesque', sans-serif;
--fd-font-accent: 'Fraunces', serif;

body { font-family: var(--fd-font-sans); }
```

Headline pattern (Bricolage bold + Fraunces italic remate):
```html
<h1>Tu vuelo se canceló? <em style="font-family:'Fraunces',serif;font-style:italic;font-weight:300;">Yo me encargo.</em></h1>
```

---

## Glassmorphism Cards

Cards float over the atmospheric background with translucent glass:

```css
.fd-card {
  background: rgba(255, 255, 255, 0.55);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.65);
  border-radius: 18px;
  box-shadow: 0 2px 16px rgba(38, 38, 42, 0.06);
  padding: 20px;
  transition: box-shadow 0.2s, border-color 0.2s;
}
.fd-card:hover {
  box-shadow: 0 4px 24px rgba(38, 38, 42, 0.10);
  border-color: rgba(255, 255, 255, 0.80);
}
```

---

## Border Radius

| Element | Radius |
|---|---|
| Cards, modals, panels | 18px |
| Buttons, inputs | 10px |
| Icon containers, avatars | 10–12px |
| Small badges, pills | 999px |

---

## Buttons

```css
/* Primary — carbon */
.fd-btn-primary {
  background: #26262A;
  color: #EAEAE8;
  border: none;
  border-radius: 10px;
  padding: 9px 18px;
  font-family: var(--fd-font-sans);
  font-size: 13.5px;
  font-weight: 600;
  cursor: pointer;
  transition: opacity 0.15s, transform 0.15s;
}
.fd-btn-primary:hover { opacity: 0.82; transform: translateY(-1px); }
.fd-btn-primary:active { transform: translateY(0); }

/* Secondary — ghost */
.fd-btn-secondary {
  background: rgba(38,38,42,0.06);
  color: #44444A;
  border: 1px solid rgba(38,38,42,0.15);
  border-radius: 10px;
  padding: 9px 18px;
  font-family: var(--fd-font-sans);
  font-size: 13.5px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.15s, color 0.15s;
}
.fd-btn-secondary:hover { background: rgba(38,38,42,0.11); color: #26262A; }

/* Success variant */
.fd-btn-success {
  background: #26262A;
  color: #EAEAE8;
  border: none;
  border-radius: 10px;
  padding: 9px 18px;
  font-family: var(--fd-font-sans);
  font-size: 13.5px;
  font-weight: 600;
  cursor: pointer;
  opacity: 0.85;
  transition: opacity 0.15s, transform 0.15s;
}
.fd-btn-success:hover { opacity: 1; transform: translateY(-1px); }
```

---

## Navigation / Sidebar

```css
.fd-sidebar {
  background: rgba(224, 224, 222, 0.80);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-right: 1px solid rgba(255, 255, 255, 0.65);
}

.fd-nav-link {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 12px;
  border-radius: 10px;
  font-size: 13.5px;
  font-weight: 500;
  color: #6A6A70;
  border: 1px solid transparent;
  transition: all 0.15s;
  text-decoration: none;
}
.fd-nav-link:hover {
  background: rgba(38,38,42,0.07);
  color: #26262A;
  border-color: rgba(38,38,42,0.10);
}
.fd-nav-link.active {
  background: rgba(38,38,42,0.10);
  color: #26262A;
  border-color: rgba(38,38,42,0.18);
  font-weight: 600;
}
```

---

## Inputs

```css
.fd-input {
  width: 100%;
  background: rgba(255, 255, 255, 0.65);
  border: 1px solid rgba(38,38,42,0.18);
  border-radius: 10px;
  padding: 9px 13px;
  font-size: 13.5px;
  color: #26262A;
  font-family: var(--fd-font-sans);
  outline: none;
  transition: border-color 0.15s, box-shadow 0.15s;
}
.fd-input:focus {
  border-color: rgba(38,38,42,0.40);
  box-shadow: 0 0 0 3px rgba(38,38,42,0.07);
}
.fd-input::placeholder { color: #9A9AA2; }
textarea.fd-input { resize: none; }
```

---

## Progress Bars

```css
.fd-progress-bar {
  height: 5px;
  background: rgba(38,38,42,0.10);
  border-radius: 999px;
  overflow: hidden;
}
.fd-progress-fill {
  height: 100%;
  border-radius: 999px;
  background: #26262A;
  transition: width 0.5s ease;
}
```

---

## Typography Helpers

```css
.fd-label {
  font-size: 11px;
  font-weight: 700;
  color: #6A6A70;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}
.fd-muted { color: #6A6A70; }
.fd-ink { color: #26262A; }
```

---

## Scrollbar

```css
::-webkit-scrollbar { width: 5px; height: 5px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: rgba(38,38,42,0.18); border-radius: 999px; }
```

---

## Anti-patterns — never do these

- No dark backgrounds (`#000`, `#07090f`, `#111827`, etc.) — this is a LIGHT system
- No neon or vibrant gradients on UI components
- No Inter, Roboto, or any font other than Bricolage Grotesque + Fraunces
- No indigo/purple palette — that was the old design
- No orange or blue as solid fills on prepara components — atmospheric gradient only
- No Fraunces in paragraph text — italic accent at end of headlines only
- No more than 2 font families total
