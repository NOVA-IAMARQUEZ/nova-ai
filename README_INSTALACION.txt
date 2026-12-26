NOVA AI — INSTALACIÓN DESDE ANDROID

IMPORTANTE
Esta entrega es una primera aplicación web instalable (PWA), no un APK nativo.
Funciona como panel local: proyectos, notas, lista de revisión y aprobaciones.
Todavía NO contiene un modelo de IA conectado ni ejecuta tareas autónomas.

FORMA RECOMENDADA: PUBLICAR GRATIS CON GITHUB PAGES
1. Descarga y extrae NOVA_AI_Mobile.zip en tu teléfono.
2. En Chrome, entra en https://github.com y crea una cuenta o inicia sesión.
3. Crea un repositorio nuevo llamado nova-ai (puede ser público para Pages).
4. Dentro del repositorio, pulsa Add file > Upload files.
5. Sube index.html, manifest.webmanifest y sw.js, y la carpeta icons con sus dos PNG.
   Si GitHub móvil no deja subir una carpeta, crea la carpeta icons desde Add file >
   Create new file y escribe icons/.gitkeep; después sube icon-192.png e icon-512.png
   usando Add file > Upload files.
6. Ve a Settings > Pages.
7. En Build and deployment, elige Deploy from a branch; selecciona main y /(root).
8. Guarda y espera a que GitHub Pages muestre la dirección publicada.
9. Abre esa dirección en Chrome Android. Menú ⋮ > Instalar aplicación
   (o Añadir a pantalla principal).
10. Abre NOVA AI desde el icono instalado.

NOTAS
- La publicación requiere HTTPS para permitir la instalación PWA y el modo offline.
- Las misiones, notas y aprobaciones se guardan en el almacenamiento del navegador
  del dispositivo. Usa Ajustes > Exportar mis datos para hacer copias.
- No guardes claves API en esta web. Para conectar un modelo de IA más adelante
  construiremos un backend seguro. Las llamadas a modelos pueden tener límites y costos.
- Para convertirla en APK nativa más adelante, necesitaremos Android Studio/Gradle
  o un servicio de compilación confiable.
