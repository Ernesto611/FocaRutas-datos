# FocaRutas — datos

Paquetes de datos que descarga la app **FocaRutas** (rutas de transporte público de Morelia, Michoacán)
para actualizarse sin publicar una versión nueva de la app.

Este repositorio no contiene código: solo **releases** con los archivos que publica el pipeline de datos.

- `manifest.json` — manifiesto firmado (ECDSA P-256). La app lo lee siempre desde
  `https://github.com/Ernesto611/FocaRutas-datos/releases/latest/download/manifest.json`
  y rechaza cualquier manifiesto o paquete que no verifique (firma, SHA-256, tamaño y esquema).
- `routes-N.json.gz` — catálogo de rutas (`morelia_routes.json`, versión N).

## Licencia y atribución

Los paquetes contienen una base de datos **derivada de OpenStreetMap** combinada con información propia
(relevamiento en campo de rutas, variantes y terminales).

- © OpenStreetMap contributors — https://www.openstreetmap.org/copyright
- Se distribuyen bajo la **Open Database License (ODbL) 1.0**: https://opendatacommons.org/licenses/odbl/1-0/
  Puedes copiarlos, distribuirlos y adaptarlos siempre que atribuyas a OpenStreetMap y a FocaRutas, y que
  compartas las bases de datos derivadas bajo la misma licencia.
