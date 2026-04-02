# TanzaStrike Brand UI - CSS Framework Project

**Author:** Erick Sanga

## Task 3: CSS Frameworks

I built a complete, production-ready user interface using **TailwindCSS** as my CSS framework of choice. I customized the default Tailwind theme to create a cohesive brand design system for a fictional SaaS company called **TanzaStrike**. The project demonstrates pre-built component usage, custom theming, responsive design, and accessibility best practices.

---

## Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Brand Theme Customization](#brand-theme-customization)
- [Components Built](#components-built)
- [Responsive Design](#responsive-design)
- [Accessibility](#accessibility)
- [How to Run](#how-to-run)
- [Build Output](#build-output)

---

## Overview

I created a full landing page for a modern SaaS product. The page includes a sticky navigation bar, a hero section with animated floating cards, a statistics bar, a features grid, a pricing table, customer testimonials, a call-to-action newsletter section, and a multi-column footer. Every component is built using TailwindCSS utility classes and custom component classes that I defined in the source CSS file.

The entire design follows a consistent brand language with custom colors, typography, spacing, shadows, and animations all defined in the Tailwind configuration.

---

## Project Structure

```
CSSFrameworks/
├── index.html              # Main landing page with all UI sections
├── tailwind.config.js      # Custom Tailwind theme configuration
├── postcss.config.js       # PostCSS configuration for Tailwind
├── package.json            # Project metadata and npm scripts
├── package-lock.json       # Dependency lock file
├── src/
│   └── input.css           # Source CSS with Tailwind directives and custom components
└── dist/
    └── output.css          # Compiled and minified production CSS (33KB)
```

### What each file does:

**`tailwind.config.js`** - This is where I defined the entire brand design system. I extended Tailwind's default theme with custom color palettes (brand, accent, neutral), font families, spacing scale, border-radius values, box shadows, and animation keyframes. Every design token the project uses originates from this file.

**`src/input.css`** - This is the source stylesheet where I wrote Tailwind's base, components, and utilities directives. I also defined reusable component classes here using Tailwind's `@layer` system, including buttons, cards, inputs, badges, and utility classes like gradient text and glass effects.

**`dist/output.css`** - The compiled output. Tailwind scans the HTML file, finds every utility class I used, and generates only the CSS that is actually needed. The result is a 33KB minified file.

**`index.html`** - The complete landing page with all sections, semantic HTML, ARIA attributes, and responsive layout.

---

## Technologies Used

| Technology | Version | Purpose |
|---|---|---|
| TailwindCSS | 3.4.19 | Utility-first CSS framework |
| PostCSS | 8.5.8 | CSS processing pipeline |
| Autoprefixer | 10.4.27 | Automatic vendor prefixes |
| Inter (Google Font) | - | Primary body font |
| Plus Jakarta Sans | - | Display/headline font |
| JetBrains Mono | - | Monospace font for code elements |

---

## Brand Theme Customization

I customized the default Tailwind theme extensively to create a unique brand identity. Here is what I changed:

### Color Palette

I defined three custom color scales with 11 shades each (50 through 950):

**Brand Colors (Blue)** - Used for primary actions, links, and brand identity.
```
brand-50:  #eef5ff    brand-500:  #3478ff    brand-950:  #142157
brand-100: #d9e8ff    brand-600:  #1b57f5
brand-400: #599dff    brand-700:  #1443e1
```

**Accent Colors (Purple)** - Used for secondary highlights and gradient accents.
```
accent-50:  #fdf4ff    accent-500:  #d946ef    accent-950:  #46044e
accent-100: #fae8ff    accent-600:  #bc24d0
accent-400: #e879f9    accent-700:  #9c1aab
```

**Neutral Colors (Gray)** - Used for text, backgrounds, borders, and surfaces.
```
neutral-50:  #f8fafc    neutral-500:  #64748b    neutral-950:  #020617
neutral-100: #f1f5f9    neutral-600:  #475569
neutral-400: #94a3b8    neutral-700:  #334155
```

### Typography

I configured three font families:
- **`font-sans`** - Inter for body text and UI elements
- **`font-display`** - Plus Jakarta Sans for headings and hero text
- **`font-mono`** - JetBrains Mono for code and technical content

I also added a custom `2xs` font size (0.625rem) for fine-print and micro-labels.

### Spacing and Sizing

I extended the spacing scale with custom values:
- `18` (4.5rem) - Used for navbar height
- `88` (22rem) - Used for large layout sections
- `128` (32rem) - Used for maximum content widths

### Shadows

I created five custom shadow utilities:
- **`shadow-brand`** - Blue glow for primary buttons and featured cards
- **`shadow-brand-lg`** - Larger blue glow for hover states
- **`shadow-accent`** - Purple glow for accent elements
- **`shadow-soft`** - Subtle shadow for cards
- **`shadow-soft-lg`** - Elevated shadow for hovered cards

### Animations

I defined six custom animations with their keyframes:
- **`fade-in`** - Opacity transition (0.5s)
- **`slide-up`** - Elements slide up while fading in (0.5s)
- **`slide-down`** - Mobile menu slide-down effect (0.3s)
- **`scale-in`** - Scale-up entrance animation (0.3s)
- **`float`** - Gentle floating motion for decorative cards (6s infinite)
- **`pulse-slow`** - Slow pulsing for status indicators (3s infinite)

---

## Components Built

I created reusable component classes in `src/input.css` using Tailwind's `@layer components` directive. Here is every component and how I used it:

### Buttons

| Class | Description | Usage |
|---|---|---|
| `.btn` | Base button styles (padding, rounded, transition) | Applied automatically to all button variants |
| `.btn-primary` | Brand blue background, white text, hover glow | Main CTAs: "Get Started", "Start Free Trial" |
| `.btn-secondary` | White background, border, subtle hover | Secondary actions: "Watch Demo", "Contact Sales" |
| `.btn-accent` | Purple background, white text | Accent CTAs |
| `.btn-ghost` | Transparent background, hover highlight | "Sign In" link |
| `.btn-sm` | Smaller size (px-4 py-2, text-xs) | Navigation bar buttons |
| `.btn-lg` | Larger size (px-8 py-4, text-base) | Hero section CTAs |

### Cards

| Class | Description | Usage |
|---|---|---|
| `.card` | White background, rounded-2xl, subtle border, soft shadow | Pricing cards, testimonial cards |
| `.card-hover` | Extends `.card` with hover lift (-translate-y-1) and shadow increase | Feature cards in the grid |

### Form Elements

| Class | Description | Usage |
|---|---|---|
| `.input` | Full-width input with rounded-xl border, focus ring | Email input in CTA section |

### Badges

| Class | Description | Usage |
|---|---|---|
| `.badge` | Base badge styles (rounded-full, small text) | Applied automatically to all badge variants |
| `.badge-brand` | Light blue background with brand text | "Now in Public Beta", "Features", "Testimonials" labels |
| `.badge-accent` | Light purple background with accent text | "Pricing" label |
| `.badge-success` | Light green background | Status indicators |

### Layout Utilities

| Class | Description | Usage |
|---|---|---|
| `.section` | Vertical padding (py-20, lg:py-28) | All major page sections |
| `.container-custom` | Max-width 7xl with responsive horizontal padding | Every section wrapper |

### Visual Utilities

| Class | Description | Usage |
|---|---|---|
| `.gradient-text` | Blue-to-purple gradient clipped to text | "extraordinary", "ship faster", etc. in headings |
| `.gradient-bg` | Brand gradient background | CTA section background |
| `.glass` | Semi-transparent white with backdrop blur | Sticky navigation bar |

---

## Responsive Design

I implemented a mobile-first responsive design using Tailwind's breakpoint prefixes. Every section adapts across four breakpoints:

### Breakpoints Used

| Prefix | Min Width | Target |
|---|---|---|
| *(none)* | 0px | Mobile phones |
| `sm:` | 640px | Large phones / small tablets |
| `md:` | 768px | Tablets |
| `lg:` | 1024px | Desktops and laptops |

### How each section responds:

**Navigation** - On mobile, the nav links are hidden and replaced with a hamburger menu button that toggles a slide-down menu. On `md:` and above, the full nav links and CTA buttons are displayed inline.

**Hero Section** - The heading scales from `text-4xl` on mobile to `text-7xl` on desktop. CTA buttons stack vertically on mobile (`flex-col`) and sit side-by-side on `sm:` and above (`flex-row`). Trust indicator logos progressively hide on smaller screens.

**Stats Section** - The grid changes from 2 columns on mobile to 4 columns on `lg:`.

**Features Grid** - Single column on mobile, 2 columns on `md:`, 3 columns on `lg:`.

**Pricing Grid** - Single column on mobile, 3 columns on `md:`.

**Testimonials** - Single column on mobile, 3 columns on `lg:`. The third testimonial spans 2 columns on `md:` to `lg:` breakpoint.

**Footer** - 2 columns on mobile, 4 on `md:`, 5 on `lg:`.

---

## Accessibility

I ensured the project meets accessibility standards through the following implementations:

### Semantic HTML
- I used proper landmark elements: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<blockquote>`
- Headings follow a logical hierarchy (h1 in hero, h2 for section titles, h3 for cards)
- I used `<cite>` for testimonial author names and `<time>` where applicable

### ARIA Attributes
- `aria-label` on navigation, sections, and icon-only buttons
- `aria-labelledby` linking sections to their heading IDs
- `aria-expanded` on the mobile menu toggle button
- `aria-controls` connecting the menu button to the mobile menu panel
- `aria-hidden="true"` on all decorative SVG icons and background elements
- `role="banner"`, `role="navigation"`, `role="contentinfo"`, `role="menubar"`, `role="menuitem"`

### Focus Management
- I added a **skip-to-content link** that becomes visible when focused, allowing keyboard users to jump directly to the main content
- All interactive elements have `focus-visible` styles with a 2px brand-colored ring and offset
- The focus ring uses `ring-offset-neutral-50` to ensure visibility on any background

### Color Contrast
- All text colors I chose meet WCAG AA contrast ratios against their backgrounds
- Body text uses `neutral-800` (#1e293b) on `neutral-50` (#f8fafc) - contrast ratio 12.6:1
- Muted text uses `neutral-500` (#64748b) - contrast ratio 4.9:1 (passes AA)
- White text on brand-600 (#1b57f5) - contrast ratio 4.6:1 (passes AA)

### Screen Reader Support
- All decorative images and icons have `aria-hidden="true"`
- Form inputs have associated `<label>` elements (visually hidden with `sr-only` where appropriate)
- Star ratings include `aria-label="5 out of 5 stars"`

### Keyboard Navigation
- All interactive elements are natively focusable (links, buttons, inputs)
- The mobile menu closes when a link inside it is clicked
- Smooth scrolling is implemented via CSS `scroll-smooth` rather than JavaScript-only

---

## How to Run

### Prerequisites
- Node.js (v16 or higher)
- npm

### Installation

```bash
# Install dependencies
npm install
```

### Build for Production

```bash
# Compile and minify CSS
npm run build
```

This reads `src/input.css`, processes it through TailwindCSS, and outputs the compiled CSS to `dist/output.css`.

### Development Mode

```bash
# Watch for file changes and rebuild automatically
npm run watch
# or
npm run dev
```

This keeps the CSS rebuild running in the background. Every time I save a change to `index.html` or `src/input.css`, the output CSS updates automatically.

### View the Page

After building, open `index.html` directly in a browser. The page loads `dist/output.css` which contains all the compiled styles.

---

## Build Output

The production build generates a single minified CSS file:

| File | Size | Description |
|---|---|---|
| `dist/output.css` | 33 KB | Compiled, minified, production-ready CSS |

TailwindCSS uses tree-shaking to include only the utility classes actually referenced in the HTML. Despite Tailwind's massive utility set, the final output is only 33KB because it only includes what I actually used.

---

## Objectives Completed

| Objective | How I Achieved It |
|---|---|
| **Utilize pre-built components** | I used TailwindCSS utility classes and created reusable component classes (`.btn-primary`, `.card`, `.badge-brand`, etc.) in `src/input.css` for rapid development |
| **Customize colors, typography, spacing** | I extended Tailwind's default theme in `tailwind.config.js` with 3 custom color palettes (33 colors total), 3 font families, custom spacing values, shadows, and animations |
| **Consistent design across all UI elements** | Every section uses the same design tokens from the config. Buttons, cards, badges, and inputs all share consistent border-radius, shadows, transitions, and color usage |
| **Responsive design** | I implemented mobile-first responsive layouts using Tailwind breakpoints (`sm:`, `md:`, `lg:`) across all sections, including a mobile hamburger menu |
| **Accessibility** | I added semantic HTML, ARIA attributes, skip-to-content link, focus-visible rings, screen reader text, and ensured WCAG AA color contrast ratios |
