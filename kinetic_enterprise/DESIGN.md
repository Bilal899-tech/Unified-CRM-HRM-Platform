---
name: Kinetic Enterprise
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
  on-surface-variant: '#5a4136'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#8e7164'
  outline-variant: '#e2bfb0'
  surface-tint: '#a04100'
  primary: '#a04100'
  on-primary: '#ffffff'
  primary-container: '#ff6b00'
  on-primary-container: '#572000'
  inverse-primary: '#ffb693'
  secondary: '#5d5e61'
  on-secondary: '#ffffff'
  secondary-container: '#e2e2e5'
  on-secondary-container: '#636467'
  tertiary: '#0054d6'
  on-tertiary: '#ffffff'
  tertiary-container: '#6c94ff'
  on-tertiary-container: '#002b76'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbcc'
  primary-fixed-dim: '#ffb693'
  on-primary-fixed: '#351000'
  on-primary-fixed-variant: '#7a3000'
  secondary-fixed: '#e2e2e5'
  secondary-fixed-dim: '#c6c6c9'
  on-secondary-fixed: '#1a1c1e'
  on-secondary-fixed-variant: '#454749'
  tertiary-fixed: '#dae1ff'
  tertiary-fixed-dim: '#b3c5ff'
  on-tertiary-fixed: '#001849'
  on-tertiary-fixed-variant: '#003fa4'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-padding: 16px
  gutter: 12px
  stack-sm: 4px
  stack-md: 12px
  stack-lg: 24px
---

## Brand & Style

The design system is engineered for high-velocity CRM and HRM environments where clarity and momentum are paramount. The aesthetic follows a **Corporate / Modern** framework infused with **High-Contrast** energy. It balances the serious, reliable nature of enterprise data with a vibrant, motivating "action-first" personality.

The visual language emphasizes:
- **Momentum:** Using high-saturation accents to guide users toward primary conversion and management tasks.
- **Precision:** A strict adherence to grid systems and logical information density.
- **Clarity:** Generous white space and high-contrast typography to reduce cognitive load during complex administrative workflows.

## Colors

The palette is anchored by a "Kinetic Orange," a professional yet high-energy hue designed to draw immediate attention to calls-to-action.

- **Primary (Kinetic Orange):** Used for primary buttons, active navigation states, and critical progress indicators.
- **Secondary (Deep Slate):** Provides a grounding professional contrast for text and iconography, ensuring the UI doesn't feel overly playful.
- **Tertiary (Action Blue):** Reserved for secondary functional links and informational status indicators (e.g., "In Progress").
- **Neutral / Background:** A clean, paper-white base (#FFFFFF) paired with cool-toned light grays (#F8FAFC) for surface layering. 

Semantic colors follow standard conventions: Green for "Active/Success," Red for "Overdue/Alert," and Yellow for "Pending."

## Typography

This design system utilizes a dual-font strategy to differentiate between brand presence and functional utility.

**Hanken Grotesk** is used for headlines. Its sharp, contemporary geometry provides a sense of modern professionalism and "startup energy." Use it for page titles, section headers, and high-level data points.

**Inter** is used for all body text, inputs, and labels. Its high x-height and systematic design make it the industry standard for readability in data-heavy SaaS applications.

**Scalability:**
- On mobile, `headline-lg` is capped at 30px to prevent awkward line breaks.
- All interactive labels use a minimum of 14px to ensure tap-target legibility and accessibility.

## Layout & Spacing

The system uses an **8px Linear Grid** for vertical rhythm and a **4-column Fluid Grid** for mobile layouts.

- **Margins:** Standard mobile screens utilize a 16px outer margin.
- **Gutters:** 12px gutters between columns to maximize screen real estate for CRM tables and list items.
- **Card Spacing:** Horizontal cards (e.g., employee list items) should have a 12px internal padding to maintain a compact, "information-dense" feel without appearing cluttered.
- **Safe Areas:** Adhere to OS-specific safe areas for bottom navigation and top status bars.

## Elevation & Depth

To maintain a "High-Productivity" feel, depth is communicated through **Tonal Layers** supplemented by **Ambient Shadows**.

1.  **Level 0 (Background):** #FFFFFF. The canvas.
2.  **Level 1 (Sub-surface):** #F1F5F9. Used for background of input fields and inactive card states.
3.  **Level 2 (Raised):** #FFFFFF with a 4px blur, 0% offset, 8% opacity black shadow. Used for primary task cards and list items.
4.  **Level 3 (Interactive):** #FFFFFF with an 8px blur, 4px Y-offset, 12% opacity black shadow. Used for floating action buttons (FABs) and active modals.

Avoid heavy borders; use subtle 1px strokes in #E2E8F0 for element separation on the same tonal plane.

## Shapes

The design system employs a **Rounded (Level 2)** shape language. This provides a approachable, modern feel that softens the "coldness" of enterprise data while remaining space-efficient.

- **Standard Components:** 8px (0.5rem) corner radius for buttons, input fields, and cards.
- **Large Containers:** 16px (1rem) corner radius for bottom sheets and modals.
- **Badges/Chips:** Fully pill-shaped (circular ends) to contrast against the more structured rectangular cards of the CRM.

## Components

### Buttons
- **Primary:** Kinetic Orange background, White text. High-contrast, no shadow (unless hovered/active).
- **Secondary:** White background, 1px Kinetic Orange border, Kinetic Orange text.
- **Ghost:** Transparent background, Slate text. Used for "Cancel" or low-priority actions.

### Input Fields
- **Default:** Light gray background (#F8FAFC) with a subtle bottom border.
- **Active:** White background, 1px Kinetic Orange border. Label floats above the field in `label-sm` style.

### CRM Cards
- Background: White (#FFFFFF).
- Border: 1px Gray (#E2E8F0).
- Content: Headline-sm for contact names, Body-md for details (email/phone).
- Right-aligned: Status badges or chevron icons.

### Status Badges
- **Active/Hired:** Soft green background, Deep green text.
- **Lead/Pending:** Soft orange background, Kinetic Orange text.
- **Inactive/Rejected:** Soft gray background, Slate text.
- *Styling:* All badges use `label-sm` font and pill-shaped corners.

### Navigation
- **Bottom Bar:** Blur-effect background (Glassmorphism light) with Kinetic Orange icons for active states.
- **Search Bar:** Always visible at the top of list views, 8px rounded, light gray fill.