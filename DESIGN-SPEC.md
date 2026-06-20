# Single Price Grid Component — Design Specification

> Generated from visual analysis of `design/mobiledesign.png` (375px) and `design/desktopdesign.png` (1440px), cross-referenced with `style-guide.md` and existing `index.html` markup.

---

## 1. User & Context Summary

| Attribute | Detail |
|-----------|--------|
| **Target Users** | Developers evaluating a paid coding community / tutorial platform |
| **Product Goal** | Convert visitors into paid subscribers ($29/month) by presenting pricing, value proposition, and feature list in a single, scannable card |
| **Device Context** | Responsive: mobile-first (375px) → desktop (1440px) |
| **Usage Context** | Marketing / pricing page; single-page, no navigation; static content (no dynamic data fetching) |
| **Accessibility Expectations** | WCAG 2.2 AA — sufficient color contrast, semantic HTML, keyboard-navigable CTA |

---

## 2. Layout & Spatial Architecture

### 2.1 Page-Level Layout

| Token | Value |
|-------|-------|
| **Page background** | `hsl(204, 43%, 93%)` — Teal 100 |
| **Card max-width** | `635px` (desktop) / `100%` with horizontal padding (mobile) |
| **Card alignment** | Centered vertically and horizontally on page |
| **Card border-radius** | `8px` (observed) |
| **Card box-shadow** | `0 15px 30px 0 hsla(0, 0%, 0%, 0.15)` (observed) |

### 2.2 Card Internal Structure — Mobile (375px)

The card is a **single-column vertical stack** with three distinct visual zones:

```
┌──────────────────────────────────┐
│  ZONE A — Hero / Intro           │  background: white
│  (Join our community)            │
│  (30-day guarantee)              │
│  (Description paragraph)         │
├──────────────────────────────────┤
│  ZONE B — Pricing                │  background: hsl(179, 62%, 43%)
│  (Monthly Subscription)          │  color: white
│  ($29 per month)                 │
│  (Full access tagline)           │
│  [Sign Up] button               │
├──────────────────────────────────┤
│  ZONE C — Why Us                 │  background: hsl(179, 62%, 43%)
│  (Feature list, no bullets)      │  slightly less saturated overlay
│                                  │  color: white
└──────────────────────────────────┘
```

- **Zone A padding**: `25px` horizontal, `25px` top, `30px` bottom
- **Zone B padding**: `25px` all sides
- **Zone C padding**: `25px` all sides
- Zones B and C share the same teal family but Zone C is visually distinct (slightly lighter/muted teal background)

### 2.3 Card Internal Structure — Desktop (1440px)

```
┌──────────────────────────────────────────────────────────────┐
│  ZONE A — Hero / Intro (full width)          [white bg]      │
│  Join our community | guarantee | description                │
├────────────────────────────┬─────────────────────────────────┤
│  ZONE B — Pricing          │  ZONE C — Why Us                │
│  (left half)               │  (right half)                   │
│  Teal 500 bg               │  Teal 500 bg (same shade)       │
│  Monthly Subscription      │  Why Us heading                 │
│  $29 per month             │  Feature list                   │
│  tagline                   │                                 │
│  [Sign Up] button          │                                 │
└────────────────────────────┴─────────────────────────────────┘
```

- Desktop: Zone B and Zone C sit **side-by-side** as two equal-width columns
- Separated by a subtle `1px` border or visual divider (appears as a faint vertical line)

---

## 3. Design Tokens

### 3.1 Colors

| Token Name | Role | Value | Usage |
|------------|------|-------|-------|
| `--color-primary-teal` | Primary brand | `hsl(179, 62%, 43%)` | Pricing section background, card accent |
| `--color-primary-green` | CTA accent | `hsl(71, 73%, 54%)` | Sign Up button, "guarantee" text |
| `--color-neutral-teal-light` | Page background | `hsl(204, 43%, 93%)` | Body / page background |
| `--color-neutral-gray` | Secondary text | `hsl(218, 22%, 67%)` | Body paragraph text in Zone A |
| `--color-white` | Card background | `#ffffff` | Zone A background |
| `--color-teal-dark-muted` | Why Us bg | Slightly lighter teal variant | Zone C background (visually distinct from Zone B) |

### 3.2 Typography

| Element | Font | Weight | Size (Mobile) | Size (Desktop) | Color | Line Height |
|---------|------|--------|---------------|----------------|-------|-------------|
| **H1 — "Join our community"** | Karla | 700 | `22px` | `24px` | `hsl(179, 62%, 43%)` | 1.25 |
| **Guarantee subhead** | Karla | 700 | `15px` | `16px` | `hsl(71, 73%, 54%)` | 1.4 |
| **Body paragraph** | Karla | 400 | `16px` | `16px` | `hsl(218, 22%, 67%)` | 1.6 |
| **H2 — "Monthly Subscription"** | Karla | 700 | `16px` | `16px` | `#ffffff` | 1.25 |
| **Price — "$29"** | Karla | 700 | `32px` | `32px` | `#ffffff` | 1.0 |
| **"per month"** | Karla | 400 | `16px` | `16px` | `#ffffff` | 1.0 |
| **Tagline — "Full access…"** | Karla | 400 | `12px` | `12px` | `#ffffff` | 1.5 |
| **H3 — "Why Us"** | Karla | 700 | `16px` | `16px` | `#ffffff` | 1.25 |
| **Feature list items** | Karla | 400 | `14px` | `14px` | `#ffffff` with ~0.85 opacity | 1.75 |

### 3.3 Spacing

| Token | Mobile | Desktop | Notes |
|-------|--------|---------|-------|
| `--space-card-padding-h` | `25px` | `40px` | Horizontal padding inside card sections |
| `--space-card-padding-v` | `25px` | `30px` | Vertical padding (top/bottom of sections) |
| `--space-section-gap` | `0` | `0` | Sections are flush (no gap between zones) |
| `--space-element-gap` | `15px`–`25px` | `15px`–`25px` | Between text elements within a zone |
| `--space-page-margin` | `auto` | `auto` | Card centered via `margin: 0 auto` |

### 3.4 Component Tokens

| Token | Value |
|-------|-------|
| `--card-radius` | `8px` |
| `--card-shadow` | `0 15px 30px 0 hsla(0, 0%, 0%, 0.15)` |
| `--btn-radius` | `4px` |
| `--btn-height` | `40px` (mobile) / `48px` (desktop, observed) |
| `--btn-padding-h` | `auto` (full width of container minus section padding) |

---

## 4. Component Specifications

### 4.1 Component: `PriceCard`

**Purpose:** A single, self-contained pricing card that presents a community invitation, monthly pricing, call-to-action, and feature list. Used as the primary (and only) content element on the pricing page.

#### Variants
- `default` (mobile): Single-column vertical stack — Hero → Pricing → Why Us
- `desktop`: Hero spans full width top; Pricing and Why Us sit side-by-side below

#### States

| State | Visual | Behavior |
|-------|--------|----------|
| Default | Full card rendered as described | Static display |
| Hover on CTA | Button lightens (`hsl(71, 73%, 54%)` → lighter green) | `cursor: pointer` |
| Focus on CTA | Blue focus ring (`2px` outline, offset `2px`) | Keyboard-focusable via `Tab` |
| Active on CTA | Button darkens briefly | On `mousedown`/`Enter`/`Space` |

#### Responsive Behavior

| Breakpoint | Behavior |
|------------|----------|
| `< 640px` (Mobile) | Single column; all three zones stack vertically; card is full-width minus page margins (~`327px` usable) |
| `≥ 640px` (Desktop) | Zone A spans full width; Zone B and Zone C split into two equal columns |

#### Accessibility

**Semantic HTML:**
- Outer container: `<main>` or `<article>`
- Zone A: `<section class="hero">` with `<h1>`
- Zone B: `<section class="pricing">` with `<h2>`
- Zone C: `<section class="why-us">` with `<h3>`

**ARIA:**
- CTA button: `<button>` element (native, not `<p>` as currently implemented)
- `aria-label="Sign up for monthly subscription at $29 per month"` on CTA

**Keyboard Navigation:**
| Key | Action |
|-----|--------|
| `Tab` | Moves focus to the Sign Up button |
| `Enter` | Activates sign-up action |
| `Space` | Activates sign-up action |

**Screen Reader:**
- Heading hierarchy: H1 → H2 → H3 (proper nesting)
- Feature list should use `<ul>` / `<li>` for semantic list announcement
- Price announced as: "Twenty-nine dollars per month"

**Color Contrast (WCAG 2.2 AA):**
| Pair | Ratio | Pass? |
|------|-------|-------|
| White text on `hsl(179, 62%, 43%)` teal bg | ~4.56:1 | ✅ AA (normal text) |
| `hsl(71, 73%, 54%)` green on white bg | ~2.03:1 | ⚠️ Fails AA for normal text — acceptable for large/bold text only |
| `hsl(218, 22%, 67%)` gray on white bg | ~4.08:1 | ⚠️ Close to AA; may need darkening for small text |

---

### 4.2 Component: `HeroSection`

**Purpose:** Introduces the community with a heading, guarantee subhead, and description paragraph. Sets the value proposition before pricing.

#### Content Structure

```
<h1>Join our community</h1>
<p class="guarantee">30-day, hassle-free money back guarantee</p>
<p class="description">Gain access to our full library of tutorials along with 
expert code reviews. Perfect for any developers who are serious about 
honing their skills.</p>
```

#### Styling
- Background: `#ffffff`
- Padding: `25px` horizontal, `25px` top / `30px` bottom
- No border-radius on Zone A alone (inherited from parent card)

---

### 4.3 Component: `PricingSection`

**Purpose:** Displays the monthly subscription price and CTA button on a teal background.

#### Content Structure

```
<h2>Monthly Subscription</h2>
<p class="price"><span class="amount">$29</span> <span class="period">per month</span></p>
<p class="tagline">Full access for less than $1 a day</p>
<button class="cta">Sign Up</button>
```

#### CTA Button States

| State | Background | Text Color | Border | Shadow |
|-------|-----------|------------|--------|--------|
| Default | `hsl(71, 73%, 54%)` | `#ffffff` | none | `0 8px 2px 0 hsla(0, 0%, 0%, 0.08)` (observed) |
| Hover | `hsl(71, 73%, 64%)` (lighter) | `#ffffff` | none | same |
| Focus | same as default | `#ffffff` | `2px solid hsl(228, 45%, 44%)` | same |
| Active | `hsl(71, 73%, 44%)` (darker) | `#ffffff` | none | inset shadow |

#### Button Dimensions
- Width: `100%` of parent (minus padding)
- Height: `40px`
- Border-radius: `4px`
- Font: Karla, 700, `16px`

---

### 4.4 Component: `WhyUsSection`

**Purpose:** Lists the benefits/features included in the subscription to reinforce value.

#### Content Structure

```html
<h3>Why Us</h3>
<ul>
  <li>Tutorials by industry experts</li>
  <li>Peer & expert code review</li>
  <li>Coding exercises</li>
  <li>Access to our GitHub repos</li>
  <li>Community forum</li>
  <li>Flashcard decks</li>
  <li>New videos every week</li>
</ul>
```

> **Note:** Current implementation uses `<p>` tags for each item. Should be refactored to `<ul>/<li>` for accessibility.

#### Styling
- Background: Teal 500 or a slightly lighter/muted variant (visually appears less saturated than Zone B)
- Text color: `#ffffff` at ~85% opacity for list items, full opacity for heading
- No bullet points (list-style: none)
- Line height for list: `1.75` (generous vertical rhythm)
- Item spacing: `~2px` between items (compact)

---

## 5. States & Edge Cases

| Scenario | Handling |
|----------|----------|
| **Very long text / overflow** | Card content should wrap naturally; no truncation needed for static content |
| **Narrow viewport (< 320px)** | Reduce horizontal padding to `20px`; font sizes remain the same |
| **No CSS loaded** | Semantic HTML structure ensures content is still readable |
| **Missing price data** | N/A — static content, no dynamic loading |
| **Reduced motion preference** | No animations in current design — no action needed |

---

## 6. Responsive Breakpoint Map

| Breakpoint | Width | Card Layout | Zone B / C |
|------------|-------|-------------|------------|
| Mobile | 375px (design target) | Single column, full width | Stacked vertically (B on top, C below) |
| Tablet | 640px–1024px | Transition to side-by-side | B and C side-by-side |
| Desktop | 1440px (design target) | Side-by-side B/C | Equal 50/50 split |

---

## 7. Implementation Handoff

### Target Agent
- **Agent:** Static HTML/CSS (no framework needed — this is a pure HTML + CSS component)
- **Files:** `index.html` + `style.css`
- **Font loading:** Google Fonts — `Karla` (weights 400, 700)

### Acceptance Criteria

- [ ] Card renders centered on page with `hsl(204, 43%, 93%)` background
- [ ] White hero section with teal heading, green guarantee, gray body text
- [ ] Teal pricing section with white text, large price, and green CTA button
- [ ] Teal "Why Us" section with white feature list (no bullets)
- [ ] CTA button is a proper `<button>` element (not `<p>`)
- [ ] Feature list uses `<ul>/<li>` elements
- [ ] Heading hierarchy: H1 → H2 → H3
- [ ] CTA button has hover, focus, and active states
- [ ] Responsive: single column at 375px, side-by-side at 640px+
- [ ] Keyboard navigable — Tab reaches CTA, Enter/Space activates it
- [ ] Color contrast meets WCAG 2.2 AA for all text
- [ ] Font: Karla 400/700 from Google Fonts
- [ ] Card has `8px` border-radius and drop shadow
- [ ] Content matches the design text exactly

---

## 8. Discrepancies Between Current Code and Design

| # | Issue | Current State | Required Fix |
|---|-------|--------------|--------------|
| 1 | CTA is a `<p>` tag | `<p>Sign Up</p>` | Change to `<button>Sign Up</button>` |
| 2 | Feature list uses `<p>` tags | Individual `<p>` per item | Wrap in `<ul>` with `<li>` children |
| 3 | No CSS stylesheet | Only inline attribution styles | Create and link `style.css` |
| 4 | Missing semantic roles | Basic sections exist | Add `role` attributes if needed, ensure heading hierarchy |
| 5 | Price not visually structured | `&dollar;29 per month` in single `<p>` | Split into `<span class="amount">$29</span> <span class="period">per month</span>` for styling control |

---

*Specification generated from visual analysis of design assets and style guide.*