# Brisa · Exploring insurance with clarity

Brisa is a fictional demo for people exploring personal or business protection options. It combines a catalog, a sample quote flow, and a blog without asking for personal information. This case study explains the decisions behind the experience and its limitations.

[View demo](https://demo-brisa.fmejiadev.com/) · [View code](https://github.com/franciscomh58/brisa-seguros-demo)

![Brisa landing page with access to the insurance catalog](capturas/brisa-portada.webp)

## The challenge

Personal and business insurance involve different needs. The challenge was to organize nine products without losing context and explain what visitors can try in a fictional demo.

- Organize nine products with unique content and consistent navigation.
- Connect each product explanation to its simulation.
- Let visitors try the journey without personal information.
- Make illustrative options clearly distinct from real offers.

The challenge went beyond displaying cards: each product page needed useful information and a recognizable next step. The experience had to support both first-time exploration and visitors who already had a product in mind.

## The solution

A catalog leads to dedicated product pages and a shared quote flow. Visitors choose a scenario, a fictional insurer, and a package, then review an example result.

![Sample car quote with a fictional insurer and package](capturas/brisa-cotizador.webp)

Entering from a product page preselects that insurance product. Questions adapt to the product: car insurance asks about vehicle type, year, and use. Three insurers and three packages per product provide alternatives to explore.

The result retains the selections and displays a fixed amount explicitly labeled as fictional. Four original articles extend the journey with stories about mobility, home, wellbeing, and business.

## Implementation decisions

I chose one quote flow with product-specific questions to keep the journey consistent. A centralized catalog keeps cards, product pages, and routes aligned.

- Share components to keep navigation and interface states consistent.
- Define questions in data to avoid nine separate forms.
- Keep answers in memory to avoid storing personal information.
- Serve optimized local images to reduce their file size.

Amounts are fixed examples: answers do not calculate risk or eligibility. This makes the interaction tangible without pretending to implement a commercial process that the project does not support.

## Experience and accessibility

The layout adapts to mobile and retains clear labels. Visible focus, the motion pause control, and closing the menu with Escape were checked in the reviewed journey.

![Mobile car insurance page with access to the quote flow](capturas/brisa-detalle-movil.webp "phone")

The published-version review checked that Escape returns focus to the menu button and that car scenario fields have associated labels. The landing page control lets visitors pause its motion.

The accessibility checks apply to the journey documented in October 2026. Screenshots were refreshed on November 29 using the local demo to show the Brisa en el horizonte brand. They do not represent accessibility certification or a complete audit.

## Outcome and limitations

The demo covers nine products, a quote flow, and four articles. Verification on November 15, 2026 passed 34 tests, the production build, and the catalog and blog checks.

- No backend, answer persistence, or form submission.
- Amounts, insurers, and benefits are illustrative examples.
- No risk assessment, policy purchase, or payment processing.
- Demonstration-only contact section and no claimed business metrics.

The result makes the journey and its decisions available for review through public code and documented assets. Technical verification supports the tested scope without claiming business outcomes or replacing user research.

[Español](caso-de-estudio.md)

[Back to the project summary](tarjeta.md)
