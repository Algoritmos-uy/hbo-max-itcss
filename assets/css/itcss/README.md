# ITCSS — Carpeta `assets/css/itcss`

Este directorio contiene la implementación de la arquitectura ITCSS (Inverted Triangle CSS) para organizar los estilos del proyecto.

Estructura y propósito de los archivos

- `settings.css` — Variables y tokens de diseño (colores, fuentes, tamaños, etc.). Importa Google Fonts.
- `tools.css` — Mixins, funciones y helpers de bajo nivel (placeholder; útil si se usa preprocesador como Sass).
- `generic.css` — Reset y estilos genéricos del navegador, box-sizing y custom scrollbars.
- `elements.css` — Estilos para elementos HTML puros (body, p, h1, etc.).
- `objects.css` — Objetos de layout y estructuras reutilizables (contenedores, grid wrappers, `.menu`).
- `components.css` — Componentes UI específicos: botones, header, cards, footer, login, etc.
- `utilities.css` — Utilidades atómicas y helpers (clases tipo `.text--small`) y media queries muy específicas.
- `main.css` — Punto de entrada que importa las capas en el orden correcto.

Orden de import (muy importante)

Siempre importa en `main.css` en el siguiente orden:

1. settings
2. tools
3. generic
4. elements
5. objects
6. components
7. utilities

Convenciones y buenas prácticas

- Usa nombres de clases claros y reutilizables. Prefiere BEM ligero para componentes (`.card`, `.card__title`, `.card--featured`).
- No uses `!important` salvo excepción muy justificada.
- Evita reglas globales que rompan la encapsulación de componentes.
- Las reglas que se aplican a un solo componente deben ir en `components.css` (o en un archivo `components/*.css` si decides dividir).
- Variables y tokens van solo en `settings.css`.

Cómo añadir un nuevo componente

1. Si el componente es pequeño, añádelo a `components.css`.
2. Para componentes grandes, crea `assets/css/itcss/components/<nombre>.css` y luego importa ese fichero desde `itcss/main.css` (mantener orden).

Notas sobre responsividad y comportamiento actual

- El menú en `.menu` es `position: fixed`. Para evitar que el contenido quede debajo del menú, el `body` tiene un `padding-top` compensatorio en `elements.css` y un `padding-top` mayor en la media query móvil en `utilities.css`.
- Si cambias el alto del menú, actualiza `elements.css` y la media query correspondiente o usa una solución JS para medir el `offsetHeight` del menú y ajustarlo dinámicamente.

Lint y mantenimiento

- Mantén reglas agrupadas por componente y añade comentarios cuando una regla sea intencionalmente global.
- Si integras un linter (stylelint), configura reglas para detectar reglas vacías, errores de duplicidad y convenciones de nombres.

Contacto

Si tienes dudas sobre la organización, añade un issue o un comentario en el repositorio con la etiqueta `css-itcss`.
