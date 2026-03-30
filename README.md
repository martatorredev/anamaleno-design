# Ana Maleno · one page en HTML

Proyecto estático para `anamaleno.design`, planteado como una one page centrada en:

- diseño web a medida
- trabajo en Figma o Penpot
- WordPress
- accesibilidad
- sostenibilidad web
- open source
- colaboración con Marta Torre / Torrezno Estudio cuando el proyecto necesita diseño + desarrollo

## Estructura del proyecto

```text
ana-maleno-site-pro/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── img/
│   └── ana-maleno-workspace.png
└── README.md
```

## Qué incluye

- `index.html`: estructura completa de la one page
- `css/styles.css`: estilos separados del HTML
- `js/main.js`: menú móvil + animaciones suaves con `IntersectionObserver`
- `img/ana-maleno-workspace.png`: foto de Ana integrada en la web
- `README.md`: documentación básica para editar y publicar

## Posicionamiento de la web

La web está planteada para vender a Ana como una profesional que:

- diseña webs a medida
- trabaja en Figma o Penpot
- piensa en accesibilidad y sostenibilidad
- entiende WordPress
- puede trabajar sola en diseño o coordinada con desarrollo
- colabora con Marta Torre dentro de Torrezno Estudio

## Cómo abrirla en local

No necesitas nada especial.

1. Descomprime el proyecto
2. Abre `index.html` en el navegador

También puedes usar una extensión de servidor local en VS Code, pero no es obligatorio.

## Cómo publicarla

Sube al hosting el contenido completo de la carpeta:

- `index.html`
- carpeta `css`
- carpeta `js`
- carpeta `img`

Al ser una web estática, no necesita backend ni base de datos.

## Personalización rápida

### 1. Cambiar textos
Edita `index.html`.

### 2. Cambiar colores
Edita el bloque `:root` dentro de `css/styles.css`.

Variables principales:

```css
:root {
  --bg: #101217;
  --accent: #7fc7ff;
  --text: #f5f7fb;
  --muted: #b8c1d9;
}
```

### 3. Cambiar la foto
Sustituye el archivo:

```text
img/ana-maleno-workspace.png
```

Si cambias el nombre del archivo, actualiza también la ruta dentro de `index.html`.

### 4. Cambiar el email
Busca esta línea en `index.html`:

```html
<a class="contact-mail" href="mailto:hola@anamaleno.design">hola@anamaleno.design</a>
```

### 5. Cambiar enlaces de colaboración
Busca `torreznoestudio.com` en `index.html`.

## Accesibilidad

La base de la web incluye:

- enlace para saltar al contenido principal
- foco visible
- contraste alto
- navegación por teclado
- menú móvil accesible
- respeto por `prefers-reduced-motion`
- HTML semántico

## Mejoras que puedes añadir después

- favicon
- Open Graph completo con imagen social
- portfolio real con proyectos
- página de aviso legal / privacidad si la publicáis con formularios o más estructura
- versión WebP de la foto
- imágenes responsive con `srcset`
- medición con analytics si os interesa

## Créditos

Diseño: Ana Maleno  
Desarrollo: Marta Torre
