---
name: Studio Aura
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#38393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c8c6c5'
  primary: '#c8c6c5'
  on-primary: '#313030'
  primary-container: '#121212'
  on-primary-container: '#7e7d7d'
  inverse-primary: '#5f5e5e'
  secondary: '#dbc585'
  on-secondary: '#3c2f00'
  secondary-container: '#544511'
  on-secondary-container: '#c9b475'
  tertiary: '#c8c6c8'
  on-tertiary: '#303032'
  tertiary-container: '#121214'
  on-tertiary-container: '#7e7d7f'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#f8e19e'
  secondary-fixed-dim: '#dbc585'
  on-secondary-fixed: '#231b00'
  on-secondary-fixed-variant: '#544511'
  tertiary-fixed: '#e4e2e4'
  tertiary-fixed-dim: '#c8c6c8'
  on-tertiary-fixed: '#1b1b1d'
  on-tertiary-fixed-variant: '#474649'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '300'
    lineHeight: '1.6'
    letterSpacing: 0.01em
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '300'
    lineHeight: '1.6'
  label-md:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.1em
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.2'
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-desktop: 80px
  margin-tablet: 40px
  margin-mobile: 24px
---

## Brand & Style

The design system is rooted in the concept of "Quiet Luxury"—a philosophy that prioritizes substance, heritage, and meticulous detail over overt branding. It targets a discerning clientele who appreciates the intersection of architecture and art. The visual language is inspired by high-end boutique hotels and private galleries, where the environment is designed to recede, allowing the "exhibits" (the interior design projects) to take center stage.

The chosen style is **Minimalism with a focus on Darkspace**. By utilizing a dark, monochromatic foundation, the interface creates a sense of intimacy and exclusivity. Every element is intentional; there is no decoration for the sake of decoration. The emotional response should be one of calm, professional confidence, and timeless elegance. Motion should be used sparingly, favoring slow, cinematic fades and subtle transitions that mimic the experience of walking through a quiet, well-lit gallery.

## Colors

This design system utilizes a "Foundation-First" color strategy, where the primary foundation is built upon deep, layered blacks and charcoals to create depth without relying on traditional light.

*   **Primary (Foundation):** A rich, deep black used for the primary background to establish the "Darkspace" environment.
*   **Secondary (Accent):** A refined Champagne Gold. This is a muted, metallic-inspired tone used for key calls to action, high-level accents, and thin decorative strokes. It is never used in large blocks, only as a delicate highlight.
*   **Tertiary (Slate):** A mid-tone slate gray used for structural elements, dividers, and secondary containers to provide subtle tonal separation from the primary background.
*   **Neutral (Contrast):** An off-white used exclusively for typography and essential UI icons to ensure high legibility while avoiding the harshness of pure white.

## Typography

The typography pairing is a study in contrast between heritage and modernity. 

**Headings** utilize a sophisticated Serif to convey authority and a sense of architectural history. Large display sizes use tight letter-spacing and generous line heights to create an editorial, magazine-like feel.

**Body Text** utilizes a clean, geometric Sans-Serif. To maintain the "Quiet Luxury" aesthetic, body text should primarily use lighter weights (300) with slightly increased line height to maximize readability against dark backgrounds. 

**Labels** and navigational elements are set in uppercase with tracking (letter-spacing) increased to 10% to evoke the feeling of luxury watch branding or high-fashion signage.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** approach for desktop screens to ensure compositions remain balanced and gallery-like, centered within the viewport. 

*   **Grid System:** A 12-column grid is used for desktop and tablet, while a 4-column grid is used for mobile. 
*   **Spacing Rhythm:** An 8px base unit drives all spatial decisions. Large "Darkspace" gaps (80px+) are encouraged between sections to allow the eye to rest and to signify the importance of the content that follows.
*   **Adaptability:** On mobile, margins are tightened, and font sizes are scaled down (see typography tokens) to ensure the sophisticated Serif remains legible without overwhelming the smaller viewport. Imagery should maintain a 4:5 or 16:9 aspect ratio to preserve the professional photography's impact.

## Elevation & Depth

In a dark-themed luxury system, traditional heavy shadows are avoided as they can appear muddy. Instead, depth is conveyed through **Tonal Layers** and **Low-Contrast Outlines**.

*   **Surface Hierarchy:** The primary background is the lowest layer. Surface containers (cards, modals) are rendered in a slightly lighter charcoal (#1C1C1C) to create a subtle lift.
*   **Outlines:** Instead of shadows, use 1px "Ghost Borders"—ultra-thin lines in a muted slate or low-opacity champagne gold—to define the edges of interactive elements.
*   **Interactivity:** When an element is hovered or active, depth is communicated through a shift in the gold accent's opacity or a subtle expansion of the element's inner glow, rather than a physical "lift" shadow.

## Shapes

The shape language is strictly **Sharp (0px)**. 

Sharp corners evoke architectural precision, stone masonry, and bespoke furniture design. This lack of rounding reinforces the "Art Gallery" aesthetic, where frames and pedestals are typically rectilinear. All buttons, input fields, image containers, and decorative dividers must maintain 90-degree angles to preserve the system's structural integrity and formal elegance.

## Components

### Buttons
Primary buttons are rectangular with a solid Champagne Gold background and dark text. Secondary buttons utilize a thin 1px gold border with ghosted text. For the most minimalist interactions, use "Text Links" in uppercase with a subtle gold underline that expands on hover.

### Input Fields
Fields consist of a single bottom border (baseline) in Slate Gray. The label floats above in a small, uppercase Montserrat. Upon focus, the baseline transitions to Champagne Gold.

### Cards & Image Containers
Cards are defined by their content rather than containers. Images should be the hero, with typography placed either directly below or subtly overlaid with a gradient wash. Avoid visible card borders unless necessary for functional grouping; rely on the grid and whitespace to define boundaries.

### Checkboxes & Radios
Custom-styled to be ultra-minimalist. Checkboxes are sharp squares with a simple gold "check" or solid fill. Radios are sharp squares with a smaller nested square when selected, maintaining the geometric rigor of the system.

### Additional Components: The "Gallery Masonry"
A specialized masonry layout component should be used for portfolio projects, allowing for varying image heights while maintaining a consistent gutter, mimicking a curated art wall.