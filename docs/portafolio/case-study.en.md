# Brisa · An experience for exploring insurance

[Español](caso-de-estudio.md) · English

Brisa is a fictional portfolio project that brings together an insurance
catalog, a quote simulation, and editorial content in a single experience.
Its purpose is to show how an interface can guide someone from exploring a
product to viewing an example result, while making the limitations of the
demonstration clear.

[View demo](https://demo-brisa.fmejiadev.com/) ·
[View code](https://github.com/franciscomh58/brisa-seguros-demo)

![Brisa landing page with the message “There is so much to live for” and a link to the insurance catalog. The interface is in Spanish.](capturas/brisa-portada.webp)

## The challenge

A catalog covering personal and business needs can become difficult to
navigate when every product uses a different structure. The challenge was
to organize nine insurance products around familiar navigation, dedicated
details, and a clear next step. Visitors should understand what they are
exploring and be able to try the journey without entering personal information
or mistaking the result for a commercial offer.

## The solution

The experience opens with a landing page built around an approachable idea
of protection. The catalog leads to nine product pages with specific content,
frequently asked questions, and access to the quote simulator. Entering from
a product page preselects that insurance product, preserving the visitor's
navigation context.

The simulator follows a shared three-step journey: choose a scenario,
select an insurer and a package, and review the simulation. Fields adapt to
the product. For car insurance, for example, they ask for vehicle type, year,
and use. Three fictional insurers and three packages per product make it
possible to explore alternatives without using real rates. The blog adds
four original articles about mobility, home, wellbeing, and business.

![Example result for individual car insurance: Brisa Norte Demo, the Ampliado package, and a fixed illustrative amount. The interface is in Spanish.](capturas/brisa-cotizador.webp)

## Implementation decisions

The project uses Angular standalone components, TypeScript, and Tailwind CSS,
with rendering in the browser. Centralized catalog data and shared components
maintain a consistent structure across listings, product pages, and routes.
A single simulator handles the common flow and adapts its questions, avoiding
the need to maintain a separate screen for each insurance product.

Answers remain in memory during the interaction. Amounts are fixed sample
values and do not depend on a risk assessment. Illustrative photographs are
served as WebP files, and logos are local SVG assets. A forest green, sage,
and ivory palette supports the content without competing with it.

## Experience and accessibility

The presentation combines clear text hierarchy, recognizable buttons, and a
layout that reorganizes on mobile. A review of the published version checked
visible keyboard focus on the motion control, pausing the landing animation,
and closing the mobile menu with Escape, returning focus to its button. The
car scenario fields have associated labels, and the result retains the
selections made during the flow.

These checks describe specific behaviors in the reviewed journey; they do
not constitute an accessibility certification. The screenshots show the real
product on desktop and in a mobile viewport.

![Individual car insurance product page on mobile, with a description, simulation button, and illustrative photograph. The interface is in Spanish.](capturas/brisa-detalle-movil.webp)

## Outcome and limitations

The result is a navigable demonstration of product discovery, simulation,
and reading. The public repository provides access to the implementation
and asset provenance. This presentation explains technical decisions and
observable behaviors without claiming conversion metrics or business results.

Brisa and its insurers are fictional. There is no backend, answer persistence,
form submission, policy purchase, or payment processing; the contact section
is for demonstration purposes. The quote simulator uses fixed sample amounts
and does not assess risk or eligibility. The project does not provide real
insurance quotes or allow visitors to purchase coverage.

![Full Brisa blog page showing four articles and their illustrative cover images. The interface is in Spanish.](capturas/brisa-blog.webp)

[Back to the project summary (Spanish)](tarjeta.md)
