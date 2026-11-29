# Brisa · demo de seguros

![Brisa seguros](web/public/logos/brisa/brisa-principal.svg)

[Logos de marca en SVG y PNG y guía de uso](docs/marca/README.md).

Demo ficticio de portafolio con nueve fichas de seguros, una simulación de
cotización y cuatro artículos originales. Brisa, las aseguradoras, escenarios
y precios son ejemplos; no representan compañías, productos ni cotizaciones
reales.

## Demo y presentación del proyecto

[Ver demo](https://demo-brisa.fmejiadev.com/) ·
[Caso de estudio](docs/portafolio/caso-de-estudio.md) ·
[Case study in English](docs/portafolio/case-study.en.md) ·
[Ficha para portafolio](docs/portafolio/tarjeta.md)

![Portada de Brisa con el mensaje «Hay mucho por vivir» y acceso al catálogo.](docs/portafolio/capturas/brisa-portada.webp)

El [paquete de presentación](docs/portafolio/README.md) contiene el caso de
estudio bilingüe, tres capturas para Texto y Libro y [ficha.json](docs/portafolio/ficha.json),
siguiendo la [guía editorial](docs/referencias/guia-caso-de-estudio.md). Incluye las indicaciones para incorporarlo a un
portafolio personal. Describe el recorrido, las decisiones técnicas y los
límites de la demostración.

## Stack

Angular standalone 22, Tailwind CSS 4 y renderizado del lado del cliente (CSR).
La aplicación está en [`web/`](web/README.md).

## Requisitos y ejecución

Requisitos comprobados: Node.js 24 y npm 11. Desde `web/`:

```powershell
npm ci
npm start -- --host 127.0.0.1
```

Abre <http://127.0.0.1:4300/>. Para verificar cambios, también desde `web/`:

```powershell
npm test -- --watch=false
npm run build
node scripts/check-insurance.mjs
node scripts/check-blog.mjs
```

Consulta [`ASSETS.md`](ASSETS.md) para la procedencia de los recursos incluidos.

## Rutas

- `/`: landing.
- `/home`: catálogo y contenido informativo.
- `/seguros/<slug>`: detalle de cada uno de los nueve seguros.
- `/cotizador`: simulación con aseguradoras y paquetes ficticios, e importes
  ilustrativos fijos.
- `/blog` y `/blog/<slug>`: listado y cuatro artículos originales.
- `/avisos-legales`: límites y naturaleza de demostración del sitio.
- Las rutas desconocidas muestran una página 404.

## Límites del demo

El formulario de cotización sólo conserva selecciones en memoria. No hay
backend, envío de formularios, almacenamiento, evaluación de riesgo,
contratación, pagos ni tarifas reales. No ingreses datos personales reales.

El build CSR requiere que el alojamiento futuro redirija las rutas de la
aplicación a `index.html`. La compilación local no constituye una publicación.

## Apóyame

Si te gusta este proyecto, puedes invitarme a un café:

<a href="https://www.buymeacoffee.com/fmejiadev" target="_blank" rel="noopener noreferrer"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="150" height="40"></a>
