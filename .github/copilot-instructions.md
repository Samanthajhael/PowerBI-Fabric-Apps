# Instrucciones para GitHub Copilot

Responde siempre en español sencillo y explica brevemente el porqué de cada cambio.

## Contexto del proyecto

- Repositorio de aprendizaje con **Power BI Desktop for Apps** (preview) y **Fabric Apps / Rayfin**.
- `apps/<nombre>/`: proyectos de report apps. Cada visual = una consulta `.dax` + una especificación Vega-Lite `.json` en `src/queries/`. Backend en `rayfin/rayfin.yml`.
- `modelos/`: modelos semánticos en formato PBIP/TMDL. Son la fuente de verdad de nombres de tablas, columnas y medidas.

## Reglas

- No inventes tablas, columnas ni medidas: búscalas en los archivos `.tmdl` de `modelos/`. Si no las encuentras, dilo.
- DAX: usa `DEFINE`/`EVALUATE` y `SUMMARIZECOLUMNS` en consultas; referencia medidas como `[Medida]` y columnas como `'Tabla'[Columna]`.
- Vega-Lite: los nombres de campo deben coincidir exactamente con las columnas que devuelve la consulta DAX asociada.
- Cambios pequeños y verificables; no reescribas archivos enteros si basta con unas líneas.
- No edites `dist/`, `node_modules/` ni archivos generados.
- Nunca incluyas credenciales, tokens ni cadenas de conexión en el código.
