# Design System - Sistema de Gestión de Rescates

Biblioteca de componentes UI reutilizables desarrollada con HTML5 y CSS3 puro.

## Contenido

- `index.html`: demostración de botones, formulario, tarjetas y badges.
- `style.css`: variables CSS, estilos base, componentes y reglas responsive.

## Cómo ejecutar

1. Descarga o clona el proyecto.
2. Abre la carpeta en Visual Studio Code.
3. Abre `index.html` en el navegador. También puedes usar la extensión Live Server.
4. Modifica las variables de `:root` en `style.css` para adaptar la paleta de colores.

## Componentes disponibles

### Botones

Usa la clase base `btn` junto con un modificador:

- `btn btn-primary`: acción principal.
- `btn btn-secondary`: acción secundaria.
- `btn btn-danger`: acción destructiva.

### Formularios

Agrupa cada control dentro de `form-field`. Cada `input` debe tener un `label` asociado mediante `for` e `id`. Los estados `:hover` y `:focus` están definidos en CSS.

### Tarjetas

Usa `animal-card` como contenedor. Dentro puedes incluir `animal-visual`, `animal-card-content`, datos del animal y botones.

### Badges

- `badge badge-high`: urgencia alta.
- `badge badge-medium`: urgencia media.
- `badge badge-low`: urgencia baja.
- `badge badge-success`: estado positivo.

## Personalización

Los colores, tipografía, radios y sombras están centralizados en `:root` al inicio de `style.css`. Cambia esos valores para mantener una identidad visual consistente.

## Accesibilidad y adaptación

- Se utiliza `lang="es"` y etiquetas semánticas.
- Los campos tienen etiquetas asociadas.
- Los botones tienen estados de foco visibles.
- Los colores se acompañan de texto para comunicar los estados.
- La página se adapta a pantallas pequeñas mediante media queries.
- Se respeta la preferencia `prefers-reduced-motion`.

## Tecnologías

HTML5 y CSS3, sin frameworks ni librerías externas.
