# HeroCraft Pomodoro

App Pomodoro gamificada en HTML, CSS y JavaScript puro. Esta carpeta se puede publicar directamente en GitHub Pages.

## Archivos para subir a GitHub

- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `assets/hero-final-v2-transparent.png`
- `assets/icons/icon-192.png`
- `assets/icons/icon-512.png`
- `assets/icons/maskable-512.png`
- `.nojekyll`
- `README.md`

## Publicar con GitHub Pages

1. Crea un repositorio en GitHub.
2. Sube todos los archivos de esta carpeta.
3. En GitHub, entra a `Settings` > `Pages`.
4. En `Build and deployment`, elige `Deploy from a branch`.
5. Selecciona la rama `main` y la carpeta `/root`.
6. Guarda y espera a que GitHub genere el enlace.

## Guardado del progreso

El progreso se guarda localmente en el navegador de cada persona con `localStorage`.

Esto significa:

- No necesita registro.
- No necesita base de datos.
- Cada usuario que abra el enlace tendrá su propio avance en su dispositivo/navegador.
- El progreso permanece mientras el usuario no borre los datos del navegador para ese sitio.
- Si cambia de celular o navegador, puede usar `Exportar` e `Importar` para mover su avance.

No se usa IMEI ni IP. El IMEI no está disponible para apps web normales por privacidad, y la IP cambia según la red.

## Instalar en Android

La app está preparada como PWA. Después de publicarla en GitHub Pages:

1. Abre el enlace desde Chrome en Android.
2. Toca el menú de tres puntos.
3. Elige `Instalar app` o `Agregar a pantalla principal`.
4. La app quedará instalada con ícono y abrirá en modo independiente.

Para generar un APK nativo real se necesita Android Studio o Android SDK/Gradle. Este proyecto puede envolverse más adelante con Capacitor, TWA/Bubblewrap o Android Studio WebView.
