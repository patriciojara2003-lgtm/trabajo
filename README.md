# Gestión CMMS — Asset Intelligence

Aplicación web estática basada exclusivamente en el libro `Entrega_1_gestion_activos_completado ivan.xlsx`.

## Ejecutar localmente

Abre `index.html` con un servidor estático local (por ejemplo, la extensión Live Server de VS Code). `data.json` debe permanecer junto a `index.html`.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub.
2. Sube `index.html`, `data.json` y `README.md` a la raíz.
3. En Settings → Pages, selecciona Deploy from a branch, rama `main` y carpeta `/ (root)`.
4. Guarda y espera la URL que entrega GitHub Pages.

## Alcance y limitaciones

- La información mostrada se extrajo de las hojas del Excel con valores guardados.
- No se importan CSV ni se simula una carga CMMS nueva.
- FMECA/RCM, planificación y validación aparecen como pendientes cuando las hojas del libro no tienen datos suficientes.
- Los promedios simples del resumen de indicadores se identifican como tales.
- Los cálculos y tablas no sustituyen la revisión de las fórmulas originales del Excel.
