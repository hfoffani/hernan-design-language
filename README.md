# fieldnotes — Design Language

A small, precise design language for a technical blog — built to outlive any single
implementation. The values live as **platform-neutral tokens**, so the same language
can drive the Jekyll blog today and web or mobile apps later.

---

## Principles

1. **Words first.** A near-monochrome cool palette keeps attention on reading. Color is
   a tool, not decoration.
2. **One accent, used sparingly.** Indigo (`#3b5bdb`) marks only links, active state, and
   code highlights — never large fills.
3. **Two voices, one family.** IBM Plex Sans for reading; IBM Plex Mono for code,
   metadata, and small uppercase labels. The mono labels are the system's signature.
4. **A 4-point rhythm.** Every gap, pad, and margin is a multiple of 4. Predictable
   spacing is what makes a dense technical page feel calm.
5. **Hairlines, not boxes.** Structure comes from 1px rules and generous whitespace,
   not heavy borders or shadows.

---

## What's in here

| File | Role |
|------|------|
| `tokens.json` | **Source of truth.** Platform-neutral tokens in W3C DTCG format. Edit this first. |
| `tokens.css` | Web foundation layer — `tokens.json` expressed as CSS custom properties. |
| `style-guide.html` | Self-contained visual reference. Open in any browser; no build needed. |
| `../blog-theme/main.scss` | The blog implementation — minima theme restyled using these tokens. |

> The **visual style guide** (`style-guide.html`) is the human-readable spec; **`tokens.json`**
> is the machine-readable one. Keep them in sync: when you change a token, refresh the guide.

---

## The token model

Two layers, on purpose:

- **`palette.*`** — primitive values (raw hex). Never reference these directly in product code.
- **`color.*`, `type.*`, `space.*`, …** — *semantic* tokens that reference the palette by role
  (`color.text.primary`, `color.accent.default`). **These are what UI code uses.**

This indirection is what lets you re-theme (e.g. a dark mode, or a brand tweak) by changing a
handful of palette values without touching a single component.

---

## Iterating on the language

1. Edit `tokens.json` (and `tokens.css` if you want the change live on the web immediately).
2. Regenerate any platform outputs (see below).
3. Open `style-guide.html` to review the change in context.
4. The blog picks up web changes automatically via `blog-theme/main.scss`.

Treat `tokens.json` like source code: version it, review diffs, tag releases (`v0.1`, `v0.2`…).

---

## Applying it to other platforms

`tokens.json` is in the **W3C Design Tokens (DTCG)** format, which
[Style Dictionary](https://styledictionary.com) reads natively. One source → every platform:

```js
// style-dictionary.config.js
export default {
  source: ['design-language/tokens.json'],
  platforms: {
    css:     { transformGroup: 'css',          buildPath: 'build/css/',     files: [{ destination: 'tokens.css', format: 'css/variables' }] },
    js:      { transformGroup: 'js',           buildPath: 'build/js/',      files: [{ destination: 'tokens.js',  format: 'javascript/es6' }] },
    ios:     { transformGroup: 'ios-swift',    buildPath: 'build/ios/',     files: [{ destination: 'Tokens.swift', format: 'ios-swift/class.swift' }] },
    android: { transformGroup: 'android',      buildPath: 'build/android/', files: [{ destination: 'tokens.xml', format: 'android/resources' }] }
  }
};
```

```bash
npm i -D style-dictionary
npx style-dictionary build --config style-dictionary.config.js
```

Quick mapping per platform:

- **Web / React / Vue** — import `tokens.css` (or the generated `tokens.js`); style with the CSS vars.
- **Tailwind** — feed the generated JS into `theme.extend` (colors, fontFamily, spacing, borderRadius).
- **iOS (SwiftUI / UIKit)** — generate `Tokens.swift`; map colors to `Color`/`UIColor`, type to `Font`.
- **Android (Compose / XML)** — generate `tokens.xml` or a Kotlin object; map to `MaterialTheme`.

---

## Quick reference

**Color (semantic)**
- Text: primary `#15171c` · secondary `#565d6b` · tertiary `#9097a4`
- Surface: canvas `#fbfbfc` · surface `#ffffff`
- Border: default `#e7e9ee` · subtle `#f1f2f5`
- Accent: default `#3b5bdb` · strong `#2942b8`
- Code: bg `#15171c` · text `#e6e8ee` · (syntax: comment/keyword/string/fn/number/punc)

**Type scale** (px / line-height / weight)
- Display 60/1.02/700 · H1 42/1.08/700 · H2 27/1.25/700 · H3 21/1.3/600
- Lead 21/1.55/400 · Body 18/1.72/400 · Small 14/1.6/500
- Label 12/1.0/500 mono UPPERCASE · Code 14/1.72/400 mono

**Spacing** (4-point): 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64
**Radius**: 5 · 9 · 12 · 999 (pill) — **Border**: 1px hairline — **Reading width**: 760px

---

*Typeface: [IBM Plex](https://www.ibm.com/plex/) (Open Font License). Version 0.1.*
