# Guía paso a paso: tu primera report app

> Power BI Desktop for Apps está en **preview** (dic-2026): los menús pueden cambiar. Fuente: [Microsoft Learn: Power BI Desktop for Apps](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-for-apps/overview).

## Paso 0. Comprobar lo que ya tienes

- [x] Power BI Desktop (2.161) y Power BI Desktop for Apps instalados.
- [x] VS Code, Git, Node.js y GitHub CLI instalados; sesión de GitHub iniciada.
- [ ] Activar la preview en Power BI Desktop: **Archivo → Opciones y configuración → Opciones → Características en versión preliminar → "Power BI Desktop for Apps"**. Reinicia Power BI Desktop.

## Paso 1. Tener un modelo semántico **publicado**

La app **no** trabaja con modelos locales: el modelo tiene que estar en el servicio de Power BI y necesitas permiso **Build** sobre él.

1. Abre o crea un informe en Power BI Desktop (puedes usar un ejemplo de Microsoft, p. ej. *Sales & Returns*).
2. Guárdalo como **proyecto PBIP** en `modelos/` (**Archivo → Guardar como → Proyecto de Power BI (.pbip)**). Así el modelo queda como texto (TMDL) y Git puede versionarlo.
3. Publícalo en un workspace: **Inicio → Publicar**.

¿Por qué PBIP y no `.pbix`? El `.pbix` es un binario: Git no puede ver qué cambió. El PBIP guarda tablas, medidas y relaciones en archivos de texto que GitHub Copilot también puede leer.

## Paso 2. Crear la app

Dos caminos:

- **Desde el informe**: en el informe abierto, **Inicio → New report app**. Si el modelo es Import/DirectQuery te ofrecerá *Publish and open*.
- **Desde cero**: abre **Power BI Desktop for Apps → New → Report app** y, en el chat, **Get data** para elegir el modelo publicado.

Antes del primer mensaje, en el desplegable junto al nombre de la app:

- **App name**: un nombre corto, sin espacios (p. ej. `ventas-app`).
- **Location**: `C:\Users\Admin\Apps Fabric-PowerBI\apps\` → así el proyecto queda dentro de este repositorio.
- No uses carpetas de OneDrive (no está soportado).

Inicia sesión con tu cuenta de GitHub cuando lo pida (la app usa GitHub Copilot para generar el código).

## Paso 3. Describir la app en el chat

Ejemplo de primer prompt:

> Crea una app de ventas con: 4 tarjetas KPI (ventas, margen, unidades, nº de clientes), un gráfico de líneas de ventas por mes, un gráfico de barras por categoría y un filtro por región. Estilo limpio, colores corporativos azul y gris.

Después refina con mensajes pequeños, uno por cambio. Usa **Edit mode** para ajustes visuales sin gastar peticiones del chat.

## Paso 4. Abrir el proyecto en VS Code

En la barra de la vista previa, pulsa el icono de **VS Code**. Verás, entre otros:

- `AGENTS.md`: instrucciones para el agente de IA.
- `.mcp.json`: registra el servidor MCP de Rayfin.
- `.agents/skills/`: habilidades del agente (DAX, visuales, Rayfin…).
- `src/queries/`: por cada visual, una consulta `.dax` y una especificación Vega-Lite `.json`.
- `rayfin/rayfin.yml`: configuración del backend (auth, hosting, conectores).

## Paso 5. Guardar en GitHub

Power BI Desktop for Apps crea **su propio repositorio Git** dentro de la carpeta de la app (cada cambio del agente es un commit). Como esa carpeta está dentro de este repositorio, hay que decidir cómo encajarlos antes del primer `git add apps/...` (si no, Git lo sube como un submódulo vacío). Revísalo antes de hacer push.

Para el resto del repositorio, desde VS Code (pestaña *Source Control*) o terminal:

```powershell
git add .
git commit -m "Describe el cambio"
git push
```

## Paso 6. Publicar la app (opcional)

**Publish** (o **Publish as**) en la vista previa → elige el workspace. Necesita un workspace con **capacidad Fabric** (los workspaces Pro están anunciados como *próximamente*). Los usuarios necesitan permiso sobre la app y permiso **Read** sobre el modelo.

## Cómo verificar que todo va bien

- La app se ve en la vista previa y los números coinciden con el informe original.
- `git log` muestra tus commits y `git status` está limpio tras el push.
- En GitHub ves los archivos de `docs/`, `modelos/` y `apps/`.
