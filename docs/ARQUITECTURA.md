# Arquitectura de Ariadna · patrón, bloques y agentes

**Para:** sección 2 del reporte (Diseño del sistema, 20 pts) y un apartado nuevo del SRS.
**Fecha:** 2026-11-23 · **Estado del flujo que se describe:** export `flujos/ariadna-capa1-wip-tramoC1.json` (51 nodos), más lo que se agrega en C2.

Leyenda: **[Hecho]** existe en el flujo y se probó en n8n · **[Pendiente C2]** diseñado, no construido · **[No verificado]** no se comprobó · **[Inferencia]** conclusión mía, no un dato medido.

El orden sigue tus seis preocupaciones.

---

## 1. Patrón agéntico y por qué

**Patrón usado: enrutamiento + encadenamiento de prompts, con compuertas deterministas y una compuerta humana.** Es la decisión D-01.

Vocabulario (M11 y [Anthropic, "Building effective agents"](https://www.anthropic.com/engineering/building-effective-agents)): en un *workflow* el desarrollador fija de antemano la secuencia de llamadas al modelo y a las herramientas; en un *agente* el modelo decide sus propios pasos y el uso de herramientas.

| Patrón | ¿Se usa? | Dónde |
|---|---|---|
| **Enrutamiento** (Routing) | Sí [Hecho] | `Enrutador` clasifica ruta y área; `¿Sigue en TI?` y `Acción` envían a la rama que toca |
| **Encadenamiento** (Prompt chaining) | Sí [Hecho] hasta `Completitud`; `Redactor` [Pendiente C2] | `Validador` → `Clasificador` → `Completitud` (compuerta) → `Prioridad y SLA` → `Regla de modo` → `Redactor` → `Verificar formato` (compuerta) → `Aprobación` (compuerta humana) |
| Refinamiento iterativo (Evaluator-optimizer) | Mínimo [Pendiente C2] | `Verificar formato` revisa al `Redactor` y le permite reintentar **una** vez. El evaluador es código, no otro modelo |
| Paralelización | No | Descartada (ver abajo) |
| Orquestador con trabajadores | No | Descartado (ver abajo) |

**Por qué este patrón** (cada punto con su costo):
1. **Los pasos son conocidos y ordenados.** El orden lo fijan las reglas del SRS (BR-2 a BR-5): primero datos completos, luego prioridad, luego modo de registro. Cuando la tarea se parte limpiamente en pasos fijos, el encadenamiento es el patrón indicado. *Costo:* menos flexible ante una solicitud rara.
2. **La prioridad no la decide un modelo (BR-3).** Sale de la matriz H.2 en un nodo determinista. Un patrón donde un orquestador-LLM decidiera qué hacer después pondría esa decisión al alcance del modelo. *Costo:* cada compuerta es código que hay que mantener.
3. **Menos llamadas al modelo y más pruebas posibles.** Con 20 solicitudes gratuitas por día (D-27) la cuota manda. Los nodos deterministas cuestan 0 llamadas y se prueban en Node (`pruebas_sla.js`: 66 pruebas, D-39).
4. **Varios agentes y no uno.** Separa responsabilidades (un agente, una responsabilidad) y se puede probar y reemplazar cada uno. El anexo de evidencia del SRS (P9) cita un estudio (Amri et al., 2026) donde un esquema de varios agentes obtuvo un F1 macro de ~0,63 y uno de un solo agente ~0,33. **Ojo:** ese estudio mide *detectar cuándo transferir a una persona*, no clasificar tickets; es respaldo parcial, no prueba de que Ariadna rinda mejor así. [No verificado en Ariadna: no hay una prueba de un solo agente contra varios.]

**Patrones descartados:**
- **Orquestador con trabajadores:** sirve cuando las subtareas dependen de cada entrada y no se pueden prever. Aquí siempre son las mismas. Añadiría una llamada al modelo y un punto de falla sin ganar flexibilidad útil. *Cuándo lo reconsideraría:* en la Capa 3, si cada área necesitara pasos distintos.
- **Un solo agente con herramientas:** más simple de construir, pero mezcla comprensión, política y registro en un solo prompt, y deja que el modelo decida cuándo registrar. Va en contra de BR-3 y de NFR-10.
- **Paralelización:** `Validador` y `Clasificador` leen el mismo texto y podrían correr a la vez. No se hizo porque el límite gratuito es de ~5 llamadas por minuto (D-27) y porque el `Validador` propone una categoría candidata que ayuda a elegir la pregunta. [Inferencia: ganaría latencia, que no se midió.]

**Coste de cada agente** (sección 2 de la rúbrica lo pide en latencia, créditos y puntos de falla):

| Ruta | Llamadas al modelo |
|---|---|
| Emergencia, bloqueo, entrada vacía | 0 |
| Fuera de alcance o área distinta de TI | 1 (`Enrutador`) |
| Solicitud de TI, un mensaje | 3 (`Enrutador`, `Validador`, `Clasificador`); 4 cuando se agrega `Redactor` [Pendiente C2] |
| Mensaje de continuación (D-02) | 2 |
| Peor caso por agente con fallas | hasta 6 (3 reintentos en cada una de las dos credenciales, D-27) |

Latencia por solicitud: [No medida]. Medirla en la ejecución de evidencia si hay tiempo.

---

## 2. Framework del código (aplica de forma parcial)

- **Framework:** n8n 2.47.7 Community, autoalojado en Docker (E-4). Es el motor del flujo; **no se usa LangChain ni LangGraph** (son código, módulos M13 y M14).
- **Módulo de IA:** nodo *AI Agent* de n8n con *Google Gemini Chat Model* (`Gemini principal` y `Gemini respaldo`, dos credenciales) y *Structured Output Parser* en cada agente.
- **Código dentro de n8n:** 17 de los 51 nodos son *Code* (16 activos; `Fecha de prueba` está apagado y se retira en V1). Son JavaScript de funciones puras: enmascarado y reglas de emergencia, cálculo de horas hábiles con Luxon 3.7.2, comparación de completitud, regla de modo.
- **Cómo se desarrolló:** las funciones viven en `codigo/` y se prueban con Node antes de pegarlas; un generador (`generar_flujo_c1.js`) y la importación por CLI desplegaron el flujo (D-24, D-39, D-42). Eso es herramienta de desarrollo; el entregable es el JSON exportado.

**Hallazgo que debes declarar [Inferencia]:** el proyecto se llama "agentes sin código" y el flujo lleva código. Es defendible: horas hábiles con comida y festivos, enmascarado con orden a prueba de colisiones (D-15) y comparación de campos no caben en nodos nativos de forma legible ni probable. Pero es una desviación del "sin código" puro y un evaluador puede notarla. Decláralo con su justificación y su costo (más mantenimiento, se necesita saber JavaScript para cambiarlo).

---

## 3. Los cuatro bloques

### Disparadores
| Nodo | Tipo | Estado |
|---|---|---|
| `Entrada (Chat)` | Chat Trigger, conversacional (*Using Response Nodes*) | [Hecho] |
| `Errores` | Error Trigger, en un flujo aparte | [Pendiente C2] |
| Entrada por correo | Gmail Trigger | No se construye en V1; Capa 2 y con cuenta exclusiva (E-6) |

### Herramientas (acciones sobre sistemas externos)
| Herramienta | Nodo | Estado |
|---|---|---|
| Gemini (modelo) | `Gemini principal`, `Gemini respaldo` | [Hecho] |
| Festivos de México | `Festivos Nager.Date` (HTTP, sin llave, `continueRegularOutput`) | [Hecho] |
| Correo | `Enviar paquete a TI` y `Enviar transferencia a TI` (Gmail, solo envío) | [Hecho] |
| Aprobación humana | `Aprobación` (Gmail *Send and wait*) | [Pendiente C2] |
| Respuesta al usuario | `Mensaje de emergencia`, `Mensaje de bloqueo`, `Mensaje de entrada vacía`, `Responder` (Chat) | [Hecho] |

**Los agentes no tienen herramientas conectadas.** Revisé el export: ningún agente tiene conexión `ai_tool`. Todas las acciones están en el flujo. Es la decisión de M11 de "externalizar al workflow" lo que hace efectos (enviar, registrar), y deja a los agentes solo para entender y redactar. *Costo:* los agentes tienen menos autonomía.

### Almacenes de datos (Data tables de n8n)
| Tabla | Uso | Estado |
|---|---|---|
| `empresas`, `mesas`, `catalogo_servicios`, `matriz_prioridad`, `calendarios`, `politica_escalamiento` | Configuración que se lee | [Hecho] |
| `conversaciones` | Estado de las preguntas de seguimiento: la "memoria compartida" entre mensajes y agentes (D-02) | [Hecho] |
| `registro_solicitudes` | Medición: una fila por solicitud (D-25) | [Hecho] |
| `folios`, `tickets_remedy` | Folio y ticket | [Pendiente C2] |
| `errores` | Fallas sin datos personales | [Pendiente C2] |
| `politica_autonomia_v1/v2`, `reglas_desempate` | Capa 2 y 3 | No cargadas |

### Nodos de control (deciden, validan o frenan)
| Tipo | Nodos |
|---|---|
| Seguridad de entrada | `Guardian`, `Evaluar emergencia`, `Emergencia o Bloqueo` (Switch) |
| Ramas | `¿Continuación?`, `¿Sigue en TI?`, `¿Completo?`, `Acción` (Switch) |
| Reglas de negocio | `Completitud`, `Prioridad y SLA`, `Regla de modo` |
| Humano | `Aprobación` [Pendiente C2] |
| Formato | `Verificar formato` [Pendiente C2] |
| Resiliencia | Reintentos (3 × 5 s) + modelo de respaldo, `onError` de los tres agentes hacia `Falla de modelo` (D-34) |

---

## 4. Workflow o sistema agéntico

**Respuesta honesta: es un workflow con componentes de IA, no un sistema de agentes autónomos.** Con la definición de arriba, la secuencia la fija el flujo; el modelo decide el *contenido* (ruta, área, campos, categoría, impacto, urgencia, redacción), no los *pasos* ni las herramientas.

Cómo presentarlo sin exagerar [Inferencia]: **workflow agéntico con autonomía acotada y graduada.** La autonomía es una perilla de diseño: en V1 todo registro espera aprobación humana; en V2 la política de autonomía (Capa 2) deja registrar solo ciertas categorías de baja prioridad. Eso conecta con la tabla V1 → V2 de la rúbrica (cambia una sola cosa).

Por qué no un agente autónomo: la tarea no es abierta (siempre son los mismos pasos), el registro es irreversible y el costo de errores se compone. La guía que citamos recomienda agentes solo para problemas abiertos y de pasos impredecibles.

---

## 5. Descomposición de tareas

Criterio: **modelo solo donde hace falta entender lenguaje; código donde la regla es exacta o crítica para la seguridad; persona donde la acción es irreversible.**

| # | Tarea | Quién | Por qué |
|---|---|---|---|
| 1 | Normalizar el mensaje | `Normalizar` (código) | Esquema fijo |
| 2 | Enmascarar datos personales, detectar inyección | `Guardian` (código) | BR-9: ningún modelo ve datos personales |
| 3 | Detectar emergencia | `Evaluar emergencia` (código, lista) | BR-13: no puede depender de un modelo ni esperar |
| 4 | Decidir ruta y área | `Enrutador` (IA) | Entender lenguaje |
| 5 | Extraer campos, proponer 1 pregunta | `Validador` (IA) | Entender lenguaje |
| 6 | Categoría, subcategoría, impacto, urgencia | `Clasificador` (IA) | Entender lenguaje; solo valores del catálogo |
| 7 | Decidir si falta algo y preguntar | `Completitud` (código) | BR-2: reglas de la categoría final |
| 8 | Prioridad, SLA y fecha límite | `Prioridad y SLA` (código + API) | BR-3, BR-4 |
| 9 | Modo: transferir o aprobar | `Regla de modo` (código) | BR-14(d), D-05 |
| 10 | Redactar resumen y descripción | `Redactor` (IA) [Pendiente C2] | Texto en formato fijo |
| 11 | Verificar el formato | `Verificar formato` (código) [Pendiente C2] | NFR-37 |
| 12 | Aprobar el registro | Agente de TI [Pendiente C2] | Única acción irreversible (D-03) |
| 13 | Registrar y avisar | `Registrar`, `Responder` [Pendiente C2] | Efecto |

**Crítica de la descomposición [Inferencia]:** `Validador` y `Clasificador` se solapan (leen el mismo texto y casi el mismo catálogo). Se separaron para resolver la dependencia circular del SRS v0.7 (los campos obligatorios dependen de la categoría) y por "un agente, una responsabilidad". Costo: una llamada más por mensaje. Si la cuota aprieta, es el primer candidato a fusionarse.

---

## 6. Cuántos agentes tenemos y cuántos hacen falta

**Hoy hay 3 nodos de IA desplegados** (`Enrutador`, `Validador`, `Clasificador`). **El cuarto, `Redactor`, está pendiente de C2.** No escribas "4 agentes" en el reporte hasta que exista y haya una ejecución que lo muestre.

| Pregunta | Respuesta |
|---|---|
| ¿Cuántos pide el curso? | M12 (cronograma): un orquestador y **mínimo 3 subagentes**. La rúbrica de T3.4 habla de "orquestador y subagentes" sin dar un número. |
| ¿Cuántos pide el trabajo? | Menos. Ruteo y clasificación podrían ser uno, y el `Redactor` podría ser una plantilla [Inferencia]. |
| ¿Por qué 4? | Decisión E-2: el `Redactor` se queda para cumplir el mínimo de M12 y separar responsabilidades. Es una decisión por requisito, no por necesidad técnica; dilo así. |
| ¿Cuántos faltan? | Ninguno más para el alcance actual. En la Capa 3, el enrutamiento de las otras áreas **no suma agentes**: reutiliza el `Enrutador` y el contrato `{ruta, area}`. |
| Lo que no es agente | Escalamiento, política de autonomía y aprobación son código o personas, a propósito. |

**Nota de nombre (D-57):** el nodo se llamó `Orquestador` hasta 2026-11-24 y ahora es `Enrutador`, porque clasifica y enruta; no delega ni coordina. La rúbrica y M12 hablan de "orquestador y subagentes": en el reporte explica que el `Enrutador` ocupa el rol de agente de entrada y que los subagentes se encadenan por las conexiones del flujo, no porque él los invoque. Las ejecuciones 1 a 65 muestran el nombre anterior en Executions.

---

## Qué falta para la sección 2 del reporte

- [ ] Diagrama de arquitectura (ya existe en el documento SRS v0.8, pestaña Diagramas; revisar que use los nombres canónicos).
- [ ] Lienzo completo de n8n legible (cuando V1 esté cerrado; el de 51 nodos es grande: captura por zonas y una vista general).
- [ ] Prompt de sistema del `Enrutador` (captura).
- [ ] Tabla de agentes con rol, entrada, salida, herramientas (ninguna) y modelo.
- [ ] Recorrido de una solicitud real, paso por paso (usar T-01 cuando exista).
- [ ] Punto de aprobación humana (C2).
- [ ] Una frase de análisis crítico por cada punto de arriba: por qué, qué se descartó, qué cuesta, qué límite queda.
