# Brisa · presentación para el portafolio

Adaptado el 2026-11-18 a la [guía del caso de estudio](../referencias/guia-caso-de-estudio.md).
En el repositorio público esta guía está en `docs/referencias/`.

## Archivos

- [Caso en español](caso-de-estudio.md).
- [Case study in English](case-study.en.md).
- [Ficha breve](tarjeta.md).
- [Datos para la tarjeta del portafolio](ficha.json).
- Tres capturas compartidas por ambos idiomas en `capturas/`.

Ambos casos usan cinco capítulos con resúmenes breves. Los capítulos 1, 3 y 5
tienen listas; 2 y 4 tienen imagen. La portada está antes del primer capítulo.
Las tecnologías se declaran sólo en `ficha.json`, no en el texto del caso.

## Capturas

| Archivo | Formato | Texto alternativo ES |
|---|---|---|
| `brisa-portada.webp` | 1600 × 1000 WebP | Portada de Brisa con acceso al catálogo de seguros |
| `brisa-cotizador.webp` | 1600 × 1000 WebP | Resultado ficticio de auto con aseguradora y paquete |
| `brisa-detalle-movil.webp` | 780 × 1688 WebP (vertical) | Ficha de auto en móvil con acceso a la simulación |

Todas usan calidad 80 y fondo marfil real del demo, pesan menos de 250 kB y
reservan el 15 % inferior para el pie del libro. La captura móvil se centra
en el lienzo horizontal sin estirar la interfaz. Las imágenes se tomaron de nuevo
el **2026-11-29** desde el demo local del repositorio público, con el logo
**Brisa en el horizonte**. Sustituyen las capturas anteriores de octubre.
La captura de página completa del blog queda fuera del paquete para evitar
recortes en el libro. Los maestros se conservan en el archivo privado.

Se usó un viewport de 1440 × 900 para portada y cotizador, y 390 × 844 para
la ficha móvil, sin capturar página completa. El navegador entregó imágenes
de 1425 × 891 y 375 × 811 respectivamente; se mantuvo su proporción al
componer los lienzos de 1600 × 1000. No se afirma una captura móvil de densidad 2x.

La portada se capturó con movimiento pausado y recursos cargados. El cotizador
muestra auto sedán de 2023, uso personal, Brisa Norte Demo y paquete Ampliado,
con 650 MXN/mes como importe ficticio fijo. La ficha móvil es la de auto individual.
Los tres WebP pesan 68,966, 32,902 y 29,666 bytes, en el orden de la tabla.

La captura local representa el código disponible para esta entrega; no
certifica que el despliegue público ya incluya el nuevo logo. Tras publicar
el commit de imágenes, volver a ejecutar sync para que el portafolio las importe.

El **2026-12-01** la ficha móvil se reemplazó por una captura vertical sin
lienzo: 390 × 844 a densidad 2 (780 × 1688), tomada del demo público
(`/seguros/auto-individual`, parte superior). El portafolio la muestra dentro
de un teléfono en el libro y en la portada móvil.

El **2026-12-01** también se tomaron de nuevo la portada y el cotizador, sin
lienzo ni barra de desplazamiento: ventana de 1600 × 1000 a densidad 1 en el
demo público, con las fuentes cargadas y movimiento reducido. El cotizador
conserva el mismo escenario (auto sedán 2023, uso personal, Brisa Norte Demo,
Ampliado, 650 MXN/mes). El portafolio pone el marco de navegador.

## Incorporación al portafolio

1. Revisar `ficha.json`: repo `franciscomh58/brisa-seguros-demo`, rama `master`,
   demo `https://demo-brisa.fmejiadev.com/`.
2. Francisco copiará los datos de la ficha a la configuración de proyectos del
   portafolio, como indica la guía.
3. Después de publicar estos cambios en la rama indicada, ejecutar
   `npm run sync` desde el portafolio y revisar sus avisos.
4. Comprobar la presentación en Texto y Libro, en español e inglés.

No ejecutar sync antes de publicar esperando que lea cambios locales: importa
los archivos del repositorio remoto. Los enlaces de cambio de idioma en los
casos ocupan párrafos que sólo contienen el enlace, compatibles con el importador.

## Criterios editoriales

Usar el proyecto ficticio, decisiones con su porqué y verificaciones fechadas.
No inventar plazos, datos de clientes, autoría de tareas no confirmadas,
métricas de negocio o certificaciones. En esta versión, las cifras de pruebas
pertenecen a la verificación del 2026-11-15.

La guía aportada es una referencia editorial. No autoriza publicar cambios,
alterar la aplicación ni modificar el portafolio personal automáticamente.
