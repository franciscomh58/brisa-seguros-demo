# Guía para escribir el caso de estudio de un proyecto

Versión: 2026-11-17. Destinatario: un agente (o una persona) que trabaja **dentro del repositorio de un proyecto demo** y debe dejar listo su caso de estudio para el portafolio de fmejiadev.

Lee la guía completa antes de empezar. Todo lo que pide es necesario: el portafolio lee estos archivos de forma automática y los convierte en una página de texto y en un libro que se hojea página a página.

---

## 1. Para qué sirve y quién lo lee

El portafolio busca **clientes freelance**. Quien lee el caso de estudio quiere saber, en pocos minutos, qué problema se resolvió, cómo se resolvió y si puede confiar en quien lo construyó.

- Tono: claro, concreto y sin adornos. En primera persona del singular cuando hables de decisiones («elegí», «prioricé»); en impersonal cuando describas el producto.
- Muestra criterio: cada decisión explica su **porqué**.
- Sé honesto: el proyecto es una demo ficticia. Di qué es de ejemplo y qué límites tiene.
- Nada de datos reales de personas, precios reales, marcas ajenas ni información personal.

## 2. Qué entregar

Todo va en la carpeta `docs/portafolio/` del repositorio del proyecto:

```
docs/portafolio/
├── caso-de-estudio.md     ← caso en español (obligatorio)
├── case-study.en.md       ← el mismo caso en inglés (recomendado)
├── tarjeta.md             ← ficha breve del proyecto para quien navega el repositorio
├── ficha.json             ← datos de la tarjeta del portafolio (ver §7)
└── capturas/              ← imágenes .webp (ver §5)
```

Las dos versiones del caso tienen **la misma estructura, el mismo número de secciones y las mismas imágenes**. Solo cambian el texto y los textos alternativos.

## 3. Estructura del caso (plantilla)

Cada proyecto es distinto. El caso parte de **cinco grupos base** que casi todos los proyectos comparten y añade los que el proyecto necesite. Lo que va dentro sale del propio proyecto: sus funciones, su público y sus decisiones.

### Número de secciones

- Entre **3 y 9** secciones `##`.
- **Prioriza un número impar** (3, 5, 7 o 9). Con un número par, el libro añade una página de relleno con una nota manuscrita para cuadrar los pliegos.
- Más de 9 no cabe en el índice del libro.

### Títulos

- **Máximo 28 caracteres** por título `##`, en los dos idiomas. Con más, el título ocupa tres líneas en la página del libro.
- Usa los cinco títulos base cuando el grupo aplique, siempre con esas mismas palabras. Los títulos que añadas siguen el mismo estilo: un sustantivo y su complemento («El cotizador», «Datos y privacidad»), sin numeración ni signos.

### Grupos base y qué incluir

| Sección | Pregunta que responde | Qué incluir | Ejemplos según el tipo de proyecto |
|---|---|---|---|
| 1. El reto | ¿Qué problema había y para quién? | Usuario o negocio, situación de partida, dificultades. Lista: 3 o 4 requisitos o dificultades | App: «nueve seguros con estructuras distintas». Herramienta: «facturas repartidas en hojas de cálculo». IA: «contactos duplicados en tres fuentes» |
| 2. La solución | ¿Qué se construyó y cómo se usa? | Las funciones principales agrupadas en un recorrido (empezar → hacer → obtener). Imagen del momento clave | App: catálogo → ficha → cotizador. Herramienta: importar → revisar → exportar. Experimento: idea → prototipo → hallazgo |
| 3. Decisiones de implementación | ¿Por qué está hecho así? | La decisión técnica de más peso y su porqué. Lista: 3 o 4 decisiones en una línea cada una | Arquitectura, datos, rendimiento, pruebas, despliegue |
| 4. Experiencia y accesibilidad | ¿Cómo se cuida a quien lo usa? | Diseño adaptable, teclado, foco, contraste, estados vacíos y de error. Imagen en móvil | Comprobaciones concretas, no promesas |
| 5. Resultado y límites | ¿Qué quedó y qué falta? | Lo que funciona, con cifras (Lighthouse, pruebas, rutas, tiempo de carga). Lista: 3 o 4 límites o siguientes pasos | «Sin backend», «importes de ejemplo», «falta modo sin conexión» |

**Secciones añadidas.** Cuando una función o un tema merece su propia página, añade una sección `##` entre «La solución» y «Resultado y límites». Por ejemplo: «El cotizador», «Panel de administración», «Modelo de IA», «Datos y privacidad», «Rendimiento». «El reto» va siempre la primera y «Resultado y límites», la última.

### Imágenes y listas: cómo se alternan

En el libro, los capítulos impares (01, 03, 05…) caen en la página derecha y los pares (02, 04…), en la izquierda. Para que cada pliego tenga una captura y una página de texto:

- **Secciones pares → una imagen.**
- **Secciones impares → sin imagen y con una lista de 3 o 4 elementos.**

Si una sección impar necesita una imagen, puedes ponérsela; ese pliego tendrá dos capturas.

### Plantilla

Copia esta plantilla y rellénala. Los comentarios `<!-- -->` explican cada parte; bórralos al terminar (el HTML se descarta igualmente).

```markdown
# <Nombre> · <Subtítulo de 3 a 7 palabras>

<Introducción: un párrafo de 2 o 3 oraciones (mínimo 60 caracteres). Qué es el proyecto,
para quién y qué permite hacer. Termina con una frase sobre tu papel: «Lo diseñé y desarrollé
de principio a fin en <N> semanas.»>

[Ver demo](https://<url-de-la-demo>) · [Ver código](https://github.com/<usuario>/<repo>)

![<Texto alternativo de la portada>](capturas/<slug>-portada.webp)

## El reto

<Párrafo resumen: hasta 250 caracteres. El problema del usuario o del negocio, sin hablar todavía de la solución.>

<Párrafos de detalle opcionales.>

- <Requisito o dificultad concreta 1>
- <2>
- <3>

## La solución

<Párrafo resumen: hasta 200 caracteres. Qué se construyó y el recorrido principal.>

![<Texto alternativo>](capturas/<slug>-<tema>.webp)

<Párrafos de detalle opcionales.>

## Decisiones de implementación

<Párrafo resumen: hasta 250 caracteres. La decisión técnica más importante y su porqué.>

- <Decisión 1: qué y por qué, en una línea corta>
- <Decisión 2>
- <Decisión 3>

<Párrafos de detalle opcionales.>

## Experiencia y accesibilidad

<Párrafo resumen: hasta 200 caracteres. Cómo se cuida a la persona que usa el producto.>

![<Texto alternativo>](capturas/<slug>-<tema>-movil.webp)

<Párrafos de detalle opcionales: comprobaciones concretas de teclado, foco, contraste, móvil.>

## Resultado y límites

<Párrafo resumen: hasta 250 caracteres. Qué quedó funcionando, con cifras si las hay
(Lighthouse, número de pruebas, rutas, tiempo de carga).>

- <Límite o siguiente paso 1>
- <2>
- <3>
```

### Por qué esta forma

- La plantilla muestra los cinco grupos base; añade secciones según §3.
- **Límites del párrafo resumen** (lo que cabe en una página del libro):

  | Página | Límite |
  |---|---|
  | Sección con imagen | 200 caracteres |
  | Sección sin imagen, con lista | 250 caracteres y lista de hasta 4 elementos |
  | Sección sin imagen ni lista | 320 caracteres |

- Las listas solo se muestran en el libro en las páginas sin imagen.
- **Las tecnologías no se escriben en el caso.** Salen de `tags` en `ficha.json` y el libro las muestra en la página «Pruébalo».
- **Los cinco títulos base** (en inglés: *The challenge*, *The solution*, *Implementation decisions*, *Experience and accessibility*, *Outcome and limitations*). Las secciones añadidas se traducen libremente, también con 28 caracteres como máximo.

## 4. Reglas que impone el portafolio

El portafolio transforma el Markdown con estas reglas. Escribe pensando en ellas:

| Regla | Consecuencia |
|---|---|
| El `#` se usa como título de página y no se muestra. | El texto después de ` · ` es el subtítulo de la portada del libro. Ponlo siempre. |
| La introducción del libro es el **primer párrafo de 60 caracteres o más** antes del primer `##`. | No pongas antes ningún párrafo largo que no sea la introducción. |
| La **primera imagen antes del primer `##`** es la portada. | Aparece en la cabecera del detalle y en la portada del libro. Obligatoria. |
| El resumen de cada capítulo es el **primer párrafo** de la sección. | Debe entenderse solo. Se recorta en el último punto que quepa: 200 caracteres en secciones con imagen y 320 en las demás. Escríbelo dentro del límite de §3 para que no se corte ni se salga de la página. |
| Cada capítulo usa la **primera imagen** y la **primera lista** de su sección (máximo 4 elementos). | Más imágenes o listas solo se ven en el modo Texto. |
| El HTML incrustado se elimina. | Nada de `<img>`, `<details>`, `<br>` ni estilos en línea. |
| Un párrafo que solo enlaza a otro archivo del repositorio se elimina. | `[Volver a la ficha](tarjeta.md)` al final está bien; no aparecerá en el sitio. |
| Los enlaces relativos dentro de un párrafo con texto **no** se eliminan y se rompen en el sitio. | No pongas «Español · [English](case-study.en.md)». Los enlaces al demo y al código, siempre absolutos (`https://`). |
| Las rutas de imagen deben ser relativas, con nombre de archivo plano (letras, números, `.`, `-`, `_`). | Dos imágenes distintas con el mismo nombre de archivo provocan un error. |
| Los enlaces absolutos se abren en una pestaña nueva. | No hace falta indicarlo. |

## 5. Capturas

En el libro cada imagen va en un marco fijo de **16:10** que recorta lo que sobra empezando por arriba a la izquierda. Una captura en 16:10 se ve completa; una página completa o una pantalla de móvil sueltas se cortan.

| | |
|---|---|
| Tamaño | **1600 × 1000 px** (16:10) |
| Formato | WebP, calidad 80, sRGB, menos de 250 KB |
| Nombre | `<slug>-<tema>.webp`, en minúsculas y con guiones. Las de móvil contienen `movil` (`brisa-ficha-movil.webp`) |
| Zona segura | Nada importante en el **15 % inferior**: ahí va el pie de foto sobre un degradado oscuro |
| Texto alternativo | Describe lo que se ve y por qué importa. Lo ideal son **60 caracteres o menos**: es también el pie de foto y en el libro se recorta a 60 |
| Cantidad | La portada y una por sección par (con 5 secciones: 3 imágenes) |

**Escritorio** (Chrome → herramientas de desarrollo → modo dispositivo):

1. Ventana a **1440 × 900** y zoom al 100 %.
2. Coloca la vista en lo que cuenta la historia de la sección. Nunca uses «Capturar página completa».
3. Menú ⋮ del modo dispositivo → «Capturar captura de pantalla».
4. Redimensiona a 1600 × 1000 y exporta como WebP.

**Móvil:**

1. Captura 1 o 2 pantallas a **390 × 844** con proporción de píxeles 2 (sale 780 × 1688).
2. En un lienzo de **1600 × 1000** con el color de fondo de la demo, colócalas en vertical a unos **880 px de alto**, centradas y con 60 px de separación entre ellas.
3. Exporta como WebP.

Las capturas en inglés no hacen falta: ambos idiomas usan los mismos archivos.

## 6. La versión en inglés

- Mismo orden, mismas imágenes y mismos límites de caracteres por párrafo resumen.
- Títulos `##` fijos de §3.
- Subtítulo del `#` traducido.
- Textos alternativos traducidos.
- Inglés natural, no traducción literal.

## 7. `ficha.json`

El portafolio guarda los datos de la tarjeta de cada proyecto. Déjalos en este archivo, que Francisco copiará a mano:

```json
{
  "slug": "brisa",
  "repo": "franciscomh58/brisa-seguros-demo",
  "branch": "master",
  "demo": "https://demo-brisa.fmejiadev.com/",
  "title": "Brisa",
  "summary": {
    "es": "Experiencia web de seguros con nueve productos, un cotizador de muestra y un blog.",
    "en": "An insurance web experience with nine products, a sample quote flow and a blog."
  },
  "tags": ["Angular", "TypeScript", "Tailwind CSS"],
  "type": "app",
  "status": "terminado",
  "color": ["#EDF4EC", "#BEDBC5", "#315C46"]
}
```

- `slug`: nombre corto en minúsculas y con guiones; forma la dirección `/es/proyectos/<slug>`.
- `repo` y `branch`: el repositorio (`usuario/nombre`) y la rama donde están estos archivos.
- `demo`: dirección pública de la demo; quítalo si no hay.
- `summary`: una oración de hasta 110 caracteres por idioma, sin punto y coma.
- `tags`: de 3 a 6 tecnologías principales, con nombres cortos de hasta 18 caracteres («Azure SWA», no «Azure Static Web Apps»).
- `type`: `herramienta`, `app`, `ia` o `experimento`.
- `status`: `terminado` o `en-proceso`.
- `color`: tres colores **tomados del CSS real de la demo**, no inventados:
  1. tono más claro (fondos suaves);
  2. tono medio de la marca;
  3. color principal oscuro, que se usa en títulos sobre papel claro (#EFE9DD). Debe tener contraste de al menos 4.5:1 con ese papel.

## 8. Comprobación antes de entregar

- [ ] `docs/portafolio/caso-de-estudio.md` empieza por `# Nombre · Subtítulo`.
- [ ] La introducción tiene 60 caracteres o más y va antes de cualquier otro párrafo largo.
- [ ] Hay una imagen de portada antes del primer `##`.
- [ ] Entre 3 y 9 secciones `##`, preferiblemente un número impar. «El reto» va primera y «Resultado y límites», última.
- [ ] Ningún título `##` pasa de 28 caracteres en ninguno de los dos idiomas.
- [ ] Las secciones pares tienen una imagen. Las impares tienen una lista de 3 o 4 elementos.
- [ ] Ningún párrafo resumen pasa de su límite de §3: 200 caracteres con imagen, 250 con lista, 320 sin ninguna de las dos.
- [ ] No hay HTML ni enlaces relativos dentro de párrafos con texto.
- [ ] Las capturas miden 1600 × 1000, están en WebP, pesan menos de 250 KB y tienen nombres únicos.
- [ ] Los textos alternativos tienen 60 caracteres o menos.
- [ ] `case-study.en.md` tiene la misma estructura e imágenes.
- [ ] Existe `ficha.json` con los colores sacados del CSS y contraste comprobado.
- [ ] Los enlaces al demo y al repositorio funcionan.

Para contar caracteres de los párrafos resumen puedes usar, desde la raíz del repositorio:

```bash
node -e "const t=require('fs').readFileSync('docs/portafolio/caso-de-estudio.md','utf8');for(const s of t.split(/^## /m).slice(1)){const [h,...b]=s.split('\n');const p=b.join('\n').split(/\n\s*\n/).map(x=>x.trim()).find(x=>x&&!x.startsWith('!')&&!x.startsWith('-'));console.log(h.padEnd(32),'título',h.length,'resumen',(p||'').replace(/\s+/g,' ').length)}"
```

## 9. Al terminar

Haz commit en la rama que publica la demo. En el portafolio, Francisco ejecutará `npm run sync`, que trae el caso y las capturas. Ese comando revisa las reglas de esta guía y avisa de lo que no cumple; los avisos se corrigen aquí, en el repositorio del proyecto.
