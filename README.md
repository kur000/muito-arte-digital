# Muito Arte Digital — sitio web

Landing de una sola página (`index.html`) para el evento **Muito Arte Digital**
(sábado 20 de marzo de 2027, Muito Radio, Charlone 34, Chacarita).
HTML + CSS + un poco de JavaScript, sin librerías ni build. Las fuentes están
incluidas en `assets/fonts` (Archivo Narrow e IBM Plex Mono, licencia OFL).

## Estructura

```
index.html
.nojekyll
assets/
  logo-inline.svg
  logo-stacked.svg
  masa-puntos.png
  masa-puntos-papel.png
  fonts/   (woff2)
  img/     (fotos de los espacios, JPG optimizados)
```

## Ver el sitio en tu compu

Abrí `index.html` con doble clic. Para probarlo como en internet:

```
python -m http.server 8000
```

y entrá a http://localhost:8000.

## Publicarlo en GitHub Pages

1. Creá un repositorio en GitHub (por ejemplo `muito-arte-digital`).
2. Subí **el contenido de esta carpeta** (no la carpeta contenedora): `index.html`,
   `.nojekyll`, `assets/`, `README.md`.
3. En el repositorio: **Settings → Pages → Build and deployment**.
   En *Source* elegí **Deploy from a branch**, rama **main**, carpeta **/ (root)** y guardá.
4. En uno o dos minutos queda online en `https://TU-USUARIO.github.io/muito-arte-digital/`.

Con Git desde la terminal, dentro de esta carpeta:

```
git init
git add .
git commit -m "Sitio Muito Arte Digital"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/muito-arte-digital.git
git push -u origin main
```

## Cosas para completar

- **Botón "Comprar anticipada"**: cambiá el `href="#entrada"` por el link de venta
  (buscá el comentario `PENDIENTE` en `index.html`).
- **Line-up**: reemplazá `[Artista 1–4]` y `[DJ 1–2]` en la sección Programa.
- Si querés, agregá una imagen para redes (`og:image`) en el `<head>`.
