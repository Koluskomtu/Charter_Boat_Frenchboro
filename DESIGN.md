---
name: Rugged Maritime
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#44474e'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#74777f'
  outline-variant: '#c4c6cf'
  surface-tint: '#465f88'
  primary: '#002046'
  on-primary: '#ffffff'
  primary-container: '#1b365d'
  on-primary-container: '#87a0cd'
  inverse-primary: '#aec7f7'
  secondary: '#4a6077'
  on-secondary: '#ffffff'
  secondary-container: '#cbe2fc'
  on-secondary-container: '#4f657b'
  tertiary: '#6a5e33'
  on-tertiary: '#ffffff'
  tertiary-container: '#baaa79'
  on-tertiary-container: '#493f17'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#aec7f7'
  on-primary-fixed: '#001b3d'
  on-primary-fixed-variant: '#2e476f'
  secondary-fixed: '#cee5ff'
  secondary-fixed-dim: '#b2c9e2'
  on-secondary-fixed: '#041d30'
  on-secondary-fixed-variant: '#33495e'
  tertiary-fixed: '#f3e2ac'
  tertiary-fixed-dim: '#d6c692'
  on-tertiary-fixed: '#231b00'
  on-tertiary-fixed-variant: '#51461e'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 36px
    fontWeight: '800'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Libre Franklin
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Libre Franklin
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Archivo Narrow
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style
The design system is built to evoke the salt-sprayed, hardworking spirit of the Maine coast. It balances the precision of professional navigation with the weathered, tactile reality of maritime life. The aesthetic is a fusion of **Modern Corporate** and **Functional Industrial**, emphasizing dependability, local expertise, and the thrill of the open Atlantic.

The UI should feel as sturdy as a lobster boat: high-contrast, clearly structured, and devoid of unnecessary flourish. Whitespace is used not just for elegance, but for clarity and "breathing room" amidst high-impact, textured photography. The emotional response is one of safety, reliability, and authentic adventure.

## Colors
The palette is rooted in the deep Atlantic and the rugged tools of the trade. 

- **Primary (Deep Navy):** Represents depth and professional authority. Used for navigation bars, primary headings, and heavy structural elements.
- **Secondary (Slate Blue):** Acts as a bridge between the deep navy and the environment. Used for secondary UI elements and icons.
- **Weathered Wood (Sand):** Provides a natural, tactile contrast to the cool blues. Used for subtle dividers, backgrounds for informational callouts, and secondary accents.
- **Safety Orange:** Reserved strictly for high-priority calls to action and critical status indicators, mimicking the high-visibility gear used at sea.
- **Crisp White:** Ensures the UI remains modern and legible, providing a clean canvas for photography.

## Typography
Typography is inspired by nautical charts and hull numbering. 

**Montserrat** is used for headlines to provide a bold, geometric presence that commands attention. **Libre Franklin** provides a highly legible, dependable body text that feels established and clear. **Archivo Narrow** is utilized for functional labels and "data" points—such as coordinates or boat specs—to evoke the utilitarian efficiency of ship instrumentation.

For large displays, use tight letter spacing to increase the visual weight and "ruggedness" of the headers.

## Layout & Spacing
The layout follows a **Fixed Grid** system on desktop to maintain a composed, editorial feel, transitioning to a fluid model on smaller devices. 

- **Grid:** 12-column grid for desktop; 4-column for mobile.
- **Rhythm:** An 8px linear scale governs all spacing.
- **Padding:** Content should feel uncrowded. Use generous vertical padding (64px+) between sections to allow the high-impact photography to stand out.
- **Visual Breaks:** Use full-width textured image sections to break up long blocks of informational content, grounding the professional data in the physical environment of Maine.

## Elevation & Depth
Depth in this design system is achieved through **Tonal Layers** and **Low-Contrast Outlines** rather than aggressive shadows. 

- **Surface Levels:** The base level is Crisp White (#F8F9FA). Secondary containers use a subtle Slate Blue tint or the Weathered Wood color at very low opacity to define "cards."
- **Shadows:** When used, shadows must be "Heavy & Low"—meaning a small blur radius and higher opacity, mimicking the sharp shadows cast on a sunny day at the docks.
- **Overlays:** Apply a very subtle "salt grain" texture overlay (2-4% opacity) to primary buttons and header backgrounds to reinforce the rugged, weathered brand personality.

## Shapes
The shape language is **Soft (0.25rem)**. While the brand is rugged, purely sharp corners can feel overly aggressive or dated. A slight rounding provides a professional, modern finish while maintaining the "sturdy block" feel of maritime equipment.

- **Buttons:** 4px radius (Soft).
- **Cards/Images:** 8px radius (Large).
- **Icons:** Use thick, 2px stroke weights with squared ends to match the industrial typography.

## Components

### Buttons
- **Primary:** Deep Navy background with White text. Bold Montserrat. Used for main navigation or secondary actions.
- **Action (CTA):** Safety Orange background with White text. Only used for "Book Now" or "Emergency/Contact" to ensure maximum visibility.
- **Secondary:** Transparent with a 2px Deep Navy border.

### Cards
Cards should use a White background with a 1px border of Slate Blue (#4A6076) at 20% opacity. High-impact photography should always sit at the top of the card with no padding, bleed-to-edge.

### Input Fields
Fields use a 2px bottom border rather than a full box to mimic nautical logbooks. Labeling uses the **Archivo Narrow** label style above the field.

### List Items
Use "Chevron-Right" icons in Safety Orange for list bullet points to draw the eye forward through boat features or itinerary details.

### Weathered Textures
Incorporate subtle photographic overlays of rusted metal, weathered wood grain, or canvas textures onto large background containers to provide tactile depth. These should never interfere with the legibility of the typography.