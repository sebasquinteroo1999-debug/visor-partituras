# visor-partituras

Visor de hojas de acordes (PDF) para iPhone y iPad. Funciona sin internet.

- Abrir: https://sebasquinteroo1999-debug.github.io/visor-partituras/
- La biblioteca se guarda solo en cada equipo. Los PDF vienen de la carpeta Orquesta de iCloud Drive.
- "↻ Actualizar carpeta" (v2.15): elige la carpeta de iCloud de la lista abierta (solo PDF sueltos, no subcarpetas). La lista recuerda su carpeta; al elegir la misma, copia lo nuevo/cambiado y quita lo borrado sin preguntar. "+ Agregar PDF" sigue eligiendo PDF sueltos.
- Al cambiar cualquier archivo, subir `VERSION` en `sw.js` para que los equipos bajen la versión nueva.

## Reproductor (carpeta `intros/`, antes "Intros")
Reproductor de MP3 y WAV sin internet. Se elige una carpeta de Archivos/iCloud (iOS 18.4+); cada subcarpeta es una pestaña.
"Actualizar carpeta" vuelve a leerla: copia solo lo nuevo o cambiado (tamaño/fecha) y quita lo borrado.
URL: https://sebasquinteroo1999-debug.github.io/visor-partituras/intros/
- Tiene su propio service worker (`intros/sw.js`, caché `intros-…`). El del visor ignora `/intros/`.
- Audios en IndexedDB del equipo (base "reproductor": almacenes `meta` y `audio`, clave = ruta relativa). La base vieja "intros" solo se borra si el usuario lo pide en Carpetas.
- Al cambiar archivos de `intros/`, subir VERSION en `intros/sw.js` y APP_VERSION en `intros/index.html`.
