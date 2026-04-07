# Design System: Carlos Cuartas - Psicología Clínica
**Project ID:** 9341515314875872835

## 1. Visual Theme & Atmosphere: "The Quiet Authority"
The design system, titled **Serene Equilibrium**, is conceived as a digital sanctuary. For a clinical psychologist, the interface acts as a visual exhale—transitioning the user from the digital noise into a state of focused, empathetic care. It follows a **High-End Editorial** philosophy, prioritizing intellectual clarity through expansive whitespace and intentional asymmetry.

## 2. Color Palette & Roles
*   **Warm Bone-White (#FAF9F8):** The foundational canvas. It provides a soft, human alternative to sterile pure white.
*   **Deep Muted Teal-Navy (#091426):** Used for all primary headings and structural elements to convey professional authority and trust.
*   **Seafoam Teal (#0D9488):** The 'calm focal point' used for primary call-to-actions (CTAs) and success states.
*   **Soft Sage Grey (#505F76):** Used for secondary text, labels, and metadata to maintain a muted, non-aggressive hierarchy.

## 3. Typography Rules
The system uses **Inter** exclusively, utilizing weight and tracking to define character:
*   **Headlines (display-lg to headline-sm):** Must be set with **tight tracking** (-0.02em to -0.04em) to create an authoritative, custom-kerning editorial feel.
*   **Body (body-lg, body-md):** Standard tracking (0) with generous line-height (1.6) for maximum readability and a relaxed pace.
*   **Labels:** Uppercase with wide tracking (+0.05em) in Sage Grey to differentiate functional metadata from conversational text.

## 4. Component Stylings
*   **Buttons:** Subtly rounded corners (ROUND_FOUR / 4px). Primary buttons use a Seafoam Teal solid fill. Secondary buttons are 'ghost style' with no borders, appearing only as text with subtle hover states.
*   **Cards/Containers:** Defined by **Tonal Layering** instead of borders. Use `surface-container-lowest` (#FFFFFF) atop `surface-container-low` (#F4F3F2) to create a natural edge.
*   **Navigation:** Glassmorphic sticky headers with `20px` backdrop-blur and 80% background opacity.
*   **Shadows:** Whisper-soft and diffused. Use `box-shadow: 0 20px 40px rgba(30, 41, 59, 0.06)` tinted with the primary navy color—never pure black.

## 5. Layout Principles: "The Airy Vertical"
*   **The No-Line Rule:** Prohibited use of 1px solid borders for sectioning. Boundaries are created through background color shifts or pure negative space.
*   **Vertical Rhythm:** Maintain at least **120px of vertical padding** between major sections to let the design breathe.
*   **Asymmetry:** Images and headlines should often be offset to create a bespoke, high-fidelity magazine feel.
*   **Interactive Politeness:** Every element must have smooth `300ms` transitions for hover and active states to maintain the serene atmosphere.
