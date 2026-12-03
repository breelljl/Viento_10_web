# Viento 10 · prototipo web

Prototipo de la web del Hotel Viento 10 (Córdoba), hecho en HTML, CSS y JavaScript sin framework ni paso de compilación. Se publica en Vercel desde la rama `main`, sirviendo la carpeta `src/` tal cual.

## Arrancar en local

```
npm install
npm start          # live-server en http://127.0.0.1:8080 con recarga automática
```

## Estructura

```
src/
├── index.html         Home
├── hotel.html         El Hotel
├── habitaciones.html  Habitaciones (fichas + galería)
├── vivir.html         Vivir Viento 10
├── cordoba.html       Sobre Córdoba (ruta dibujada con el scroll, carrusel del blog)
├── blog.html          Listado del blog (los artículos enlazan a la web actual del hotel)
├── articulo.html      Plantilla de artículo (Le Corbusier)
├── contacto.html      Contacto y preguntas frecuentes
├── legal.html         Aviso legal · Privacidad · Cookies (anclas #aviso-legal, #privacidad, #cookies)
├── en/index.html      Home en inglés (las rutas a recursos usan ../)
├── css/tokens.css     Todas las medidas, colores, tipos y tiempos como variables (comentadas)
├── css/style.css      Estilos, por secciones; al final, bloques de tableta y portátil
├── js/main.js         Todo el comportamiento, en bloques independientes (IIFE) por componente
└── assets/            Fuentes (Canela, Gotham Pro, Bon Vivant) e imágenes por página
docs/adaptacion-portatiles.md   Cómo se adapta el diseño a pantallas bajas (portátiles)
```

## Convenciones

- **Tokens:** cualquier valor de diseño va en `css/tokens.css` como variable, con un comentario. `style.css` solo los usa.
- **Puntos de corte:** móvil `max-width: 767px`; tableta en vertical `(max-width: 1023px) and (orientation: portrait)`; portátil `min-width: 768px and max-height: 900px` (ver `docs/`). El diseño de escritorio sale de un Figma de 1440 px.
- **Caché:** los CSS y JS se enlazan con `?v=AAAA-MM-DDx`. Al publicar cambios hay que subir esa versión en todos los HTML (también `en/`).
- **Idiomas:** el mapa `PAGES` de `main.js` relaciona cada página española con su versión en `en/`. Mientras una página no esté traducida, EN lleva a `en/index.html`.
- **Componentes de JS:** cada bloque comprueba si su elemento existe en la página y, si no, no hace nada. El calendario de la barra de reserva cambia sus textos según `<html lang>`.

## Pendiente

- Botón «Ver disponibilidad» de la barra de reserva (Home y Habitaciones): todavía lleva `href="#"`; falta conectarlo al motor de reservas (direct-book) con las fechas y personas elegidas.
- Contacto: enlaces de las rutas desde Sevilla/Málaga/Granada y Madrid (`href="#"`).
- Legal: textos definitivos del hotel.
- Traducción al inglés del resto de páginas (a la espera de los textos del cliente).
- Blog: solo el artículo de Le Corbusier tiene página propia; el resto enlaza a hotelviento10.es.
