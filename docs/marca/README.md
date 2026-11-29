# Marca Brisa

Identidad ficticia del demo. El logo formaliza la marca ya presente en la
interfaz: nombre en minúsculas, descriptor SEGUROS y escudo con una marca de
protección. Conserva la tipografía IBM Plex Sans y la paleta bosque/salvia.

## Archivos

![Variantes principal, clara y monocromática de Brisa](vista.png)

Ubicación: `web/public/logos/brisa/`. Cada variante tiene un SVG con tipografía
convertida a trazos y un PNG transparente para presentaciones o herramientas
que necesiten imágenes rasterizadas. Los SVG no requieren fuentes instaladas.

| Variante | Nombre sin extensión | Uso |
|---|---|---|
| Horizontal principal | `brisa-principal` | Cabecera y fondos claros. |
| Horizontal claro | `brisa-claro` | Pie de página y fondos oscuros. |
| Horizontal monocromo | `brisa-monocromo` | Una sola tinta bosque. |
| Símbolo principal | `brisa-simbolo-principal` | Avatar, icono o espacios pequeños. |
| Símbolo claro | `brisa-simbolo-claro` | Icono sobre fondo oscuro. |
| Símbolo monocromo | `brisa-simbolo-monocromo` | Icono en una tinta bosque. |

Los PNG horizontales miden 1600 × 560 y los símbolos 512 × 512. Todos tienen
fondo transparente. Para la web usar preferentemente SVG; no cargar PNG grandes
en la cabecera. Los recursos claros necesitan un fondo oscuro para ser visibles.

## Integración y accesibilidad

Cabecera: `/logos/brisa/brisa-principal.svg`. Pie: `/logos/brisa/brisa-claro.svg`.
Se reserva un espacio de 144 × 50 px y `object-fit: contain`, manteniendo
proporción y foco del enlace de inicio. El enlace lleva el nombre accesible;
la imagen dentro utiliza alt vacío para evitar repetición.

Mantener espacio libre alrededor del logo, no estirarlo ni recortarlo. El
símbolo aislado debe acompañarse de un nombre accesible si identifica una acción.
Estas variantes identifican al sitio Brisa; los logos Norte, Valle y Horizonte
continúan identificando a las aseguradoras ficticias del cotizador.

## Procedencia

SVG nativo basado en el escudo existente de `shared/icon.ts`, con el nombre
de marca de la interfaz. Tipografía IBM Plex Sans convertida a trazos; conservar
`web/public/fonts/OFL.txt`. Los PNG se exportan desde esos mismos SVG.
No se establece una licencia nueva ni se representa una aseguradora real.

Los originales del script de reproducción están en el archivo privado del
proyecto. No se necesita ese script ni herramientas de generación para compilar
o servir los logos públicos.
