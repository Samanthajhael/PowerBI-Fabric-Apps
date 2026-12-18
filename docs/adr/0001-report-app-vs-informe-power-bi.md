# ADR-0001: Report app con Power BI Desktop for Apps en lugar de un informe de Power BI

- **Fecha:** 2026-12-18
- **Estado:** Propuesta (borrador: revisa y completa los puntos marcados con ✏️)
- **Autora:** Samanthajhael
- **App:** [ventas-video-app](https://github.com/Samanthajhael/Power_bi_for_app_Proyect) · modelo semántico **Ventas-video** (My Workspace)

## Contexto

Necesitamos un **resumen ejecutivo de ventas** sobre el modelo semántico *Ventas-video*: ventas totales, unidades, clientes, % de cumplimiento de meta, evolución mensual, ventas por categoría y top 10 de productos, con filtros por fecha y región.

Restricciones:
- El modelo ya existe y está publicado en el servicio de Power BI; no queremos duplicarlo ni modificarlo.
- Herramientas disponibles: **Power BI Desktop for Apps** (preview), GitHub Copilot **Free**, VS Code y GitHub.
- El código tiene que quedar versionado en Git.
- ✏️ ¿Quién lo va a usar? (rol, número de personas, si lo ven en móvil o en PC)
- ✏️ ¿Qué decisión toman con estos datos y cada cuánto?

## Decisión

Construir el resumen como una **report app de Fabric** generada con **Power BI Desktop for Apps**: el agente (GitHub Copilot) creó a partir de un prompt una app web (React + Vega-Lite) que consulta el modelo *Ventas-video* en vivo con DAX mediante un conector Rayfin. El proyecto se guarda en Git y se publicará como **Fabric App**.

Por ahora es un **piloto de aprendizaje**: sirve para evaluar la herramienta antes de usarla en un caso real.

## Alternativas consideradas

| Alternativa | Ventajas | Por qué no (en este caso) |
|---|---|---|
| **A. Informe clásico de Power BI** (PBIP/.pbix) | Lo conoce todo el equipo; GA; se publica en workspaces Pro; no hay código que mantener | Diseño limitado a los visuales de Power BI; un `.pbix` no se versiona bien. ✏️ *Sé honesta: para un resumen de solo lectura como este, un informe probablemente bastaba. ¿Qué gana tu usuario con la app?* |
| **B. Power BI app de workspace** (la "app" clásica del servicio) | Distribuye varios informes juntos con permisos | Es solo un empaquetado de informes; no cambia la experiencia ni añade lógica |
| **C. Web propia + Power BI Embedded** | Control total | Más desarrollo, licencias de Embedded y backend propio; demasiado para este caso |
| **D. Report app con Power BI Desktop for Apps** ✅ | Diseño a medida; código versionado (DAX, Vega-Lite, TypeScript); generada con IA en ~12 min; backend gestionado por Fabric Apps (auth, hosting, conectores) | Ver consecuencias |

## Consecuencias

**Lo que ganamos**
- App generada en ~12 minutos con un solo prompt, usando **solo campos reales del modelo**: el agente no inventó la medida de margen, que no existe en el modelo.
- Cada visual es una consulta `.dax` + un gráfico `.json` legibles, revisables en un diff y versionados en GitHub.
- Los visuales se filtran entre sí y la interfaz está en español.

**El coste o riesgo que aceptamos**
- **Preview:** Power BI Desktop for Apps puede cambiar o tener fallos; no conviene usarlo todavía para algo crítico.
- **Publicar requiere un workspace con capacidad Fabric** (Pro está anunciado como "próximamente"). *My Workspace* no sirve → hay que usar un workspace Fabric o una prueba de Fabric (consume **CU**).
- **Hay código que mantener** (React/TypeScript, 118 archivos). Quien la mantenga necesita saber algo de desarrollo web o depender del agente.
- **Lógica fuera del modelo:** *Unidades* se calcula en la consulta (`SUM('fact_ventas'[cantidad])`) porque el modelo no tiene esa medida. Si otro informe la calcula distinto, los números pueden no coincidir → crear la medida `[Unidades]` en el modelo.
- **Permisos dobles:** los usuarios necesitan permiso sobre la app **y** permiso Read sobre el modelo.
- **Historial Git:** al publicar, la herramienta junta los commits; sincronizar con GitHub requiere cuidado.
- ✏️ Coste de licencias: ¿quién tiene licencia de GitHub Copilot para seguir editándola?

## Cómo verificaremos que fue buena

| Señal | Objetivo | Resultado |
|---|---|---|
| Los números coinciden con el informe original | 100 % | ✅ Validado el 18-dic-2026 (ventas $329,717,964 · 50 clientes · Ciclismo ≈ $114.6M) |
| Tiempo de carga de la app publicada | ✏️ < 5 s | Pendiente de publicar |
| Consumo de CU en *Capacity Metrics* | ✏️ | Pendiente de publicar |
| Opinión de los usuarios: ¿la prefieren al informe? | ✏️ | Pendiente |

## Cuándo SÍ elegiría una Fabric App (regla para el futuro)

- La experiencia necesita un diseño o flujo que un informe no permite.
- Hay que **capturar datos o ejecutar un proceso** (formularios, aprobaciones, write-back): ahí un informe no llega.
- El equipo puede mantener código y tiene capacidad Fabric.

Si solo hay que **leer y analizar**, empezar por un informe de Power BI.

---

### Pregunta de jefe para practicar

> *"Si un informe de Power BI ya hacía esto, ¿por qué vamos a mantener 118 archivos de código?"*

✏️ Tu respuesta (2-3 frases):
