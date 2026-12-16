# Exprimir GitHub Copilot Free

Copilot Free tiene un **límite mensual** de completados de código y de mensajes de chat (consulta tu uso en GitHub → Settings → Copilot). Ideas para que rinda:

## Ahorra peticiones

1. **Un prompt bien hecho vale por cinco vagos.** Di qué, dónde y con qué datos: *"En `src/queries/ventas-mes.dax`, añade una columna con el margen % usando la medida [Margen]"*.
2. **Usa Edit mode de Power BI Desktop for Apps** para cambios visuales (colores, tamaños, posiciones): no gasta chat.
3. **Autocompletado > chat** para cambios pequeños: escribe un comentario en el código y deja que Copilot sugiera.
4. **No pidas lo que puedes hacer en 30 segundos** (renombrar, mover un archivo).

## Dale contexto (para que no invente)

- El archivo [`.github/copilot-instructions.md`](../.github/copilot-instructions.md) se envía automáticamente en cada chat de VS Code: ahí están las reglas del proyecto.
- Abre en el editor los archivos relevantes (o usa `#file` en el chat) antes de preguntar.
- Para DAX, ten abierto el modelo en TMDL (`modelos/*.SemanticModel/definition/`): así Copilot ve los nombres reales de tablas y columnas.

## Revisa siempre

Copilot inventa nombres de columnas y medidas. Antes de aceptar un cambio:

- ¿Existen esas tablas/columnas en el modelo?
- ¿El número coincide con el informe original de Power BI?
- ¿El commit contiene solo lo que querías cambiar? (mira el diff en *Source Control*).
