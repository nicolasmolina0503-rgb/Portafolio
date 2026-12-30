# Portafolio de Nicolás Molina

Portafolio interactivo de diseño y estrategia de contenido. Las tarjetas se abren al tocarlas y muestran los proyectos con sus videos y fotos.

## Estructura

- `index.html`: la página completa.
- `videos/`: los videos del portafolio. Debe quedar en la misma carpeta que `index.html`.

## Publicación

- **Vercel:** el proyecto está conectado a este repositorio. Cada cambio que se confirma en la rama `main` publica una nueva versión automáticamente.
- **GitHub Pages (alternativa):** en Settings → Pages, elige *Deploy from a branch*, la rama `main` y la carpeta `/ (root)`.

## Editar

Abre `index.html` con cualquier editor de texto.

- **Orden y posición de las tarjetas:** busca `var ORD=`. `ROT` define la inclinación y `DY` la altura de cada tarjeta.
- **Textos y galería de cada proyecto:** busca `var P=[`. `t` es el título, `c` la etiqueta, `d` la descripción y `g` la galería.
- **Sobre mí y contacto:** secciones `id="sobre-mi"` e `id="contacto"`.
- **Colores:** al inicio del archivo, dentro de `:root{ ... }`.

Los textos y las posiciones que se cambian directamente en la página se guardan solo en el navegador donde se hicieron. Para que queden para todos, cámbialos en `index.html` y súbelo de nuevo al repositorio.

## Videos

Los archivos están en formato MP4 (H.264 con audio AAC), compatibles con todos los navegadores modernos.
