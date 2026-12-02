# LOVE.exe · RiotyWeb

PWA de entretenimiento con una sola página principal: HTML, CSS y JavaScript integrados en `index.html`.

## Incluye
- Diseño Dark Romance responsive para móvil y escritorio.
- Porcentaje determinista (0–99%) calculado localmente con FNV-1a.
- Revelación animada con partículas, destellos y onda expansiva.
- Sonido opcional generado con Web Audio API.
- Compartir resultado.
- Pacto humorístico para forzar un porcentaje entre 0 y 100.
- Instalación PWA y caché offline.

## Ejecutar localmente
Usa un servidor local (por ejemplo, Live Server en VS Code). El service worker requiere HTTPS o localhost; abrir el HTML mediante `file://` no permite instalar la PWA.

## Publicar
Sube el repositorio a Cloudflare Pages o GitHub Pages. No requiere backend, base de datos, API keys ni dependencias externas.

## Instalar en Android
Abre la URL HTTPS en Chrome y elige **Instalar aplicación** o **Añadir a pantalla de inicio**.

## Algoritmo
Los nombres se normalizan y se ordenan antes de aplicar FNV-1a. Los mismos dos nombres generan siempre el mismo porcentaje. El algoritmo devuelve 0–99; 100 queda reservado para el modo manual.

El porcentaje es ficticio y solo sirve para entretenimiento. Los nombres se procesan en el dispositivo y no se envían a ningún servidor. El supuesto entrenamiento de IA del pacto es una broma: no se recopilan datos ni se entrena ningún modelo.
