.masonry-item video {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}---
name: Cinematic Motion
colors:
  surface: '#15121b'
  surface-dim: '#15121b'
  surface-bright: '#3b3742'
  surface-container-lowest: '#0f0d15'
  surface-container-low: '#1d1a23'
  surface-container: '#211e27'
  surface-container-high: '#2c2832'
  surface-container-highest: '#37333d'
  on-surface: '#e7e0ed'
  on-surface-variant: '#cbc3d7'
  inverse-surface: '#e7e0ed'
  inverse-on-surface: '#322f39'
  outline: '#958ea0'
  outline-variant: '#494454'
  surface-tint: '#d0bcff'
  primary: '#d0bcff'
  on-primary: '#3c0091'
  primary-container: '#a078ff'
  on-primary-container: '#340080'
  inverse-primary: '#6d3bd7'
  secondary: '#adc6ff'
  on-secondary: '#002e6a'
  secondary-container: '#0566d9'
  on-secondary-container: '#e6ecff'
  tertiary: '#ffafd3'
  on-tertiary: '#620040'
  tertiary-container: '#e364a7'
  on-tertiary-container: '#560038'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#d0bcff'
  on-primary-fixed: '#23005c'
  on-primary-fixed-variant: '#5516be'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a42'
  on-secondary-fixed-variant: '#004395'
  tertiary-fixed: '#ffd8e7'
  tertiary-fixed-dim: '#ffafd3'
  on-tertiary-fixed: '#3d0026'
  on-tertiary-fixed-variant: '#85145a'
  background: '#15121b'
  on-background: '#e7e0ed'
  surface-variant: '#37333d'
  electric-indigo: '#6366F1'
  deep-ocean: '#0F172A'
  glass-white: rgba(255, 255, 255, 0.08)
  success-mint: '#10B981'
typography:
  display-xl:
    fontFamily: Anton
    fontSize: 120px
    fontWeight: '400'
    lineHeight: 110px
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Anton
    fontSize: 64px
    fontWeight: '400'
    lineHeight: 72px
    letterSpacing: 0.02em
  headline-lg-mobile:
    fontFamily: Anton
    fontSize: 40px
    fontWeight: '400'
    lineHeight: 44px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  grid-margin: 5vw
  gutter: 24px
  section-gap: 160px
  card-padding: 2rem
---

## Brand & Style

The design system for this platform is built on a **Cinematic Glassmorphism** aesthetic, blending the high-energy vibrancy of student life with a premium, experimental tech feel. It is designed to evoke a sense of digital fluidly and social prestige.

The visual narrative focuses on **depth and motion**. By utilizing a dark, immersive background contrasted with glowing gradients and translucent frosted layers, the UI feels like a high-end digital lounge. Inspired by "NOOMO LABS," it employs oversized, condensed typography and aggressive white space to create a "gallery" feel for student profiles and listings. 

The primary style is a mix of **Glassmorphism** and **High-Contrast Bold**, ensuring that while the background is deep and atmospheric, the call-to-actions and matching indicators are impossible to miss.

## Colors

The palette is centered around a **Vibrant Twilight Gradient**, transitioning from a deep Indigo to a luminous Violet and Electric Blue. This range represents the "after-hours" energy of student life and modern digital connectivity.

- **Primary & Secondary:** A continuous linear gradient (approx. 135 degrees) used for primary buttons, progress indicators, and match percentages.
- **Backgrounds:** A layered approach using `deep-ocean` as the base, often paired with blurred "light leaks" of the primary colors to create a sense of three-dimensional space.
- **Glass Elements:** Surfaces use `glass-white` with a high backdrop-blur (20px+) to maintain legibility while preserving the cinematic depth.
- **Accents:** Pink and Mint are used sparingly for high-priority notifications (e.g., a perfect 90%+ match).

## Typography

Typography acts as a structural element in this design system. We use a high-contrast pairing of an impactful, condensed sans-serif and a hyper-clean, technical grotesque.

- **Headlines:** `Anton` is used for massive, cinematic titles. It should be used in all-caps for sections and hero taglines to mimic high-end editorial layouts.
- **Body:** `Hanken Grotesk` provides a sophisticated, readable experience for long-form descriptions and profile details.
- **Metadata:** `JetBrains Mono` is used for labels, technical data (like compatibility percentages), and UI micro-copy to lean into the "Lab" aesthetic. 
- **Scale:** On mobile, display sizes are aggressively scaled down to fit within the viewport while maintaining their condensed character.

## Layout & Spacing

This design system utilizes a **Cinematic Fluid Grid** designed to breathe. 

- **The 5% Rule:** Margins are set to `5vw` on both sides to ensure content feels framed, regardless of screen width.
- **Section Gaps:** Vertical spacing between major sections (Roommate Finder, Resource Hub) is intentionally large (`160px`) to facilitate smooth parallax transitions and give "scroll-trigger" animations room to play.
- **Interactive Layers:** Components should often overlap slightly (using negative margins or absolute positioning) to enhance the sense of depth in the glassmorphism style.
- **Responsiveness:** On mobile, the grid shifts from a multi-column layout to a stacked, single-column view, with margins reduced to `24px` to maximize screen real estate for cards.

## Elevation & Depth

Depth is the defining characteristic of this system. Rather than traditional shadows, we use **Optical Layering**:

1.  **Level 0 (Base):** Deep `#0F172A` with subtle radial gradients (light leaks) of purple and blue.
2.  **Level 1 (Glass Cards):** Semi-transparent white (`8%`) with a `backdrop-filter: blur(24px)`. A 1px solid border with a linear gradient (white to transparent) defines the edge.
3.  **Level 2 (Floating Elements):** Higher transparency (`12%`) with a subtle "Ambient Glow" shadow—a low-opacity drop shadow tinted with the primary purple color rather than black.
4.  **Level 3 (Active/Interactive):** Full gradient fills or high-intensity glow effects to signify selection or high compatibility.

## Shapes

The shape language is **Modern-Rounded**. Elements use a consistent `0.5rem` (8px) base radius for buttons and small inputs, scaling up to `1.5rem` (24px) for large profile and feature cards. 

This balance between the aggressive, sharp condensed typography and the soft, rounded edges of the UI creates a "friendly-tech" tension. Icons should be line-based with slight rounding on the terminals to match the font profile of `Hanken Grotesk`.

## Components

- **Primary Buttons:** High-vibrancy purple-to-blue gradient backgrounds. On hover, they should "glow" using a box-shadow that matches the gradient colors. Text is always white, bold.
- **Match Cards:** Utilize the glassmorphism base. The compatibility percentage is displayed in a large `Anton` font with a glowing circular progress ring.
- **Glass Input Fields:** Subdued glass background with a bright 2px bottom-border that illuminates on focus.
- **Matching Sliders:** Custom-styled cleanliness and sleep schedule sliders using a gradient track and a large, glowing thumb.
- **Chips/Tags:** Rounded-pill shapes with a thin stroke. Personality tags use a low-opacity tint of the primary colors (e.g., a soft purple background for "Introverted").
- **Success Carousels:** Full-width cinematic elements with a slight parallax effect on the background image when the user swipes.