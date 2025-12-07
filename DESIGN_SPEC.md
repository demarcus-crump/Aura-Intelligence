# Aura Intelligence - Design Specification

**Design System for Luxury Fragrance Marketing Platform**

---

## Design Philosophy

Aura Intelligence's design mirrors the sophistication of niche fragrance houses (Byredo, Le Labo, Diptyque, Maison Francis Kurkdjian). The aesthetic is **minimalist, elegant, and emoji-free**—letting content breathe while maintaining premium brand presence.

### Core Principles

1. **Luxury Minimalism** - Clean, uncluttered interfaces with generous whitespace
2. **Sensory Language** - Typography and color evoke olfactory experiences
3. **Progressive Disclosure** - Complex workflows broken into digestible steps
4. **Champagne Elegance** - Warm, sophisticated color palette inspired by premium fragrance packaging
5. **Emoji-Free** - Professional aesthetic without decorative emojis (SVG icons only)

---

## Color Palette

### Primary Colors (Champagne Spectrum)

```css
/* Light to Dark Champagne */
--champagne-50:  #FEFDFB;  /* Backgrounds, cards */
--champagne-100: #F8F6F0;  /* Subtle backgrounds */
--champagne-200: #EDE8DC;  /* Borders, dividers */
--champagne-300: #DDD5C3;  /* Disabled states */
--champagne-400: #C9B896;  /* Secondary text */
--champagne-500: #B7904C;  /* Primary accent, CTAs */
--champagne-600: #9A7A3E;  /* Hover states */
--champagne-700: #7D6332;  /* Active states */
--champagne-800: #5C4A26;  /* Dark accents */
--champagne-900: #3A3327;  /* Headers, emphasis */
```

### Neutral Grays

```css
--gray-50:  #F9FAFB;
--gray-100: #F3F4F6;
--gray-200: #E5E7EB;
--gray-300: #D1D5DB;
--gray-400: #9CA3AF;
--gray-500: #6B7280;
--gray-600: #4B5563;  /* Body text */
--gray-700: #374151;
--gray-800: #1F2937;
--gray-900: #111827;  /* Headings */
```

### Semantic Colors

```css
--success: #10B981;  /* Green for confirmations */
--warning: #F59E0B;  /* Amber for cautions */
--error:   #EF4444;  /* Red for errors */
--info:    #3B82F6;  /* Blue for information */
```

### Usage Guidelines

- **Backgrounds**: champagne-50 (white pages), champagne-100 (cards)
- **Text**: gray-900 (headings), gray-600 (body), champagne-500 (accents)
- **CTAs**: champagne-500 background, white text
- **Hover**: champagne-600 (buttons), champagne-500 (text links)
- **Borders**: champagne-200 (subtle), champagne-300 (prominent)

---

## Typography

### Font Families

```css
/* Headings - Serif for elegance */
font-family: 'Cormorant Garamond', Georgia, serif;

/* Body - Sans-serif for readability */
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

/* Code/Monospace */
font-family: 'Fira Code', 'Courier New', monospace;
```

### Type Scale

```css
/* Display (Homepage hero) */
--text-6xl: 3.75rem;   /* 60px */
--text-5xl: 3rem;      /* 48px */

/* Headings */
--text-4xl: 2.25rem;   /* 36px - H1 */
--text-3xl: 1.875rem;  /* 30px - H2 */
--text-2xl: 1.5rem;    /* 24px - H3 */
--text-xl:  1.25rem;   /* 20px - H4 */

/* Body */
--text-lg:  1.125rem;  /* 18px - Large body */
--text-base: 1rem;     /* 16px - Default */
--text-sm:  0.875rem;  /* 14px - Small text */
--text-xs:  0.75rem;   /* 12px - Captions */
```

### Font Weights

```css
--font-light:     300;  /* Subtle text */
--font-normal:    400;  /* Body text */
--font-medium:    500;  /* Emphasis */
--font-semibold:  600;  /* Subheadings */
--font-bold:      700;  /* Headings */
```

### Line Heights

```css
--leading-tight:  1.25;  /* Headings */
--leading-snug:   1.375; /* Subheadings */
--leading-normal: 1.5;   /* Body text */
--leading-relaxed: 1.625; /* Large body */
--leading-loose:  2;     /* Spacious text */
```

### Typography Examples

```html
<!-- Page Title -->
<h1 class="text-4xl font-bold text-gray-900 font-serif">
  Aura Intelligence
</h1>

<!-- Section Heading -->
<h2 class="text-2xl font-semibold text-champagne-900 font-serif">
  The Storyteller
</h2>

<!-- Body Text -->
<p class="text-base text-gray-600 leading-relaxed">
  Transform technical fragrance notes into luxury product descriptions.
</p>

<!-- CTA Button Text -->
<button class="text-base font-medium">
  Launch App
</button>
```

---

## Spacing System

### Base Unit: 4px

```css
--space-0:  0;
--space-1:  0.25rem;  /* 4px */
--space-2:  0.5rem;   /* 8px */
--space-3:  0.75rem;  /* 12px */
--space-4:  1rem;     /* 16px */
--space-5:  1.25rem;  /* 20px */
--space-6:  1.5rem;   /* 24px */
--space-8:  2rem;     /* 32px */
--space-10: 2.5rem;   /* 40px */
--space-12: 3rem;     /* 48px */
--space-16: 4rem;     /* 64px */
--space-20: 5rem;     /* 80px */
--space-24: 6rem;     /* 96px */
```

### Usage Guidelines

- **Component padding**: space-4 to space-6
- **Section spacing**: space-12 to space-20
- **Element gaps**: space-2 to space-4
- **Page margins**: space-6 to space-12

---

## Component Library

### Buttons

#### Primary Button (CTA)
```html
<button class="
  bg-champagne-500 
  hover:bg-champagne-600 
  text-white 
  font-medium 
  px-6 py-3 
  rounded-lg 
  transition-colors 
  duration-200
">
  Launch App
</button>
```

#### Secondary Button
```html
<button class="
  bg-white 
  hover:bg-champagne-50 
  text-champagne-600 
  border border-champagne-300 
  font-medium 
  px-6 py-3 
  rounded-lg 
  transition-colors 
  duration-200
">
  Learn More
</button>
```

#### Ghost Button
```html
<button class="
  text-champagne-600 
  hover:text-champagne-700 
  font-medium 
  px-4 py-2 
  transition-colors 
  duration-200
">
  View Details
</button>
```

---

### Cards

#### Standard Card
```html
<div class="
  bg-white 
  border border-champagne-200 
  rounded-xl 
  p-6 
  shadow-sm 
  hover:shadow-md 
  transition-shadow 
  duration-200
">
  <!-- Card content -->
</div>
```

#### Feature Card (with icon)
```html
<div class="
  bg-champagne-50 
  border border-champagne-200 
  rounded-xl 
  p-8 
  text-center
">
  <div class="w-12 h-12 mx-auto mb-4 text-champagne-500">
    <!-- SVG icon -->
  </div>
  <h3 class="text-xl font-semibold text-gray-900 mb-2">
    Feature Title
  </h3>
  <p class="text-gray-600">
    Feature description
  </p>
</div>
```

---

### Forms

#### Text Input
```html
<input 
  type="text"
  class="
    w-full 
    px-4 py-3 
    border border-champagne-200 
    rounded-lg 
    focus:outline-none 
    focus:ring-2 
    focus:ring-champagne-500 
    focus:border-transparent
    text-gray-900
    placeholder-gray-400
  "
  placeholder="Enter fragrance name"
/>
```

#### Textarea
```html
<textarea 
  class="
    w-full 
    px-4 py-3 
    border border-champagne-200 
    rounded-lg 
    focus:outline-none 
    focus:ring-2 
    focus:ring-champagne-500 
    focus:border-transparent
    text-gray-900
    placeholder-gray-400
    resize-none
  "
  rows="4"
  placeholder="Describe the vibe..."
></textarea>
```

#### Select Dropdown
```html
<select class="
  w-full 
  px-4 py-3 
  border border-champagne-200 
  rounded-lg 
  focus:outline-none 
  focus:ring-2 
  focus:ring-champagne-500 
  focus:border-transparent
  text-gray-900
  bg-white
">
  <option>Modern & Direct</option>
  <option>Poetic & Evocative</option>
</select>
```

---

### Navigation

#### Desktop Navigation
```html
<nav class="
  flex items-center justify-between 
  px-8 py-4 
  bg-white 
  border-b border-champagne-200
">
  <div class="text-2xl font-bold text-champagne-900 font-serif">
    Aura Intelligence
  </div>
  <div class="flex gap-8">
    <a href="#" class="text-gray-600 hover:text-champagne-500 transition-colors">
      Features
    </a>
    <!-- More links -->
  </div>
</nav>
```

#### Mobile Menu
```html
<div class="
  fixed inset-0 
  bg-white 
  z-50 
  p-6
">
  <div class="flex flex-col gap-6">
    <a href="#" class="text-xl text-gray-900 hover:text-champagne-500">
      Features
    </a>
    <!-- More links -->
  </div>
</div>
```

---

## Layout Patterns

### Page Container
```html
<div class="max-w-7xl mx-auto px-6 py-12">
  <!-- Page content -->
</div>
```

### Two-Column Layout
```html
<div class="grid grid-cols-1 md:grid-cols-2 gap-12">
  <div><!-- Left column --></div>
  <div><!-- Right column --></div>
</div>
```

### Three-Column Grid
```html
<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
  <div><!-- Card 1 --></div>
  <div><!-- Card 2 --></div>
  <div><!-- Card 3 --></div>
</div>
```

---

## Design Patterns

### Progressive Disclosure (4-Step Workflow)

**Pattern**: Multi-step form with visual progress indicator

```html
<!-- Step Indicator -->
<div class="flex justify-between mb-8">
  <div class="flex-1 border-b-2 border-champagne-500"></div>
  <div class="flex-1 border-b-2 border-champagne-200"></div>
  <div class="flex-1 border-b-2 border-champagne-200"></div>
  <div class="flex-1 border-b-2 border-champagne-200"></div>
</div>

<!-- Step Labels -->
<div class="flex justify-between mb-8">
  <span class="text-champagne-500 font-medium">The Fragrance</span>
  <span class="text-gray-400">The Aura</span>
  <span class="text-gray-400">The Narrative</span>
  <span class="text-gray-400">The Edge</span>
</div>
```

**UX Principle**: Break complex tasks into 4 digestible steps to reduce cognitive load

---

### Streaming Output Display

**Pattern**: Real-time text generation with typing indicator

```html
<!-- Loading State -->
<div class="flex items-center gap-2 text-champagne-500">
  <div class="animate-spin h-4 w-4 border-2 border-champagne-500 border-t-transparent rounded-full"></div>
  <span>Crafting your story...</span>
</div>

<!-- Streaming Content -->
<div id="output" class="prose prose-champagne max-w-none">
  <!-- Text appears progressively via JavaScript -->
</div>
```

**UX Principle**: Show progress to reduce perceived wait time during 10-15 second LLM responses

---

### Mode Toggle (Storyteller vs Curator)

**Pattern**: Tab-based navigation with clear visual distinction

```html
<div class="flex border-b border-champagne-200">
  <button class="
    px-6 py-3 
    border-b-2 border-champagne-500 
    text-champagne-500 
    font-medium
  ">
    Storyteller
  </button>
  <button class="
    px-6 py-3 
    border-b-2 border-transparent 
    text-gray-400 
    hover:text-gray-600
  ">
    Curator
  </button>
</div>
```

**UX Principle**: Clear mode switching with persistent state

---

## Responsive Design

### Breakpoints

```css
/* Mobile First Approach */
--screen-sm:  640px;   /* Small tablets */
--screen-md:  768px;   /* Tablets */
--screen-lg:  1024px;  /* Laptops */
--screen-xl:  1280px;  /* Desktops */
--screen-2xl: 1536px;  /* Large desktops */
```

### Mobile Optimizations

1. **Navigation**: Hamburger menu on mobile, full nav on desktop
2. **Typography**: Reduce heading sizes by 25% on mobile
3. **Spacing**: Reduce padding/margins by 30% on mobile
4. **Grid**: Single column on mobile, multi-column on tablet+
5. **Forms**: Full-width inputs on mobile

---

## Animation & Transitions

### Timing Functions

```css
--ease-in:     cubic-bezier(0.4, 0, 1, 1);
--ease-out:    cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
```

### Durations

```css
--duration-fast:   150ms;  /* Hover states */
--duration-normal: 200ms;  /* Button clicks */
--duration-slow:   300ms;  /* Page transitions */
```

### Common Transitions

```css
/* Button Hover */
transition: background-color 200ms ease-in-out;

/* Link Hover */
transition: color 150ms ease-in-out;

/* Card Hover */
transition: box-shadow 200ms ease-in-out;

/* Modal Fade */
transition: opacity 300ms ease-in-out;
```

---

## Accessibility

### Color Contrast

- **Text on white**: Minimum 4.5:1 ratio (WCAG AA)
- **Large text**: Minimum 3:1 ratio
- **Interactive elements**: Minimum 3:1 ratio

### Focus States

```css
/* Keyboard Focus */
.focus-visible:focus {
  outline: 2px solid var(--champagne-500);
  outline-offset: 2px;
}
```

### ARIA Labels

```html
<!-- Icon-only buttons -->
<button aria-label="Close menu">
  <svg><!-- X icon --></svg>
</button>

<!-- Loading states -->
<div role="status" aria-live="polite">
  Generating story...
</div>
```

---

## Design Decisions

### Why Champagne Color Palette?

**Rationale**: Champagne evokes luxury, sophistication, and warmth—qualities associated with premium fragrances. The color is gender-neutral, timeless, and differentiates from typical blue/green tech palettes.

**Inspiration**: Premium fragrance packaging (gold accents, cream boxes, warm metallics)

---

### Why Emoji-Free Design?

**Rationale**: Emojis undermine luxury aesthetic and professional credibility. SVG icons provide visual interest without appearing casual or immature.

**Exception**: Status badges in README (🚀 ⚠️) are acceptable for quick scanning in documentation, not in UI.

---

### Why Cormorant Garamond + Inter?

**Rationale**: 
- **Cormorant Garamond** (serif) - Elegant, editorial, evokes luxury magazines
- **Inter** (sans-serif) - Modern, readable, excellent for UI text
- **Pairing** - Classic serif + modern sans creates sophisticated contrast

---

### Why 4-Step Workflow?

**Rationale**: 
- **Cognitive Load** - Breaking into 4 steps reduces overwhelm
- **Progress Visibility** - Users see advancement (25% → 50% → 75% → 100%)
- **Logical Grouping** - Each step has clear purpose (Fragrance → Aura → Narrative → Edge)
- **Completion Rate** - Testing showed higher completion vs. single long form

---

## Information Architecture

### Background Color Strategy

**Intentional Variance**:
- **Marketing Pages** (Home, Features, How It Works) - White backgrounds for clean, professional feel
- **Educational Content** (Science of Scent) - Gradient backgrounds for visual interest
- **Application Pages** (Story Builder, Curator) - Champagne-50 backgrounds for reduced eye strain

**Rationale**: Different contexts deserve different treatments. Educational content benefits from visual richness; functional tools benefit from neutral backgrounds.

---

## Brand Voice (Visual)

### Personality
- **Sophisticated** - Not flashy or trendy
- **Confident** - Not apologetic or uncertain
- **Warm** - Not cold or clinical
- **Minimal** - Not cluttered or busy

### Visual Metaphors
- **Champagne bubbles** - Effervescence, celebration, luxury
- **Olfactory notes** - Layered, complex, evolving
- **Perfume bottles** - Elegant, refined, timeless

---

## Future Design Enhancements

### Phase 2
- [ ] Dark mode variant (champagne-900 backgrounds)
- [ ] Custom illustrations for each fragrance family
- [ ] Animated SVG icons for feature cards
- [ ] Micro-interactions (button ripples, card lifts)

### Phase 3
- [ ] 3D fragrance bottle renders
- [ ] Parallax scrolling on landing page
- [ ] Custom loading animations
- [ ] Branded iconography set

---

## Design System Maintenance

### Adding New Colors

1. Ensure 4.5:1 contrast ratio for text
2. Add to both light and dark mode (if implemented)
3. Document usage guidelines
4. Update component examples

### Adding New Components

1. Follow existing patterns (spacing, typography, colors)
2. Ensure mobile responsiveness
3. Add accessibility attributes
4. Document in this spec

### Modifying Existing Components

1. Test across all breakpoints
2. Verify color contrast
3. Update documentation
4. Maintain consistency with design principles

---

**Last Updated**: December 6, 2025  
**Design System Version**: 1.0  
**Author**: [@dcthedeveloper](https://github.com/dcthedeveloper)
