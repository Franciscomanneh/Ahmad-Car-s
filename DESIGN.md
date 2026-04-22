---
name: Premium Automotive Interface
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#45464d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#0040e0'
  on-secondary: '#ffffff'
  secondary-container: '#2e5bff'
  on-secondary-container: '#efefff'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#171c1f'
  on-tertiary-container: '#808488'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#dde1ff'
  secondary-fixed-dim: '#b8c3ff'
  on-secondary-fixed: '#001356'
  on-secondary-fixed-variant: '#0035be'
  tertiary-fixed: '#dfe3e7'
  tertiary-fixed-dim: '#c3c7cb'
  on-tertiary-fixed: '#171c1f'
  on-tertiary-fixed-variant: '#43474b'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-xl:
    fontFamily: Inter
    fontSize: 60px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  stack-xs: 4px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  stack-xl: 64px
---

## Brand & Style

The brand personality of this design system is defined by precision, transparency, and understated luxury. It targets a discerning audience that values efficiency and high-quality craftsmanship, moving away from high-pressure sales tactics toward a consultative, tech-forward experience.

The design style is a sophisticated blend of **Minimalism** and **Subtle Glassmorphism**. We prioritize generous whitespace to allow high-resolution vehicle imagery to breathe, while employing translucent layers to create a sense of depth and modernity. The overall emotional response should be one of absolute trust—conveyed through crystalline clarity and a meticulous attention to detail in every interaction.

## Colors

The palette is anchored by a **Deep Navy (#0F172A)**, providing a stable, professional foundation that evokes authority and heritage. This is contrasted by a **Vibrant Electric Blue (#2E5BFF)**, used sparingly for primary actions and technical highlights to signal innovation and energy.

The background ecosystem utilizes a tiered neutral system, starting with a clean white for primary surfaces and shifting to a soft slate for secondary containers. This creates a logical hierarchy that guides the user's eye toward call-to-action elements without visual fatigue. Color is used as a tool for clarity, never for decoration.

## Typography

This design system utilizes **Inter** exclusively to maintain a utilitarian yet high-end aesthetic. The typeface's tall x-height and neutral character provide exceptional legibility across technical specification sheets and price breakdowns.

Hierarchy is established through significant weight shifts rather than excessive size variations. Display headings use a tight letter-spacing and bold weights to mimic the branding found in premium performance automotive logos. Labels and small metadata should be set in Medium or Semibold weights to ensure they remain legible even at smaller scales or when placed on translucent glass backgrounds.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model for desktop to ensure the car inventory remains presented in a curated, gallery-like fashion. We utilize a 12-column grid with a 1280px maximum container width.

Spacing is based on an 8px rhythmic scale. We prioritize "breathable" layouts, specifically using larger vertical stack spacing (32px+) between distinct content sections like "Vehicle Overview" and "Financing Options." Gutters are kept wide at 24px to prevent high-density data tables from feeling cluttered. On mobile, margins compress to 16px to maximize the real estate for imagery.

## Elevation & Depth

Depth in this design system is achieved through **Subtle Glassmorphism** and **Ambient Shadows**. Instead of heavy black shadows, we use extra-diffused, low-opacity shadows (6-10% opacity) tinted with the primary navy hue to create a natural, "floating" effect.

Floating navigation bars and vehicle filter panels should utilize a `backdrop-filter: blur(12px)` with a semi-transparent white fill (80% opacity). To enhance the premium feel, these glass elements should have a 1px solid border in a very light slate or white to define their edges against high-contrast photography. This layering communicates a clear physical hierarchy where the most important interactive tools sit closest to the user.

## Shapes

The shape language is consistently **Rounded**, using a base radius of 12px for standard components and 16px (rounded-lg) for large containers like car cards and modal overlays.

This softness balances the "technical" nature of the navy color and Inter typography, making the interface feel approachable and human. Interior elements within a card (like small tags or buttons) should utilize the 8px (rounded-sm) radius to maintain a nested visual harmony. Heavy objects like hero images or map views should always carry the maximum 16px radius.

## Components

### Buttons
Primary buttons use the Deep Navy background with white text. For the "Electric Blue" accent, use it for "high-intent" actions like "Book Test Drive" or "Apply for Financing." Secondary buttons should be ghost-styled with a 1px border and a subtle hover state using a 5% navy fill.

### Cards
Inventory cards are the core of the experience. They feature a 16px radius, a subtle 1px border, and a soft ambient shadow. Typography inside cards must be high-contrast, with the price clearly emphasized in a Semibold weight.

### Input Fields
Inputs use a soft-grey background with no initial border; they transition to a 1px Electric Blue border on focus. This "quiet" default state reduces visual noise in long credit application forms.

### Chips & Status Indicators
Vehicle status (e.g., "New Arrival," "Certified Pre-Owned") should be displayed in small, pill-shaped chips using the primary Navy for high-contrast or a light Slate for less urgent info.

### Glass Navigation
The top navigation bar should remain sticky, utilizing the glassmorphism effect to allow the vehicle images to scroll underneath, maintaining context while providing constant access to search and contact tools.