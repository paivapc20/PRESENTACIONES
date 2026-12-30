# Fuente Viva · Servicio del Campo

**PWA en español** para organizar y preparar el servicio del campo, basada en publicaciones y páginas oficiales de [jw.org](https://www.jw.org/es/) y la Biblioteca en Línea Watch Tower.

## Contenido

- **12 temas bíblicos** organizados para el ministerio, cada uno con puntos clave, textos bíblicos, preguntas para conversar, ideas de revisita y publicaciones oficiales.
- **Archivo cronológico 2015–2026** (108 ediciones oficiales):
  - **2015** — 12 números de *Nuestro Ministerio del Reino* (presentaciones y sugerencias).
  - **2016–2017** — 24 portadas mensuales de *Ideas para presentar las publicaciones*.
  - **2018–2023** — 54 portadas bimestrales de *Ideas para conversar* (72 meses).
  - **2024–2026** — 18 cuadernos bimestrales con 156 escenarios semanales («Empiece conversaciones» / «Empecemos conversaciones»).
- **34 «Verdades bíblicas que nos encanta enseñar»** (Apéndice A de *Hacer discípulos: una obra de amor*).
- **PDFs descargables** por tema, edición, semana, verdad, año, dossier personal y guía completa; cada PDF incluye preguntas, textos bíblicos, ideas para revisitas, fecha de publicación y enlaces a jw.org.
- Búsqueda global, favoritos, registro de temas usados y notas personales (almacenamiento local).
- Instalable como PWA con funcionamiento sin conexión.

> Proyecto personal de estudio. No está afiliado oficialmente a los Testigos de Jehová.

## Desarrollo local

```bash
npm install
npm run dev      # servidor de desarrollo
npm run build    # compilación de producción (dist/)
```

## Origen de los datos

El catálogo estructurado (`src/data/archiveData.json`) se compiló en diciembre de 2026 desde fuentes oficiales:

- Biblioteca en Línea Watch Tower (wol.jw.org) — documentos HTML de cada portada y semana.
- API de publicaciones de jw.org (app.jw-cdn.org) — enlaces PDF oficiales y metadatos.

Para regenerar el catálogo desde cero:

```bash
python3 -m pip install --target scripts/pydeps pypdf Pillow beautifulsoup4
python3 scripts/scrape_jw.py
```

## Publicar en GitHub Pages

El repositorio incluye un workflow (`.github/workflows/deploy.yml`) que compila y publica automáticamente en cada push a `main`:

1. Sube el repositorio a GitHub (ver abajo).
2. En el repositorio: **Settings → Pages → Source** y selecciona **GitHub Actions**.
3. Tu PWA estará disponible en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Subir a GitHub

```bash
git remote add origin https://github.com/TU-USUARIO/fuente-viva.git
git branch -M main
git push -u origin main
```
