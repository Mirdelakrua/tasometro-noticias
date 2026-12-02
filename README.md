# tasometro-noticias

Noticias diarias de finanzas personales para Argentina que publica [tasometro.com.ar](https://tasometro.com.ar).

`noticias.json` → `noticias[]`: cada nota con `slug`, `categoria` (`mercado-argentino`, `mercado-internacional`, `tasas`, `dolar`, `inflacion`), `titulo`, `h1`, `descripcion`, `resumen`, `publicado`, `modificado`, `cuerpo` (HTML simple), `datos_clave`, `faqs`, `fuentes` y `relacionados`. El sitio lo lee cada 3 horas y publica las notas nuevas.

Campo opcional `imagen` (desde dic-2026, pensado para Google Discover): `{"url", "ruta", "alt", "ancho", "alto"}`. El archivo vive en `imagenes/<slug>.jpg` (1600×900, ≥1200 px de ancho) y `url` apunta a su versión raw de GitHub. Para que se vea en el sitio, la plantilla de la nota tiene que leer este campo (imagen destacada + `og:image` + `max-image-preview:large`).
