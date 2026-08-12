---
name: Lima Sur Precision
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#38393a'
  surface-container-lowest: '#0d0e0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#292a2a'
  surface-container-highest: '#343535'
  on-surface: '#e3e2e2'
  on-surface-variant: '#d6c2c1'
  inverse-surface: '#e3e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#9f8d8c'
  outline-variant: '#524343'
  surface-tint: '#fab5b5'
  primary: '#fab5b5'
  on-primary: '#4f2324'
  primary-container: '#be8181'
  on-primary-container: '#471d1e'
  inverse-primary: '#855050'
  secondary: '#c6c6c7'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b4b5b5'
  tertiary: '#6cd2ff'
  on-tertiary: '#003547'
  tertiary-container: '#149cc8'
  on-tertiary-container: '#002e3e'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad9'
  primary-fixed-dim: '#fab5b5'
  on-primary-fixed: '#350f11'
  on-primary-fixed-variant: '#693939'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#bfe9ff'
  tertiary-fixed-dim: '#6cd2ff'
  on-tertiary-fixed: '#001f2a'
  on-tertiary-fixed-variant: '#004d65'
  background: '#121414'
  on-background: '#e3e2e2'
  surface-variant: '#343535'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  title-md:
    fontFamily: Montserrat
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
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
  label-technical:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  container-max: 1280px
---

## Brand & Style
The design system is engineered for **Automotriz Lima Sur**, a premier automotive workshop in Lima, Peru. The brand personality is rooted in mechanical precision, reliability, and robust engineering. The target audience consists of discerning car owners who value technical expertise over low-cost alternatives.

The visual style follows a **Corporate Modern** aesthetic with **Tactile/Industrial** accents. It utilizes deep, grounded tones to establish a sense of physical stability, while employing high-visibility technical accents to highlight critical information and calls to action. The UI evokes the feeling of a high-end garage: clean, organized, and technologically advanced.

## Colors
This design system utilizes a dark-mode-first approach to mirror the professional environment of a modern automotive bay. 

- **Primary (Oxidized Red):** A muted, industrial red used for primary actions and brand identifiers. It suggests heat, power, and mechanical urgency without being aggressive.
- **Secondary (Pure White):** Used for high-impact contrast, primary text, and key structural highlights to ensure maximum legibility against the dark base.
- **Accent (Electric Cyan):** Reserved strictly for technical data, progress indicators, and specific interactive states. This cool-toned blue-cyan provides a modern, high-tech contrast to the warmer primary.
- **Neutral (Cool Slate):** A range of balanced grays used for secondary text and borders to maintain a technical, clean-room feel.

## Typography
The typography is a mix of authoritative geometric forms and high-utility functional scripts. 

**Montserrat** is used for headings to convey strength and architectural stability. **Inter** handles the bulk of the content for maximum readability in variable lighting conditions. **JetBrains Mono** is introduced for technical data, VIN numbers, and service codes to reinforce the workshop's technical "expert" persona. 

Headings should use tight letter spacing to appear more "impactful" and "heavy." All labels for measurements or data points should use the monospaced technical font.

## Layout & Spacing
The layout uses a **Fluid Grid** system based on an 8px base unit. This ensures all elements align to a technical "blueprint" rhythm.

- **Desktop:** 12-column grid with 24px gutters. Content is centered in a max-width container to maintain focus.
- **Mobile:** 4-column grid with 16px margins.
- **Rhythm:** Generous vertical whitespace between service sections to prevent the UI from feeling cluttered, reflecting an organized workshop environment. 

Use padding aggressively within cards to ensure technical details have "room to breathe," preventing the information-dense automotive data from overwhelming the user.

## Elevation & Depth
Depth is conveyed through **Tonal Layers** and **Ambient Shadows**. Surfaces are not just flat; they are "stacked" like modular tool chests.

1.  **Base Layer:** Darker container tones serve as the floor.
2.  **Surface Layer:** Cards and containers use defined container tones to establish hierarchy.
3.  **Raised Layer:** Interactive elements use a subtle 1px border of #FFFFFF at a low opacity to catch the "rim light," mimicking metallic edges.

Shadows are dark, wide, and diffused, giving the impression that components have physical weight and are sitting firmly on the surface.

## Shapes
The shape language balances modern approachability with industrial rigidity. 

A **Rounded (0.5rem)** corner radius is the standard for cards and main containers. This prevents the interface from feeling dangerously sharp or "aggressive" while maintaining a professional, structured look. For smaller elements like input fields and tags, a slightly smaller 4px (Soft) radius may be used to emphasize precision. Icons should be encased in circular or "squircle" housing to stand out as distinct tools.

## Components

- **Buttons:** Primary buttons use the Oxidized Red background with white text for high contrast. They should feel "heavy"—using bold weights and no-nonsense rectangular proportions with 8px rounding.
- **Cards:** Used for service packages (e.g., "Mantenimiento Preventivo"). Cards feature a subtle gradient from top-left to bottom-right to simulate light hitting a polished surface.
- **Inputs:** Dark backgrounds with a 1px border. On focus, the border transitions to Electric Cyan. Labels use the monospaced font to look like technical specs.
- **Status Chips:** Use high-saturation colors for service status: "In Progress" (Cyan), "Ready" (Green), "Attention Required" (Red).
- **Icons:** Thin-stroke technical icons. Use automotive metaphors (wrenches for services, speedometers for performance, oil drops for fluid changes).
- **Progress Steppers:** Vertical steppers for vehicle service tracking, using the cyan accent to show the current stage of the mechanical repair.