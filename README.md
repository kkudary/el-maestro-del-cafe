# El Maestro del Café - PWA

## Abrir localmente

Las PWA y los módulos JavaScript requieren un servidor local. Desde esta carpeta ejecuta:

```bash
python3 -m http.server 8080
```

Luego abre `http://localhost:8080`.

## Publicar

### Netlify / Cloudflare Pages
Sube la carpeta completa o arrástrala al panel de despliegue. No se necesita comando de compilación. El directorio de publicación es la raíz.

### GitHub Pages
Sube todos los archivos a un repositorio y activa Pages desde la rama principal y la carpeta raíz.

## Agregar un bono futuro

1. Crear `assets/data/documents/nuevo-bono/`.
2. Añadir su `manifest.json` y sus archivos de secciones.
3. Añadir portada e imágenes en `assets/images/`.
4. Registrar el manifiesto en `assets/data/library.json`.
5. Crear su índice en `assets/data/search/`.
6. Actualizar la versión `V` en `service-worker.js`.
7. Ejecutar validación de rutas, JSON y caché.

## No eliminar

No elimines `manifest.json`, `service-worker.js`, `offline.html`, `assets/data/`, `scripts/` ni `styles/`.
