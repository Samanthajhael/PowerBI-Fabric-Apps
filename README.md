# PowerBI-Fabric-Apps

Proyectos con la nueva funcionalidad de Power BI: **Power BI Desktop for Apps** (preview) y **Fabric Apps** (GA desde Ignite, nov-2026), editados en **Visual Studio Code** con **GitHub Copilot Free** y guardados en este repositorio.

## ¿Qué es cada cosa?

| Pieza | Qué hace | Estado (dic-2026) |
|---|---|---|
| **Power BI Desktop for Apps** | Crea una *report app* (web) a partir de un modelo semántico publicado, describiéndola en un chat con GitHub Copilot | Preview |
| **Fabric Apps / Rayfin** | Backend gestionado (auth, hosting, conectores) y SDK/CLI en TypeScript donde se publica la app | GA |
| **VS Code + GitHub Copilot** | Editar el código de la app (DAX, especificaciones Vega-Lite, TypeScript) y hacer commits/push | — |

Informe vs. App: un **informe** sirve para leer y analizar; una **App** da una experiencia web a medida (y, en Fabric Apps, procesos y captura de datos).

## Estructura del repositorio

```
.
├── apps/                    ← proyectos creados con Power BI Desktop for Apps (uno por carpeta)
├── modelos/                 ← modelos semánticos guardados como proyecto PBIP (texto, versionable)
├── docs/
│   ├── 01-guia-paso-a-paso.md   ← empieza aquí
│   ├── 02-copilot-free.md       ← cómo exprimir GitHub Copilot Free
│   ├── 03-plan-90-dias.md       ← plan de analista a arquitecta de datos
│   └── adr/                     ← decisiones de arquitectura (una por archivo)
├── .github/copilot-instructions.md  ← contexto que Copilot lee en cada chat
└── .vscode/                 ← extensiones y ajustes recomendados
```

## Proyectos

| App | Modelo | Repositorio | Estado |
|---|---|---|---|
| **ventas-video-app**: Ventas · Resumen ejecutivo (KPI, evolución mensual, categorías, top 10, filtros fecha/región) | Ventas-video | [Power_bi_for_app_Proyect](https://github.com/Samanthajhael/Power_bi_for_app_Proyect) (privado) | Vista previa local ✔ · Números validados ✔ · Sin publicar |

## Empezar

1. Lee [docs/01-guia-paso-a-paso.md](docs/01-guia-paso-a-paso.md).
2. Abre esta carpeta en VS Code: `code .`
3. Acepta las extensiones recomendadas cuando VS Code lo pregunte.

## Requisitos

- Windows 11 y Power BI Desktop de noviembre 2026 o posterior.
- Cuenta de Power BI con acceso a un tenant de Fabric.
- Cuenta de GitHub con GitHub Copilot.
- Para **publicar** la app: un workspace con capacidad Fabric (o una prueba/trial de Fabric).
