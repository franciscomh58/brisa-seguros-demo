# Marca Brisa

Identidad ficticia del demo. Dirección aprobada: **Brisa en el horizonte**
(opción 4, 2026-11-29). Una “b” contiene un sol y una línea costera ondulada:
el nombre de la marca se une a la tranquilidad y la idea de seguir viviendo.
Conserva el descriptor SEGUROS, la paleta bosque/salvia y una composición
horizontal compacta para la interfaz.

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

Comprobación de silueta a 16, 24, 32, 48 y 64 px:

![Símbolo de Brisa a cinco tamaños pequeños](tamanos.png)

En los tamaños menores predomina la “b”; el detalle del sol se aprecia mejor
desde 32 px. El favicon conserva el símbolo completo.

## Integración y accesibilidad

Cabecera: `/logos/brisa/brisa-principal.svg`. Pie: `/logos/brisa/brisa-claro.svg`.
El favicon `/favicon.svg` utiliza el mismo símbolo sobre marfil.
Se reserva un espacio de 144 × 50 px y `object-fit: contain`, manteniendo
proporción y foco del enlace de inicio. El enlace lleva el nombre accesible;
la imagen dentro utiliza alt vacío para evitar repetición.

Mantener espacio libre alrededor del logo, no estirarlo ni recortarlo. El
símbolo aislado debe acompañarse de un nombre accesible si identifica una acción.
Estas variantes identifican al sitio Brisa; los logos Norte, Valle y Horizonte
continúan identificando a las aseguradoras ficticias del cotizador.

## Procedencia

Concepto visual explorado con ImageGen y seleccionado por el usuario. Símbolo
reconstruido en SVG nativo, sin incrustar la lámina rasterizada. Se conservó
IBM Plex Sans para el nombre de marca, convertido a trazos; conservar
`web/public/fonts/OFL.txt`. Los PNG se exportan desde esos mismos SVG.
No se establece una licencia nueva ni se representa una aseguradora real.

Los originales del script de reproducción están en el archivo privado del
proyecto. No se necesita ese script ni herramientas de generación para compilar
o servir los logos públicos.
