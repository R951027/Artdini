---
name: Artdini Culinary Essence
colors:
  surface: '#fff8f5'
  surface-dim: '#e1d8d4'
  surface-bright: '#fff8f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf2ed'
  surface-container: '#f5ece7'
  surface-container-high: '#efe6e2'
  surface-container-highest: '#e9e1dc'
  on-surface: '#1e1b18'
  on-surface-variant: '#56423d'
  inverse-surface: '#34302c'
  inverse-on-surface: '#f8efea'
  outline: '#89726c'
  outline-variant: '#ddc0b9'
  surface-tint: '#9e4127'
  primary: '#9b3f25'
  on-primary: '#ffffff'
  primary-container: '#bb563b'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb5a1'
  secondary: '#566342'
  on-secondary: '#ffffff'
  secondary-container: '#d9e8bf'
  on-secondary-container: '#5c6948'
  tertiary: '#7f5214'
  on-tertiary: '#ffffff'
  tertiary-container: '#9b6a2b'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd1'
  primary-fixed-dim: '#ffb5a1'
  on-primary-fixed: '#3b0800'
  on-primary-fixed-variant: '#7f2a12'
  secondary-fixed: '#d9e8bf'
  secondary-fixed-dim: '#bdcca4'
  on-secondary-fixed: '#141f06'
  on-secondary-fixed-variant: '#3f4b2d'
  tertiary-fixed: '#ffddb9'
  tertiary-fixed-dim: '#f8bb73'
  on-tertiary-fixed: '#2b1700'
  on-tertiary-fixed-variant: '#663e00'
  background: '#fff8f5'
  on-background: '#1e1b18'
  surface-variant: '#e9e1dc'
typography:
  h1:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h3:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

This design system embodies the "Affordable Luxury" of Artdini, blending the rustic warmth of traditional Italian pasta houses with a crisp, modern digital execution. The visual language is centered on the concept of "The Modern Hearth"—warm, welcoming, and grounded in authentic flavors. 

The aesthetic style is **Modern Minimalist with Tactile accents**, utilizing generous whitespace to allow high-fidelity food photography to take center stage. It avoids clinical coldness by using organic color transitions and subtle editorial flourishes. The goal is to evoke an immediate appetite and a sense of reliability, positioning the brand as an accessible yet premium destination for Italian cuisine in Taichung.

## Colors

The palette is rooted in the ingredients and environment of an Italian kitchen. 

- **Primary (Terracotta):** Used for primary calls-to-action and brand highlights, representing sun-dried tomatoes and fired clay.
- **Secondary (Olive Green):** Used for dietary indicators, success states, and secondary navigational elements, inspired by fresh basil and olive oil.
- **Tertiary (Golden Wheat):** Used for accent details and star ratings, reflecting the color of fresh pasta and risotto.
- **Neutrals:** A deep charcoal (Carbon) replaces pure black for high readability without harshness, paired with a soft parchment white for backgrounds to reduce eye strain and enhance the "warm" feel.

## Typography

The typography strategy pairs editorial sophistication with contemporary readability. 

- **Headings:** **Noto Serif** provides a classic, authoritative feel that signals authenticity. Use it for menu item titles, section headers, and promotional banners.
- **Body & UI:** **Be Vietnam Pro** is selected for its friendly, open apertures and high legibility in dense lists (like ingredients or prices). 
- **Hierarchy:** Maintain a clear distinction by using Noto Serif for storytelling and Be Vietnam Pro for functional data. Use the uppercase Label style for small metadata like "Spicy" or "Vegetarian" tags.

## Layout & Spacing

This design system utilizes a **Fixed-Responsive Grid** model. On desktop, content is contained within a 1200px max-width to maintain the premium, editorial feel of a physical menu. 

- **Grid:** 12-column layout for desktop, 4-column for mobile.
- **Rhythm:** An 8px base unit drives all padding and margins. 
- **Negative Space:** Use generous "Stack-LG" spacing between menu categories to allow the food photography to breathe. Avoid crowding elements; the luxury feel is derived from the "air" around the content.

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layering and Ambient Shadows**. 

- **Surface Tiers:** Use subtle shifts in background color (e.g., Parchment to a slightly darker Sand) to define card areas instead of heavy borders.
- **Shadows:** Only the primary "order" cards and floating action buttons should cast shadows. Shadows must be ultra-diffused, using the Primary color (Terracotta) at 5-10% opacity rather than pure grey to maintain the warm glow of the interface.
- **Depth:** Elements should feel like they are resting on a tabletop. Use 0px blur for decorative lines and 20px+ blur for interactive elevated components.

## Shapes

The shape language reflects the organic nature of food. 

- **Corners:** A "Rounded" (0.5rem) base radius is applied to buttons and input fields to feel approachable.
- **Image Containers:** Use larger "rounded-xl" (1.5rem) settings for food photography to soften the edges of the frame and create a "plate-like" friendliness.
- **Accents:** Occasional use of circular shapes for price badges or "New" tags mimics the shape of a dinner plate.

## Components

- **Buttons:** Primary buttons use a solid Terracotta fill with white text. Secondary buttons use a Terracotta outline with a subtle parchment hover state.
- **Chips/Tags:** Use Olive Green backgrounds with white text for dietary labels (e.g., "Vegan"). Use Golden Wheat for "Chef's Recommendation."
- **Cards:** Food cards should feature full-bleed top imagery with typography tucked into a padded parchment container below. Minimize borders; use elevation for hover states.
- **Input Fields:** Use a subtle bottom-border only or a very light fill to mimic a sophisticated guest check or paper menu.
- **Interactive Lists:** Menu items should feature a dotted-line "leader" connecting the dish name to the price, evoking traditional Italian trattoria menus.
- **Specialty Component - "The Platter":** A carousel component specifically for high-resolution risotto and pasta shots, utilizing a slight zoom-on-hover effect to emphasize texture.