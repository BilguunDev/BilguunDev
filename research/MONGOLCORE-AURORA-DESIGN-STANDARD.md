# MONGOLCORE AURORA — visual and interaction design standard v1.0

December 12, 2026. Design benchmark: Spaceship. This is an original MONGOLCORE specification, not a reproduction of Spaceship's assets or CSS. Values below are proposed implementation targets, not measured Spaceship tokens.

## Research references
- https://www.spaceship.com/ — cinematic storytelling, domain search, products, guided setup, management, trust, FAQ.
- https://www.spaceship.com/domains/ — product discovery, renewal and transfer pricing.
- https://www.spaceship.com/web-hosting/ — plan cards, billing periods, feature comparison, optional extras.
- https://www.spaceship.com/unbox-tm/ — guided product connection.
- https://www.spaceship.design/ — official visual and brand system.
- https://www.spaceship.design/brand-identity/principles/ — timelessness, physical/digital combinations, simplicity.
- https://www.spaceship.design/brand-identity/typography/ — custom typeface and contrast/hierarchy.
- https://www.spaceship.design/brand-identity/color/ — coordinated colors and light/dark variants.
- https://www.spaceship.design/brand-identity/ideography/ — simple geometric visual language.
- https://www.spaceship.design/brand-identity/iconography/ — consistent functional icons.
- https://www.spaceship.design/interactive/design-system-principles/ — accessibility, reuse, consistency, scalability.
User-provided desktop screenshots show centered high-contrast headlines, human subjects, saturated blue/cyan lighting, geometric illuminated props, near edge-to-edge scenes, and restrained overlay text. Exact CSS, frame timings, mobile visuals and authenticated UI have not been measured.

## AURORA visual language
Use original photography/video or commissioned/licensed assets; combine real people with simple light, glass and geometric digital objects. One idea per scene. No copied Spaceship assets, logo, proprietary typeface, or text. Keep the current MONGOLCORE brand. Avoid generic robot stock art, excessive neon, and repeated glass cards.
Proposed tokens:
- Canvas #091824; surface #112433; elevated #172D40; text #F1F5F9; secondary #B8C8D9; border #30414F; accent #5EEAD4; blue #2563EB; lilac #A78BFA.
- Use restrained accent gradients in marketing visuals, solid readable surfaces in functional UI. Define semantic success/warning/error colors separately; validate contrast.
- Typeface: evaluate Inter plus Noto Sans for Mongolian Cyrillic, Noto Sans JP and KR for localized text. Verify licensing and glyph coverage; self-host only permitted fonts.
- Hero 48–72px desktop / 32–44px mobile; H2 36–48 / 26–34; body 16–18; caption 12–14. Fluid clamp; local-language line breaks. Use heading hierarchy, not fixed heights.
- Spacing 4/8/12/16/24/32/48/64/96; container max 1280px, horizontal gutter 24–48 desktop / 16–24 mobile; section space 96–144 desktop / 56–80 mobile. Radius 12–24 on cards, pill where appropriate. Icons consistent 16/20/24/32.

## Public page architecture
1. Clear compact header: products/services, solutions, research, support, language, account. Keyboard-operable menus and mobile navigation.
2. Cinematic hero: original wide visual, single strong promise, clear primary CTA and optional secondary CTA. Keep text in accessible HTML, separate from visual; safe contrast overlay. Do not force a video download on mobile or block action until animation finishes.
3. Four service groups with 15 stable service IDs. Use discovery cards and restrained accordion for details; support direct links.
4. Story chapters: business systems, infrastructure, AI, creative services; alternate cinematic and calmer informational sections. Use one dominant visual per chapter.
5. Product pages: value proposition, real demo or honest status, plan/scope comparison, included features, optional additions, FAQ, support and CTA. Show setup, recurring, renewal and tax terms clearly where applicable. Custom services use quote workflow.
6. Trust: actual case studies, verified outcomes, security and support; never fabricate reviews or metrics.
7. Footer with service discovery, legal and contact information.

## Interaction and motion
Proposed MONGOLCORE values, not measured reference timings:
- Micro-interactions 120–200ms; panels 200–300ms; cinematic entrance 450–800ms. Use opacity and transform primarily; avoid scroll hijacking, forced snapping and layout shifts.
- Use one foreground animation at a time; video muted, optional pause, poster fallback, lazy loading below fold; honor prefers-reduced-motion and low-power constraints.
- Use focus-visible, keyboard navigation, Escape to dismiss dialogs, proper labels and error messages, and 44px touch-target goal. Aim WCAG 2.2 AA, test actual contrast and keyboard use.

## Customer experience
Retain unified account, Launchpad, Product Library, Connection Manager, Billing, Security and Support. Marketing pages are expressive; customer and owner dashboards prioritize task completion, clear status, density and accessibility. Shared design tokens and reusable components across all surfaces.
Discover → choose → quote/checkout → confirm → connect → configure → launch → manage.
Never capture payment for unconfirmed services. Sandbox and planned integrations must be labeled. No preselected paid extras.

## Implementation and QA
- First audit existing Next.js components and tokens; do not replace working systems wholesale. Implement shared tokens and base components, then public hero, service cards, product template, checkout and Launchpad refinements.
- Test at 360, 390, 768, 1024, 1440 and 1920 CSS px; EN/MN/JA/KR; keyboard, reduced motion, light/dark where supported; no horizontal overflow or clipped text.
- Target production field metrics at p75: LCP <= 2.5s, INP <= 200ms, CLS <= 0.1. Test on real mobile and desktop; use responsive AVIF/WebP and video poster, defer 3D, no heavy WebGL in initial critical path.
- Keep design acceptance evidence (screenshots, accessibility and performance results) with each service's eight-step readiness process. Preview before deployment.
- Status: documented proposal. No site source modified, no exact reference animation measured, no implementation validated.

[Platform standard](MONGOLCORE-PLATFORM-STANDARD.md) · [15-service catalog](MONGOLCORE-TECHNOLOGY-CATALOG.md)
