---
name: Lumina Duo
colors:
  surface: '#0b141c'
  surface-dim: '#0b141c'
  surface-bright: '#313a43'
  surface-container-lowest: '#060f16'
  surface-container-low: '#141c24'
  surface-container: '#182028'
  surface-container-high: '#222b33'
  surface-container-highest: '#2d363e'
  on-surface: '#dae3ee'
  on-surface-variant: '#bacbb9'
  inverse-surface: '#dae3ee'
  inverse-on-surface: '#29313a'
  outline: '#859585'
  outline-variant: '#3b4a3d'
  surface-tint: '#00e475'
  primary: '#75ff9e'
  on-primary: '#003918'
  primary-container: '#00e676'
  on-primary-container: '#00612e'
  inverse-primary: '#006d35'
  secondary: '#dab9ff'
  on-secondary: '#460283'
  secondary-container: '#602b9d'
  on-secondary-container: '#cfa7ff'
  tertiary: '#e1e4ed'
  on-tertiary: '#2d3137'
  tertiary-container: '#c5c8d1'
  on-tertiary-container: '#50545b'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#62ff96'
  primary-fixed-dim: '#00e475'
  on-primary-fixed: '#00210b'
  on-primary-fixed-variant: '#005226'
  secondary-fixed: '#eedbff'
  secondary-fixed-dim: '#dab9ff'
  on-secondary-fixed: '#2a0053'
  on-secondary-fixed-variant: '#5e289b'
  tertiary-fixed: '#dfe2eb'
  tertiary-fixed-dim: '#c3c6cf'
  on-tertiary-fixed: '#181c22'
  on-tertiary-fixed-variant: '#43474e'
  background: '#0b141c'
  on-background: '#dae3ee'
  surface-variant: '#2d363e'
typography:
  display-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 72px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin-desktop: 80px
  margin-mobile: 20px
  bento-gap: 16px
---

## Brand & Style

The design system is engineered for a high-end creative partnership, balancing technical precision with human-centric warmth. The brand personality is sophisticated, innovative, and deeply collaborative. It avoids the sterility of typical SaaS platforms by introducing organic glassmorphic depth and vibrant, individualistic color accents.

The visual style is **Glassmorphic Minimalism**. It utilizes a "Deep Dark" foundation where content sits on semi-transparent, frosted layers. This creates a sense of physical space and hierarchy through light and blur rather than flat color blocks. The aesthetic feels like a premium digital studio—quietly powerful, meticulously organized, and visually luminous.

## Colors

This design system uses a curated "Double-Accent" palette on a midnight foundation. 

- **Foundation**: A deep midnight navy (#0D1117) serves as the canvas, providing more depth than pure black.
- **Rustam Accent**: Vibrant Emerald (#00E676) represents energy and precision. It is used for action items and highlights associated with one half of the duo.
- **Sabahat Accent**: Electric Violet (#BB86FC) represents creativity and elegance. It is used for highlights associated with the other half.
- **Duo Gradients**: Collaborative sections use a linear blend of both accents to symbolize the "gradient merge" of their combined skillsets.
- **Glass Surfaces**: Surfaces are defined by a white-tinted transparency (Alpha 4-8%) rather than solid grays to maintain the frosted glass effect.

## Typography

Typography focuses on high-contrast scaling to create a dramatic, editorial feel. **Plus Jakarta Sans** provides a modern, slightly rounded geometric character for headlines, making the brand feel approachable yet professional. **Inter** is used for body text and functional UI elements due to its exceptional legibility at small sizes.

Large display headings should use tighter letter spacing to create a "locked-in" visual impact. Narrative text (body) uses generous line heights to ensure readability against dark, blurred backgrounds.

## Layout & Spacing

The design system employs a **Bento-grid** philosophy. Content is organized into modular containers of varying sizes that snap to a 12-column grid. This creates a balanced but dynamic rhythm suitable for a portfolio.

- **Desktop**: 12-column grid with 80px side margins. Bento cards span columns in increments of 3 (3, 6, 9, 12).
- **Tablet**: 8-column grid with 40px margins. 
- **Mobile**: Single-column vertical stack with 20px margins.

Spacing follows a 4px baseline, with most component gaps utilizing 16px (bento-gap) to maintain a cohesive density.

## Elevation & Depth

Depth is achieved through **Glassmorphism** and **Backdrop Blurs**. Instead of traditional shadows, elevation is communicated through the opacity of the glass surface and a subtle "Inner Glow" (a 1px semi-transparent white border on the top and left edges).

- **Level 1 (Base)**: Midnight background.
- **Level 2 (Cards)**: 6% white fill, 20px Backdrop Blur, 1px border (10% white).
- **Level 3 (Modals/Navigation)**: 12% white fill, 40px Backdrop Blur, subtle outer glow matching the primary or secondary accent color.

Floating elements use "Spotlight" gradients—soft, low-opacity radial blurs behind cards that highlight active or featured content.

## Shapes

The design system uses a **Rounded** shape language to soften the "tech" feel. 
- **Standard Cards**: 1rem (16px) corner radius. 
- **Large Bento Containers**: 1.5rem (24px) for a distinct, premium look.
- **Buttons/Interactive Chips**: Fully rounded (pill-shaped) to differentiate from layout containers.

Borders must always be thin (1px) and use low-contrast, semi-transparent colors to maintain the glass effect.

## Components

### Navigation Bar
A floating, pill-shaped glass container. Active states are indicated by a gradient background (Emerald to Violet) and white text. Non-active links use a neutral gray that brightens on hover.

### Bento Cards
The primary content vessel. Each card features an internal padding of 24px-32px. Cards can have "Spotlight" states where the border color transitions to an accent gradient upon hover.

### Hero Section
Center-aligned typography featuring "Display XL" text. Primary CTAs use high-saturation gradients, while secondary CTAs use a "Ghost Glass" style (transparent background with a thin white border).

### Collaborative Project Cards
Specialized cards for joint work. These feature a "Gradient Merge" footer or border-bottom that transitions from Emerald (Left) to Violet (Right), visually signifying the duo's partnership.

### Spotlight Grids
A grid of smaller cards (chips or icons) that use a mouse-following radial gradient to reveal "hidden" frosted details, emphasizing the human-centric, interactive nature of the portfolio.