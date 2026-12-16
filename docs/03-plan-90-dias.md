# Plan de 90 días: de analista a arquitecta de soluciones de datos

**Del 17-dic-2026 al 16-mar-2027** · unas **6 h por semana** (ajústalo a tu ritmo: si un mes se alarga, mueve las fechas, no te saltes el entregable).

Marca las casillas en GitHub a medida que avances: así el propio repositorio es tu registro de progreso.

## La idea en una frase

Cada mes construyes **una pieza real** de una misma solución (de la app a la plataforma y después al gobierno), la documentas como lo haría una arquitecta y la **enseñas a tu jefe**.

```
Mes 1: Modelo + App        Mes 2: Plataforma Fabric       Mes 3: Gobierno, coste e IA
PBIP ─► Report app   ─►    Lakehouse Bronze→Silver→Gold ─► Seguridad, CU, agentes
                           ─► Direct Lake ─► la misma app    ─► Presentación final + DP-600
```

| Mes | Objetivo | Entregable para tu jefe | Certificación |
|---|---|---|---|
| 1 | Modelado sólido y tu primera Fabric App | App funcionando + modelo PBIP + 1 ADR | Empezar la ruta DP-600 en Microsoft Learn |
| 2 | Plataforma de datos de extremo a extremo | Arquitectura medallón con diagrama y 2 ADR | Examen de práctica DP-600 (> 70 %) |
| 3 | Gobierno, seguridad, coste e IA | Presentación de 10 min "Arquitectura de mi solución" | Presentarte al DP-600 |

> Comprueba que DP-600 (Fabric Analytics Engineer) sigue vigente en Microsoft Learn antes de reservar el examen. La evaluación de práctica de Microsoft Learn es gratuita.

---

## Mes 1 (17-dic → 15-ene): Modelo y primera Fabric App

**Por qué primero:** una arquitecta sin un buen modelo semántico diseña sobre arena. Y la app te da algo visible en pocas semanas.

### Semana 1 · Preparar el terreno
- [ ] Seguir [01-guia-paso-a-paso.md](01-guia-paso-a-paso.md) hasta el Paso 1 (preview activada, modelo publicado).
- [ ] Guardar el modelo como PBIP en `modelos/` y hacer commit.
- [ ] Leer en Microsoft Learn: *Understand star schema* (Power BI).

### Semana 2 · Modelo estrella
- [ ] Revisar tu modelo: ¿hay una tabla de hechos y dimensiones? ¿Relaciones 1:* con una sola dirección?
- [ ] Crear una tabla de fechas marcada como tal y 5 medidas base (ventas, margen, margen %, unidades, clientes).
- [ ] Añadir **descripciones** a tablas y medidas (Copilot y los agentes las usan).

### Semana 3 · La app
- [ ] Crear la report app en `apps/` (Pasos 2-4 de la guía).
- [ ] Abrirla en VS Code y entender un visual: su `.dax` y su `.json` de Vega-Lite.
- [ ] Cambiar un visual a mano con ayuda de Copilot y comprobar que el número cuadra con el informe.

### Semana 4 · Documentar como arquitecta
- [ ] Escribir tu primer ADR en `docs/adr/` con la [plantilla](adr/0000-plantilla.md): *"¿Por qué una Fabric App y no un informe de Power BI?"*.
- [ ] Mostrar la app y el ADR a tu jefe (15 min).

**Pregunta de jefe que debes saber responder:** *"Si mañana cambia el nombre de una columna en el origen, ¿qué se rompe en tu app y cómo te enterarías?"*

---

## Mes 2 (16-ene → 15-feb): Plataforma de extremo a extremo

**Por qué ahora:** ya sabes qué necesita el modelo; ahora diseñas de dónde vienen los datos.

> **Truco de coste:** activa la **prueba gratuita de Fabric** al empezar este mes (dura unos 60 días; compruébalo). Así te cubre los meses 2 y 3 y podrás publicar tu app.

### Semana 5 · Lakehouse y Bronze
- [ ] Activar la prueba de Fabric y crear un workspace de aprendizaje.
- [ ] Conectar el workspace a GitHub con **Git integration** (carpeta `fabric/` de este repo).
- [ ] Cargar datos crudos (CSV o una fuente pública) en un Lakehouse con un pipeline: capa **Bronze**.

### Semana 6 · Silver con un notebook
- [ ] Escribir un notebook PySpark Bronze → **Silver**: tipos, duplicados, nulos, fecha de carga.
- [ ] Usar GitHub Copilot para el código y apuntar en el notebook **qué propuso mal** (es parte del aprendizaje).

### Semana 7 · Gold y Direct Lake
- [ ] Crear las tablas **Gold** en estrella y un modelo semántico **Direct Lake** sobre ellas.
- [ ] Apuntar la app del mes 1 a este nuevo modelo y **publicarla**.
- [ ] Ejecutar `OPTIMIZE` en las tablas Gold y anotar si cambia el rendimiento.

### Semana 8 · Diagrama y decisiones
- [ ] Dibujar el diagrama de arquitectura (fuente → Bronze → Silver → Gold → modelo → app).
- [ ] Escribir 2 ADR: *Lakehouse vs Warehouse* y *Direct Lake vs Import*.
- [ ] Hacer el examen de práctica DP-600 y apuntar tus áreas flojas.

**Pregunta de jefe:** *"¿Por qué Lakehouse y no Warehouse? ¿Qué pasaría con este diseño si los datos fueran 100 veces más grandes?"*

---

## Mes 3 (16-feb → 16-mar): Gobierno, coste, IA y comunicación

**Por qué al final:** es lo que de verdad separa a una arquitecta de una desarrolladora: seguridad, dinero, riesgo y saber explicarlo.

### Semana 9 · Seguridad
- [ ] Aplicar **RLS** (seguridad por filas) al modelo y probarlo con *Ver como rol*.
- [ ] Definir roles de workspace (quién es Admin, Member, Contributor, Viewer) y justificarlo en un ADR.
- [ ] Revisar quién necesita permiso sobre la app y quién sobre el modelo.

### Semana 10 · Coste y rendimiento
- [ ] Instalar la app **Fabric Capacity Metrics** y localizar qué item consumió más CU.
- [ ] Estimar: ¿qué SKU (F2, F4, F8…) necesitaría tu solución en producción y por qué?

### Semana 11 · IA y capa semántica
- [ ] Preparar el modelo para IA: nombres claros, descripciones, sinónimos.
- [ ] Probar un agente de datos o Fabric IQ sobre tu modelo y anotar dónde falla y por qué.
- [ ] Configurar un servidor MCP (p. ej. Microsoft Learn o Fabric) en VS Code y usarlo con Copilot.

### Semana 12-13 · Presentación final y examen
- [ ] Preparar 10 minutos: problema de negocio → arquitectura → decisiones (ADR) → coste → riesgos → siguientes pasos.
- [ ] Presentarlo a tu jefe y pedir feedback concreto: *"¿Qué tendría que demostrar para asumir el diseño de un proyecto real?"*
- [ ] Presentarte al **DP-600**.

**Pregunta de jefe:** *"¿Cuánto costaría esto al mes en producción y qué harías si nos pasamos de capacidad?"*

---

## Al terminar tendrás

- Una solución completa en GitHub: datos → Lakehouse → modelo → app publicada.
- 5-6 ADR que demuestran **cómo decides**, no solo qué sabes hacer.
- Un diagrama de arquitectura y una presentación ya probada con tu jefe.
- Una certificación (o la fecha del examen reservada).

## Siguiente paso después de los 90 días

Un segundo cloud a nivel de conceptos (BigQuery o Databricks) y gobierno a escala (Purview, contratos de datos). Ahí es donde se pasa de "arquitecta de una solución" a "arquitecta de la organización".
