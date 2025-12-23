## HBO Max - Landing page (Proyecto de ejemplo)

Este repositorio contiene una maqueta/plantilla de página estática para el diseño de una landing page inspirada en HBO Max. Es un proyecto estático sencillo pensado para aprendizaje y demostración de estilos organizados con ITCSS.

### Contenido principal

- `index.html` — página principal del proyecto.
- `signIn.html` — página de inicio de sesión (maqueta).
- `assets/` — recursos estáticos (CSS, imágenes y organización ITCSS).
  - `assets/css/` — estilos globales y específicos.
  - `assets/css/itcss/` — organización ITCSS: `settings.css`, `tools.css`, `generic.css`, `elements.css`, `objects.css`, `components.css`, `utilities.css`, `main.css`.
  - `assets/images/` — imágenes usadas en la maqueta.

## Propósito

El objetivo es disponer de una landing page estática con estilos organizados según ITCSS para aprender a estructurar CSS escalable y separar responsabilidades visuales. Sirve como base para practicar maquetación, responsive design y organización de estilos.

## Requisitos

- Navegador moderno.
- (Opcional) Python o Node.js para servir archivos estáticos localmente si prefieres no abrir archivos directamente.

## Cómo ver la página (rápido)

Opción 1 — Abrir directamente:

1. Abrir `index.html` en tu navegador (doble clic o abrir desde el menú del navegador).

Opción 2 — Servir localmente con Python (recomendado para rutas relativas y assets):

```powershell
# En PowerShell, desde la raíz del proyecto
python -m http.server 8000
# Luego abrir http://localhost:8000 en el navegador
```

Opción 3 — Usar Live Server en VS Code:

1. Instala la extensión "Live Server".
2. Abre `index.html` y click en "Go Live".

Opción 4 — Servir con http-server (Node.js):

```powershell
npx http-server -c-1 . -p 8000
# o si tienes instalado http-server global: http-server -p 8000
```

## Estructura CSS (ITCSS)

La carpeta `assets/css/itcss/` contiene la organización recomendada por ITCSS. Pequeña guía rápida:

- `settings.css` — variables, palette y configuraciones globales.
- `tools.css` — mixins y helpers reutilizables.
- `generic.css` — reset y reglas globales (normalize, box-sizing).
- `elements.css` — estilos por etiqueta (p, a, h1..).
- `objects.css` — objetos de layout y componentes sin apariencia.
- `components.css` — componentes con apariencia (cards, botones, navs).
- `utilities.css` — clases utilitarias (margen, padding, display).
- `main.css` — punto de entrada que importa/encadena las capas.

Si vas a modificar estilos, procura mantener esta organización para facilitar escalabilidad.

## Buenas prácticas y recomendaciones

- Mantener la separación por capas de ITCSS.
- Evitar estilos in-line.
- Usar rutas relativas para imágenes y fuentes dentro de `assets/`.

## Contribuciones

Este proyecto es una maqueta. Si quieres contribuir:

1. Haz fork y crea una rama nueva.
2. Abre un pull request con una descripción clara de los cambios.

## Licencia

Licencia: MIT — si quieres usar otro tipo de licencia, actualiza este archivo.

---

Si necesitas que el README incluya instrucciones adicionales (por ejemplo scripts de build, pipelines, o pruebas), dime qué herramienta usas y lo adapto.

Archivo creado: `README.md` — documentación general del proyecto, cómo ejecutar y descripción de la estructura.
