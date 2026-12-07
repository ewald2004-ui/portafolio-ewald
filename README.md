# Portafolio — Ewald Zamorano Valero

Sitio de una página conectado al perfil de Behance
[behance.net/ewaldzv](https://www.behance.net/ewaldzv). Los proyectos, las portadas y
las estadísticas se actualizan solos desde el perfil.

## Estructura

```
index.html                  Sitio completo (HTML + CSS + JS)
data/behance.json           Datos sincronizados (fuente de verdad)
data/behance.js             Los mismos datos, para cargar con <script> (funciona en file://)
assets/projects/<id>.webp   Portadas descargadas, nombradas por ID de proyecto
assets/projects/<id>/       Imágenes y videos completos de cada proyecto (galería)
assets/img/avatar.jpg       Retrato usado en "Sobre mí"
assets/video/hero-oceano-real-loop.mp4 Video en loop del hero (1080p, ancho completo)
assets/img/hero-oceano-real-poster.jpg  Portada del video y vista previa al compartir
scripts/sync_behance.py     Sincronizador con Behance (solo Python 3, sin dependencias)
.github/workflows/          Actualización automática cada 15 min con GitHub Actions
```

## Cómo verlo

Abre `index.html` con doble clic. No necesita servidor ni instalar nada.

## Actualización automática

El flujo de trabajo `.github/workflows/sync-behance.yml` sincroniza **cada 15
minutos de forma continua**. GitHub no respeta los cron de 15 minutos (los retrasa
horas o incluso días), así que el flujo mantiene una ejecución viva que sincroniza
y se vuelve a encadenar al terminar. El cron (`3,18,33,48`) queda solo como
respaldo por si el bucle se detuviera, y un cambio en `scripts/sync_behance.py`
reinicia el bucle de inmediato. También se puede lanzar a mano desde la pestaña
**Actions** de GitHub:

1. Lee todos los proyectos del perfil público de Behance (GraphQL paginado) y la
   página del perfil.
2. Descarga las portadas nuevas y elimina las que ya no existen.
3. Descarga todas las imágenes y videos de cada proyecto a `assets/projects/<id>/`;
   los archivos ya presentes se reutilizan.
4. Regenera `data/behance.json` y `data/behance.js`.
5. Hace commit solo si hubo cambios.

Para detener la sincronización automática, desactiva el workflow en **Actions →
Sincronizar con Behance → ⋯ → Disable workflow**. Si solo cancelas una ejecución,
el bucle puede reiniciarse con el cron de respaldo.

Para activarlo:

1. Crea un repositorio en GitHub y sube el contenido de esta carpeta como raíz.
2. En **Settings → Actions → General**, permite que los workflows escriban en el
   repositorio (*Read and write permissions*).
3. Publica con **GitHub Pages** (Settings → Pages → rama `main`) o conecta el
   repositorio a **Netlify/Vercel**. Cada commit del bot vuelve a desplegar el sitio.

Si publicas con Netlify, lo más simple es conectar el repositorio (Netlify despliega
automáticamente con cada commit). Netlify Drop, en cambio, es una copia manual y no
recibe las actualizaciones del bot.

## Sincronizar a mano

```bash
python3 scripts/sync_behance.py
```

No requiere `pip install`: usa solo la biblioteca estándar de Python 3.9+.
Cada ejecución imprime cuántos proyectos encontró y qué archivos descargó.

## Cómo funciona

- **Contenido completo**: por cada proyecto se descargan todas sus imágenes y
  videos a `assets/projects/<id>/` y se listan en `media` dentro de los datos.
  Al abrir una tarjeta se muestra esa galería completa dentro del sitio, sin
  botón ni redirección a Behance. Los videos se obtienen de URLs firmadas que
  caducan, por eso el bot vuelve a pedirlas en cada sincronización; si el
  contenido ya está descargado, no se vuelve a bajar.
- **Proyectos y portadas**: GraphQL público de Behance
  (`behance.net/v3/graphql`), paginado de 12 en 12 hasta traer el perfil completo.
  Las imágenes se piden en 808 px WebP. Si GraphQL falla, el script usa como
  respaldo el feed RSS (`behance.net/feeds/user?username=ewaldzv`), que solo
  entrega los últimos 12 proyectos.
- **Estadísticas, colores y experiencia**: se leen de la página pública del perfil.
  Si Behance cambia el HTML y esa lectura falla, el script conserva las estadísticas
  anteriores y no rompe la sincronización.
- **Categorías**: se deducen del título (`Campañas`, `Videos`, `Inmobiliario`, `Stand`
  o `Proyecto`). Los filtros y contadores se generan solos en el navegador.
- **Orden**: primero el proyecto destacado, luego `Videos`, `Campañas`,
  `Inmobiliario`, `Stand` y `Proyecto`; dentro de cada grupo, el proyecto más
  reciente va primero, salvo el video destacado. El orden se define en
  `CATEGORY_ORDER` (`scripts/sync_behance.py`) y en `index.html` (filtros).
- **Proyecto destacado**: `FEATURED_ID` (`scripts/sync_behance.py`) fija un proyecto
  como el primero de la grilla, sin importar categoría ni fecha; ocupa la tarjeta
  ancha. Hoy es "Campaña Aerochamber Laboratorios ABBOTT" (`257691301`). Para
  cambiarlo, reemplaza ese ID por el del proyecto que quieras destacar.
- **Video destacado**: `VIDEO_FEATURED_ID` fija el primero dentro de `Videos`.
  Hoy es "Video Presentación BioGaia FAR" (`257690171`).
- **Correcciones de títulos**: `TITLE_FIXES` (`scripts/sync_behance.py`) reemplaza
  títulos por ID de proyecto. Sirve para corregir erratas de Behance y para
  distinguir proyectos que se llamaban igual. Se aplica en cada sincronización.
- **Video del hero**: es fijo (`assets/video/hero-oceano-real-loop.mp4`), no cambia con la
  sincronización. Reproduce en loop, sin sonido y en línea; si el visitante tiene
  activado “reducir movimiento”, se muestra `assets/img/hero-oceano-real-poster.jpg`.
  Es footage real: un recorte de 10 s en 1080p/30 fps de “A Person Swimming Underwater”
  de [Pexels](https://www.pexels.com/video/a-person-swimming-underwater-4300092/)
  (licencia gratuita para uso comercial). El último 1,2 s se disuelve hacia el inicio,
  así que el loop no muestra el corte. Los textos sobre el video son blancos y no
  llevan sombra; el contraste viene del azul verdoso natural del footage.
  Para reemplazarlo, guarda el video nuevo con el mismo nombre y actualiza el
  *poster* si corresponde.
- **Proyectos**: se muestran todos los del perfil (hoy 73). Las portadas se descargan
  al repositorio, así que el sitio no depende de Behance para cargar.

## Personalizar

- **Textos, sección "Sobre mí", contacto y redes**: se editan directamente en
  `index.html`.
- **Categorías**: se asignan en `scripts/sync_behance.py` (función `category_for`).
- **Títulos cortos**: función `short_title` del mismo script.
- **Colores del sitio**: variables CSS al inicio de `index.html` (`--accent`, etc.).

No edites `data/behance.js` a mano: se sobrescribe en cada sincronización. Si necesitas
corregir algo puntual, hazlo en `data/behance.json` o mejor en el script.

## Publicar

- **GitHub Pages**: sube la carpeta a un repositorio y activa Pages en Settings.
- **Netlify / Vercel**: conecta el repositorio; el despliegue es automático.
- **Netlify Drop** (rápido, sin repo): arrastra la carpeta a <https://app.netlify.com/drop>.
  Sin repositorio no hay actualización automática.

Cuando tengas dominio propio, actualiza `<link rel="canonical">` y las etiquetas `og:`
del `<head>` con la URL final.

## Nota sobre las imágenes

Las portadas se descargan desde el CDN de Behance para que el sitio cargue rápido y
funcione sin conexión. Los derechos de cada pieza son de sus autores y clientes.
