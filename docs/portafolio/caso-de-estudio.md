# Brisa · Explorar seguros con claridad

Brisa es una demo ficticia para personas que quieren explorar opciones de protección personal o empresarial. Reúne un catálogo, un cotizador de muestra y un blog en un recorrido sin datos personales. En este caso explico las decisiones que dan forma a la experiencia y sus límites.

[Ver demo](https://demo-brisa.fmejiadev.com/) · [Ver código](https://github.com/franciscomh58/brisa-seguros-demo)

![Portada de Brisa con acceso al catálogo de seguros](capturas/brisa-portada.webp)

## El reto

Explorar seguros personales y empresariales exige comparar necesidades distintas sin perder el contexto. El reto era ordenar nueve productos y explicar qué puede probar una persona en una demo ficticia.

- Organizar nueve seguros con contenido propio y navegación coherente.
- Conectar la explicación del producto con su simulación.
- Permitir probar el recorrido sin datos personales.
- Distinguir las opciones ilustrativas de una oferta real.

La dificultad no estaba en mostrar muchas tarjetas, sino en que cada ficha aportara información útil y ofreciera un siguiente paso reconocible. La experiencia debía servir tanto a quien explora por primera vez como a quien llega con un producto en mente.

## La solución

Un catálogo conduce a fichas propias y a un cotizador compartido. La persona elige un escenario, una aseguradora ficticia y un paquete, y obtiene un resultado de ejemplo.

![Resultado ficticio de auto con aseguradora y paquete](capturas/brisa-cotizador.webp)

Desde una ficha, el seguro llega preseleccionado al cotizador. Las preguntas se adaptan al producto: en auto aparecen tipo de vehículo, año y uso. Tres aseguradoras y tres paquetes por seguro permiten recorrer alternativas.

El resultado conserva las selecciones y muestra un importe fijo, identificado como ficticio. Cuatro artículos originales amplían el recorrido con historias sobre movilidad, hogar, bienestar y negocios.

## Decisiones de implementación

Elegí un solo cotizador con preguntas por producto para mantener un recorrido consistente. Centralizar el catálogo evita que las tarjetas, las fichas y las rutas describan productos diferentes.

- Compartir componentes para mantener la navegación y los estados.
- Adaptar preguntas desde datos para evitar nueve formularios separados.
- Mantener respuestas en memoria para no almacenar información personal.
- Servir imágenes optimizadas y locales para reducir su peso.

Los importes son ejemplos fijos: las respuestas no calculan riesgo ni elegibilidad. Esta decisión permite mostrar la interacción sin simular un proceso comercial que el proyecto no implementa.

## Experiencia y accesibilidad

La composición se adapta al móvil y conserva etiquetas claras. Se comprobaron el foco visible, la pausa de movimiento y el cierre del menú con Escape en el recorrido revisado.

![Ficha de auto en móvil con acceso a la simulación](capturas/brisa-detalle-movil.webp "phone")

La revisión publicada comprobó que Escape devuelve el foco al botón del menú y que los campos de auto tienen etiquetas asociadas. El control de la portada permite pausar su movimiento.

Las comprobaciones de accesibilidad corresponden al recorrido documentado en octubre de 2026. Las capturas se renovaron el 29 de noviembre desde el demo local para mostrar la marca Brisa en el horizonte. No representan una certificación de accesibilidad ni una auditoría completa.

## Resultado y límites

La demo permite explorar nueve seguros, simular opciones y leer cuatro artículos. La verificación del 15 de noviembre de 2026 aprobó 34 pruebas, la compilación y los checks del catálogo y blog.

- Sin backend, persistencia de respuestas ni envío de formularios.
- Importes, aseguradoras y prestaciones exclusivamente ilustrativos.
- Sin evaluación de riesgo, contratación ni pagos.
- Contacto demostrativo y sin métricas comerciales atribuidas.

El resultado permite evaluar el recorrido y sus decisiones con código público y recursos documentados. La verificación técnica acredita el alcance probado, sin afirmar resultados de negocio ni sustituir pruebas con usuarios.

[English](case-study.en.md)

[Volver a la ficha](tarjeta.md)
