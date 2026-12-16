# Visor 3D LiDAR y Análisis de Líneas Visuales — Veracruz (Segovia)

Visores WebGL2 **100 % autocontenidos** generados a partir de datos LiDAR PNOA 2025, Catastro y cartografía oficial (`EPSG:25830`), con ámbito ampliado (+50 m sobre la zona de corte).

## Contenido mínimo incluido
- **`index.html`**: redirección automática al Visor 3D para publicación directa en GitHub Pages.
- **`visor_3D_veracruz.html`**: Visor 3D General (MDT 3D, 5 mapas base proyectados en relieve, 160 edificios Catastro rectilíneos, 1.399 copas arbóreas redondeadas, nube LiDAR recortada y vegetación filtrada, editor dinámico de rangos de altura y colores, carga de `.shp`, secciones 3D X/Y/Z, escala gráfica, consulta de altura por clic y exportación PNG/JPG hasta 4K).
- **`visor_perfiles_veracruz.html`**: Visor de Perfiles Longitudinales 3D, análisis de Líneas Visuales (LOS) por 2 puntos o track multipunto (dibujado o importado desde GeoJSON/GPX/KML/CSV), volumen 3D de buffer (3 m, 5 m, 10 m), capas `.shp` y secciones 3D.
- **`.nojekyll`**: desactiva el procesado Jekyll para publicación instantánea en GitHub Pages.

> No es necesario subir archivos `.LAZ`, GeoTIFF ni scripts de Python: toda la geometría, rejillas de altura, texturas de mapas base y el perímetro `Area_estudio.shp` están incrustados y comprimidos dentro de los dos HTML.

## Cómo publicarlo en GitHub Pages (3 pasos)
1. Crea un repositorio nuevo en GitHub (p. ej. `visor-lidar-veracruz`).
2. Sube únicamente el contenido de esta carpeta (`index.html`, `visor_3D_veracruz.html`, `visor_perfiles_veracruz.html`, `README.md` y `.nojekyll`).
3. En el repositorio, entra en **Settings → Pages → Build and deployment → Source: Deploy from a branch** (`main` / `/ (root)`) y guarda. En ~1 minuto quedará publicado en `https://<tu-usuario>.github.io/<tu-repo>/`.
