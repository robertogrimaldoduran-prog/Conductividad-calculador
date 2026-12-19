# Conductividad calculador 💧

Aplicación web progresiva (PWA) para convertir lecturas de conductividad eléctrica (EC) a TDS y salinidad.

## Funciones
- EC como valor de entrada.
- TDS = EC × 0.5, mostrado sin decimales.
- Salinidad = EC ÷ 2000, mostrada con dos decimales.
- Tolerancia fija de ±7 ppm y rango de referencia correspondiente.
- Instalación como aplicación y soporte sin conexión mediante Service Worker.

## Archivos
- `index.html`: interfaz y cálculos.
- `manifest.webmanifest`: metadatos de instalación.
- `sw.js`: caché y funcionamiento sin conexión.
- `icon.svg`: icono de gota de agua.

## Publicación
El repositorio puede publicarse con GitHub Pages desde **Settings → Pages**, usando la rama `main` y la carpeta raíz (`/`).

Proyecto experimental. Las conversiones son aproximadas y deben validarse contra el medidor físico antes de utilizarse como referencia operativa.