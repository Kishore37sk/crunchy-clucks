---
name: The Design System
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1b1b1b'
  on-surface-variant: '#5c4039'
  inverse-surface: '#303030'
  inverse-on-surface: '#f1f1f1'
  outline: '#916f68'
  outline-variant: '#e6bdb4'
  surface-tint: '#b62400'
  primary: '#ac2100'
  on-primary: '#ffffff'
  primary-container: '#d82d01'
  on-primary-container: '#fff4f2'
  inverse-primary: '#ffb4a3'
  secondary: '#6b5e24'
  on-secondary: '#ffffff'
  secondary-container: '#f1e098'
  on-secondary-container: '#6f6228'
  tertiary: '#575959'
  on-tertiary: '#ffffff'
  tertiary-container: '#707171'
  on-tertiary-container: '#f6f6f6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad2'
  primary-fixed-dim: '#ffb4a3'
  on-primary-fixed: '#3d0600'
  on-primary-fixed-variant: '#8b1900'
  secondary-fixed: '#f4e29b'
  secondary-fixed-dim: '#d7c681'
  on-secondary-fixed: '#211b00'
  on-secondary-fixed-variant: '#52460e'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#f9f9f9'
  on-background: '#1b1b1b'
  surface-variant: '#e2e2e2'
typography:
  headline-xl:
    fontFamily: Epilogue
    fontSize: 84px
    fontWeight: '900'
    lineHeight: '1.0'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Epilogue
    fontSize: 56px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 20px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-xl:
    fontFamily: Epilogue
    fontSize: 18px
    fontWeight: '700'
    lineHeight: '1.0'
  label-md:
    fontFamily: Epilogue
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.0'
spacing:
  base: 8px
  section-padding: 80px
  gutter: 24px
  container-max: 1280px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

The design system is built to capture the high-octane energy of a premium fried chicken establishment. It prioritizes appetite appeal and immediate action through a "Maximalist-Clean" aesthetic. This style combines the raw, unapologetic impact of **Brutalism**—specifically through heavy borders and massive type—with the polished execution of **Modern High-Contrast** design.

The target audience is looking for comfort food with a modern edge. The UI should feel loud but organized, evoking a sense of heat, crunch, and satisfaction. Large-scale photography is the hero, while the interface acts as a high-visibility framework that guides the user toward conversion.

## Colors

The color palette is aggressive and warm, utilizing the psychological triggers of red and yellow to stimulate appetite. 

- **Primary Red (#D82D01):** Used exclusively for high-priority calls to action, branding elements, and critical interaction states.
- **Secondary Sun-Yellow (#F8E69E):** The primary canvas color. It replaces standard whites for a warmer, more "toasted" feel that differentiates the brand from sterile competitors.
- **Neutral Black (#000000):** Provides the structural "ink." It is used for heavy borders and typography to ensure maximum readability and punch.
- **Fidelity White (#FFFFFF):** Reserved for card backgrounds or specific negative space within dark sections to ensure food photography pops without color contamination.

## Typography

Typography is the primary voice of this design system. We use **Epilogue** for its geometric, heavy-weight presence in headlines. It should be used at extreme weights (800+) to convey strength and "crunch." Tight letter-spacing on larger headings is mandatory to maintain a compact, impactful look.

**Be Vietnam Pro** serves as the body typeface, chosen for its contemporary warmth and high legibility at smaller sizes. It balances the aggression of the headlines with a friendly, approachable tone for menu descriptions and functional text.

## Layout & Spacing

This design system utilizes a **12-column fixed grid** for desktop, centering the content within a 1280px container to maintain control over large-scale imagery. 

Spacing is generous but intentional. Section vertical padding is kept high (80px+) to allow the high-energy elements room to breathe. We utilize a "Stack" rhythm where related elements (like a chicken wing name and its price) are tightly coupled with 12px, while distinct menu categories are separated by 48px or more. 

The fixed 'Order Online' callout sits at the top right or bottom right of the viewport, detached from the grid to maintain its status as the most important persistent action.

## Elevation & Depth

In alignment with the high-energy, brutalist-inspired style, this design system avoids soft, ambient shadows. Depth is created through **Bold Borders** and **Hard Shadows**.

- **Hard Shadows:** High-priority elements like "Add to Cart" or "Order Online" buttons use a 4px-8px offset shadow in #000000 with 100% opacity, creating a physical, sticker-like appearance.
- **Bold Borders:** Use 2px to 4px black borders for cards and containers. This creates a comic-book or "pop-art" clarity that fits the fried chicken vibe.
- **Tonal Layering:** Large blocks of Primary Red can be used as backgrounds for secondary sections to create a clear visual break from the Sun-Yellow main background.

## Shapes

The shape language is primarily **Sharp (0px)**. This reinforces the "bold" and "industrial" feel of a high-volume kitchen. Square corners for buttons, images, and containers suggest stability and confidence.

For specific interactive elements like "Chips" (food categories) or certain icons, a "Pill" shape may be used as an accent to break the monotony of hard angles, but the primary structural elements must remain sharp.

## Components

- **Buttons:** Large, rectangular blocks with 4px black borders. The primary button is #D82D01 with white text. It should feature a "lift" animation on hover (moving -4px up and left) to reveal a hard black shadow underneath.
- **Cards:** Used for menu items. These feature a 2px black border, #FFFFFF background, and the image taking up the top 60% of the card. The price is always displayed in Epilogue Bold.
- **Order Online Callout:** A fixed, high-contrast element. It should be styled as a "floating badge" or a persistent bar that uses the Primary Red background to ensure it is never lost against the Sun-Yellow page.
- **Inputs:** Simple white fields with 2px black borders. Focused states turn the border Red.
- **Chips:** Used for dietary labels (e.g., "Spicy," "Vegan"). These are the only elements allowed to have a Pill-shape, using #000000 background with #FFFFFF text for maximum contrast.
- **Sticky Header:** Transparent on scroll-start, snapping to a solid #F8E69E background with a 2px bottom border once the user scrolls beyond the hero section.