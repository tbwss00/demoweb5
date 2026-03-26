# True Blue Welding Services – Landing Page v3

## Estructura de archivos
tbws_v3/
├── index.html       ← Landing page principal
├── styles.css       ← Estilos responsive (320px / 750px / 1000px+)
├── script.js        ← Bilingüe ES/EN + menú móvil + nav activo
└── assets/img/      ← Carpeta para logo e imágenes propias

## Paleta de colores
- Fondo principal:  #FFFFFF / #F4F6F5
- Teal corporativo: #4C8F8A
- Teal oscuro:      #2F6664
- Texto:            #1E2B2A
- Muted:            #6B7B7A
- Borde:            #DDE3E2
- Header/Footer bg: #1A2E2D

## Cómo usar

### 1. Abrir en VS Code
Abre la carpeta `tbws_v3/` en VS Code.
Instala la extensión "Live Server" y haz clic en "Open with Live Server".

### 2. Cambiar logo
Reemplaza `assets/img/logo.png` con tu logo real.
En `index.html` busca `.logo-true` y `.logo-sub` para ajustar el texto del logo.

### 3. Cambiar imágenes
Las fotos vienen de Unsplash (URL directa). Para usar imágenes propias:
- Guarda los archivos en `assets/img/`
- Reemplaza las URLs en index.html por: `assets/img/tu-imagen.jpg`

### 4. Cambiar textos
Todos los textos están centralizados en `script.js` en el objeto `T`:
- `T.es` → contenido en español
- `T.en` → contenido en inglés

### 5. Cambiar datos de contacto
Busca en `index.html`:
- `+61 400 000 000` → tu teléfono real
- `info@truebluewelding.com.au` → tu email real
- `https://wa.me/61400000000` → tu número de WhatsApp

### 6. Publicar
- **Vercel**: arrastra la carpeta a vercel.com/new
- **Netlify**: arrastra la carpeta a netlify.com/drop
- **Hostinger / cPanel**: sube los archivos por FTP a `public_html/`

## Breakpoints responsive
- Desktop:  1001px+
- Tablet:   751px – 1000px
- Mobile:   320px – 750px

## Próximas páginas
El menú está listo para enlazar a:
- /services → Detalle de servicios
- /projects → Galería completa de proyectos
- /about    → Página completa Acerca De
- /contact  → Página de contacto extendida
