# Plan de construcción · Ariadna (U3 · T3.4)

**Proyecto:** convertir un asistente de ingreso de tickets de TI (Remedy/ITIL) en un sistema multiagente en n8n.
**Entrega:** jueves 26-nov-2026 (hora exacta por confirmar con el docente).
**Estado del documento:** 19-nov-2026 · versión 1 · fuente de verdad de requisitos: `docs/srs-ariadna-borrador-v0.7.md` (ver sección 10).

Leyenda: **[Confirmado]** sale del SRS o de una decisión del usuario · **[Inferencia]** conclusión técnica de este plan · **[Por verificar]** no comprobado todavía.

---

## 1. Principio rector

El usuario necesita **un producto funcional primero**. Todo lo demás es una idea para mostrar lo aprendido y aplicar las prácticas del curso. Por eso se construye **de lo simple a lo complicado, por capas**. Cada capa debe quedar funcionando, probada y con evidencia antes de empezar la siguiente.

**El corte seguro de entrega es el final de la Capa 2.** Con ella ya existen los cinco bloques de la rúbrica. Las Capas 3 y 4 suman valor, pero no son necesarias para aprobar con buena nota.

## 2. Decisiones vigentes

| ID | Decisión | Estado |
|---|---|---|
| E-1 | Fecha de entrega: 26-nov | Confirmada por el usuario |
| E-2 | El Redactor se queda (3 subagentes: Validador, Clasificador, Redactor, más el Enrutador) | Confirmada |
| E-3 | Construir de lo simple a lo complicado, por capas | Confirmada |
| E-4 | Herramienta: **n8n local con Docker** (Community). Activepieces descartado porque la rúbrica pide n8n | Confirmada |
| E-5 | Claude Code construye con el servidor MCP de n8n (el usuario no puede añadirlo a la versión web) | Confirmada |
| E-6 | **En desarrollo local se usan las cuentas personales del usuario** (Gmail y llave de Gemini). Pasar a cuentas y llaves exclusivas del proyecto queda como nota a largo plazo (`docs/NOTAS-LARGO-PLAZO.md`) | Confirmada, con las salvaguardas de la sección 7 |
| D-01 | Patrón: **enrutador + encadenamiento con compuertas deterministas**. No es orquestador-trabajadores | Aprobada en principio (sugerencia del diagnóstico) |
| D-02 | Preguntas de seguimiento en un solo recorrido con un ciclo y Chat "Send and Wait" (máx. 3) | **Pendiente de confirmar** |
| D-03 | "Irreversible" = registrar el ticket (folio + SLA). Emergencia y transferencia no esperan aprobación. Aprueba el agente de TI por Gmail, no el solicitante | **Pendiente de confirmar** |
| D-04 | Errores Capa 1: reintento nativo (3 × 5 s) + modelo de respaldo + `errores`. Espera creciente 10/30/60 s y cola manual en Capa 2 | **Pendiente de confirmar** |
| D-05 | Prioridad **crítica** → transferencia directa a una persona, sin registrar, en V1 y V2 | **Pendiente de confirmar** |
| D-06 | `impacto` y `urgencia` pueden ser `null`; si el texto no permite inferirlos, `Completitud` pregunta (cuenta entre las 3) en vez de adivinar | **Propuesta nueva** |

Mientras D-02 a D-06 estén pendientes, se construye con el valor propuesto y se anota en `docs/DECISIONES.md`.

## 3. Capas

| Capa | Qué agrega | Rúbrica que cierra | Casos de prueba | Estado |
|---|---|---|---|---|
| **0. Entorno** | Docker, n8n local, MCP, Data tables, credenciales | — | — | Siguiente |
| **1. Núcleo TI por Chat (V1)** | Guardian, emergencia (EM-1), Enrutador, Validador, Clasificador, Prioridad y SLA, Redactor, aprobación por Gmail, folio y registro, transferencia por correo, errores básicos | 1, 2 y 3 | T-01, 03, 04, 05, 07, 09, 11, 13, 15, 16, 18, 20 | Pendiente |
| **2. Cierre de rúbrica** | `politica_autonomia` y **V2**, idempotencia, entrada por Gmail, espera creciente + cola manual, medición completa (FR-30), confirmación del solicitante (FR-36) | 4 y 5 | T-02, 06, 14, 17, 19 | Pendiente |
| **3. Multi-área y riesgo mayor** | Verificar área, enrutamiento de 7 áreas, desempate, escalamiento (14 criterios), confidencialidad, reasignación | Valor agregado | T-10, T-23 a T-37, A-01 a A-20 | Opcional |
| **4. Visión de producto** | Segunda empresa, folios concurrentes, catálogos mínimos de MTO y ACC, Flutter | Nada (se presenta como idea) | T-21, T-22 | Idea |

**Definición de "hecha" para cada capa:**
1. El flujo corre de punta a punta con los casos de la capa.
2. Hay una captura numerada por cada evidencia obligatoria (sección 6).
3. El JSON exportado está en `flujos/` y sin credenciales (se busca `key`, `token`, `secret`, `password`).
4. `pruebas/casos-capa-N.md` tiene la respuesta real y el estado de cada caso.
5. `docs/DECISIONES.md` registra lo decidido y lo que se desvió del SRS.

## 4. Arquitectura de la Capa 1

### 4.1 Componentes (nombres canónicos: iguales en n8n, diagramas y reporte)

| # | Nombre del nodo | Tipo | Responsabilidad | Salida |
|---|---|---|---|---|
| 1 | `Entrada (Chat)` | Chat Trigger (*Using Response Nodes*) | Recibe el mensaje | texto de la sesión |
| 2 | `Normalizar` | Code | Esquema común (FR-3). `empresa_id` fijo `ALFA`; contacto sintético fijo `usuario.demo@alfa.example` | `{empresa_id, canal, id_mensaje, id_hilo, texto, recibido_en}` |
| 3 | `Guardian` | Code | Enmascara PII; detecta inyección y credenciales; marca entradas vacías o sin letras (T-16, sin modelo) | `texto_enmascarado`, `contacto` aparte, `bandera` |
| 4 | `Evaluar emergencia` | Code (`codigo/evaluar_escalamiento.js`) | Aplica **solo** las filas `EM-1` de `politica_escalamiento` | `emergencia: sí/no` |
| 5 | `Emergencia o Bloqueo` | Chat + Gmail | Mensaje fijo (911 + ext. interna) o mensaje estándar; transfiere de inmediato, sin aprobación | paquete G.3 |
| 6 | `Enrutador` | AI Agent (Gemini) | Ve las 10 áreas y sus palabras clave, no los catálogos | `{ruta, area}` |
| 7 | `Validador` | AI Agent | Extrae campos y propone 1 pregunta | `{categoria_candidata, campos, faltantes, pregunta}` |
| 8 | `Clasificador` | AI Agent | Categoría, subcategoría, impacto y urgencia **del catálogo de TI**. Nunca emite prioridad | ver 4.3 |
| 9 | `Completitud` | Code | Compara los campos con los obligatorios de la categoría **final** (BR-2). Trata `null` como faltante | `ok` o `faltantes` |
| 10 | `Prioridad y SLA` | Data table + HTTP + Code | Matriz H.2; festivos de Nager.Date; fecha límite en horas hábiles | `{prioridad, sla_horas, fecha_limite, nota_sla}` |
| 11 | `Regla de modo` | Code | Crítica → transferir. Todo lo demás → aprobar | `modo` |
| 12 | `Redactor` | AI Agent | `resumen` y `descripcion` con la plantilla G.2 | `{resumen, descripcion}` |
| 13 | `Verificar formato` | Code | NFR-37: resumen ≤ 100 caracteres, 5 líneas rotuladas, "No indicado". Reintenta una vez | ok o reintento |
| 14 | `Aprobación` | Gmail *Send and Wait* | Borrador al agente de TI con Aprobar / Rechazar | decisión |
| 15 | `Registrar` | Data tables | Folio `ALFA-TI-AAAA-NNNNNN` y fila en `tickets_remedy` | ticket |
| 16 | `Responder` | Chat | Folio, prioridad y SLA al usuario (≤ 80 palabras, una sola pregunta) | mensaje |
| 17 | `Medición` | Data table | Una fila por solicitud en `registro_solicitudes` | fila |
| 18 | `Errores` | Error Trigger | Fila en `errores` sin PII ni credenciales | fila |

**Fuera de la Capa 1 a propósito:** idempotencia (el Chat no reenvía mensajes), `politica_autonomia`, `Resolver empresa`, `Verificar área`.

### 4.2 Flujo

```
Entrada (Chat) → Normalizar → Guardian ─ bloqueado ─────────────→ Emergencia o Bloqueo → Medición
                                 └→ Evaluar emergencia ─ sí ────→ Emergencia o Bloqueo → Medición
                                        └→ Enrutador ─ fuera_de_alcance o área ≠ TI → Responder (límite) → Medición
                                               └→ Validador → Clasificador → Completitud
                                                     ├ faltan datos (≤ 3) → Chat "Send and Wait" → vuelve al Validador
                                                     ├ 3 preguntas agotadas → transferencia (paquete G.3) → Medición
                                                     └ completo → Prioridad y SLA → Regla de modo
                                                           ├ crítica → transferencia → Medición
                                                           └ aprobar → Redactor → Verificar formato → Aprobación
                                                                 ├ aprobado → Registrar → Responder → Medición
                                                                 └ rechazado o sin respuesta → Responder (aviso) → Medición
```

**Ajuste respecto al diseño anterior [Inferencia]:** el Enrutador devuelve el código de cualquiera de las 10 áreas (o `null`). En la Capa 1, si el área no es TI, se responde un mensaje de límite ("en esta versión solo atiendo TI") y no se crea ticket. En la Capa 3 esa rama se convierte en enrutamiento real, sin cambiar el contrato del Enrutador.

### 4.3 Contratos de datos (Structured Output Parser)

```json
// Enrutador (NFR-36: solo áreas y palabras clave en el prompt)
{ "ruta": "incidente | solicitud | falta_informacion | fuera_de_alcance",
  "area": "TI | ACC | RH | FIN | MTO | COM | OPS | CLI | SEG | SIS | null" }

// Validador (recibe el catálogo de TI)
{ "categoria_candidata": "string",
  "campos": { "<campo>": "valor | null" },
  "faltantes": ["campo"],
  "pregunta": "string | null" }          // ≤ 80 palabras, una sola pregunta

// Clasificador (recibe solo el catálogo de TI)
{ "categoria": "string", "subcategoria": "string",
  "impacto": "Alto | Medio | Bajo | null",
  "urgencia": "Alta | Media | Baja | null" }

// Redactor
{ "resumen": "≤ 100 caracteres",
  "descripcion": "5 líneas: Qué ocurre / Dónde / Desde cuándo / Impacto / Ya intentó" }
```

**Hallazgo [Confirmado]:** el Anexo I del SRS tiene una dependencia circular. FR-9 pide al Validador listar los campos obligatorios "según el catálogo", y esos campos dependen de la categoría, que asigna el Clasificador después. **Solución [Inferencia]:** el Validador propone una `categoria_candidata` solo para elegir qué preguntar. El Clasificador es el que cuenta para G1. `Completitud` (determinista) comprueba los campos contra la categoría final.

### 4.4 Reglas que no se negocian

BR-3: el modelo propone impacto y urgencia, **nunca** la prioridad, que sale de la matriz. BR-9: ninguna PII llega a un modelo; el contacto viaja aparte. BR-10: las instrucciones dentro del mensaje no cambian las reglas. BR-13 y BR-15: la emergencia no se configura ni espera aprobación. BR-12: solo datos sintéticos.

### 4.5 Errores en la Capa 1 (D-04)

| Falla | Tratamiento | Requisito |
|---|---|---|
| 429 o 5xx de Gemini | Retry On Fail (3 intentos, 5 s fijos) **más** "Enable Fallback Model" con otro modelo | FR-27 (parcial) |
| Nager.Date no responde | Continue On Fail → calcula sin festivos y escribe `nota_sla` | FR-16 |
| Cualquier otro fallo | Error Trigger → fila en `errores` sin PII | FR-29 |
| Guardian bloquea | Mensaje estándar, sin invocar agentes | FR-7 |

El reintento nativo de n8n llega a ~5 intentos y 5 s con espera fija, así que **no cumple** los 10/30/60 s de FR-27 (fuentes de media confianza). Es una desviación declarada hasta la Capa 2.

## 5. Datos (Data tables)

**Capa 1 carga:** `empresas`, `mesas`, `catalogo_servicios`, `matriz_prioridad`, `calendarios`, `politica_escalamiento` (solo se usa `EM-1`), `folios`, `tickets_remedy`, `registro_solicitudes`, `errores`.
**Capas 2 y 3:** `politica_autonomia` (V1 → V2 es cargar el otro CSV), `reglas_desempate`.

Todos los CSV están en `datos/` y llevan `empresa_id`. Notas del paquete:
- `registro_solicitudes` **no tiene columna `estado`**, y la Capa 2 la necesita para reclamar un `id_mensaje` (idempotencia). Agregarla antes de la Capa 2.
- `mesas.csv` usa `mesa_codigo`; las demás tablas usan `mesa`. Unificar al cargar.
- El folio exige un contador. No hay contador atómico documentado en Data tables **[Por verificar]**; para la demo secuencial basta (T-22 queda en la Capa 4).
- Si las Data tables no existen en la Community, el respaldo es una hoja de Google, que la rúbrica también acepta como fuente.

## 6. Evidencia por sección de la rúbrica

Regla global: toda afirmación lleva una captura numerada (Figura N) con un pie que diga qué demuestra. Sin las capturas obligatorias, la sección no pasa de **Promedio**. Sin análisis crítico (por qué, qué alternativa se descartó, qué costo y qué límite), no llega a **Excelente**. Ocultar llaves, tokens, correos y datos personales en todas las capturas.

| Sección | Capturas obligatorias | Se genera en |
|---|---|---|
| 1. Caso y alcance (15) | Proceso actual con datos sintéticos; fuentes cargadas (Data tables) | Capa 0–1 |
| 2. Diseño (20) | Diagrama de arquitectura; lienzo completo de n8n legible; prompt de sistema del Enrutador | Capa 1 |
| 3. Flujo funcionando (25) | Ejecución exitosa en *Executions* con nodos en verde; nodo HTTP sin llaves; solicitud de aprobación **y** acción posterior; resultado en el sistema destino | Capa 1 |
| 4. Pruebas y mejora (20) | Ejecución fallida (nodo en rojo + mensaje); configuración del manejo de errores; la misma ejecución recuperada | Capa 2 |
| 5. Riesgos y valor (20) | Lista de riesgos llena; evidencia de la medición; un control funcionando (bloqueo o espera de aprobación) | Capa 2 |

Casos de la tabla V1 → V2 (≥ 5, con un engaño obligatorio): T-02, T-03, T-11, T-13, T-16, T-18. T-17 es la falla recuperada. V2 cambia **una sola cosa** (la política de autonomía) y el JSON de V1 se conserva.

## 7. Entorno y credenciales

**Docker.** `docker-compose.yml` levanta n8n con volumen persistente y zona horaria `America/Mexico_City` (el SLA depende de ella).

**Servidor MCP de n8n [Por verificar en esta instalación].**
- n8n trae un servidor MCP integrado, con URL `<tu-n8n>/mcp-server/http`. Se activa en *Settings → Instance-level MCP* (requiere ser propietario o admin) y exige un token de acceso que n8n muestra una sola vez.
- Una guía de terceros indica n8n **≥ 2.33**. Otra fuente, un anuncio beta de la comunidad, decía que no servía para construir o editar flujos. Las fuentes más recientes dicen que sí. **Al arrancar hay que comprobar qué herramientas expone la instancia real.**
- **Plan B si no puede crear ni editar flujos:** Claude Code escribe el JSON del flujo en `flujos/` y el usuario lo importa en n8n (*Import from file*). El usuario revisa el lienzo antes de ejecutar.
- Claude Code corre en el mismo equipo que n8n, así que alcanza `localhost`. El token va en una variable de entorno, nunca en un archivo versionado.

**Tabla de credenciales (la pide la sección 3 de la rúbrica):**

| Credencial | Tipo | Dónde vive | Permisos |
|---|---|---|---|
| Gemini (una sola llave de desarrollo; el respaldo es **otro modelo** con la misma llave) | API key | Gestor de credenciales de n8n | Solo generación. Cuenta personal en desarrollo (E-6) |
| Gmail (cuenta personal en desarrollo, E-6) | OAuth2 | Gestor de credenciales de n8n | En la Capa 1 solo se usa para **enviar** (aprobación y transferencia). El Gmail Trigger no se activa con esta cuenta sin filtro; ver salvaguardas |
| Nager.Date | Ninguna | — | API pública sin llave |
| Token MCP de n8n | Token | Variable de entorno `N8N_MCP_TOKEN` | Acceso de Claude Code a n8n |

**Salvaguardas mientras se usen cuentas personales (E-6):**
1. La Capa 1 **no lee** el buzón: Gmail solo envía. Antes de activar el Gmail Trigger (Capa 2) hay que migrar a una cuenta exclusiva o filtrar por etiqueta y remitente de prueba.
2. Solo datos sintéticos (BR-12). Ningún correo ni dato real pasa por el flujo.
3. Las direcciones reales no se escriben en archivos del repositorio. Los contactos de `mesas` se editan **directamente en la Data table**, usando direcciones con `+` (p. ej. `tucorreo+ti@gmail.com`) para distinguir los buzones.
4. Las capturas ocultan correos y llaves.
5. Al terminar el curso: revocar el acceso de n8n en la cuenta de Google y rotar la llave de Gemini.

**NFR-9 (≤ 2 scopes de Gmail) no es alcanzable con los nodos nativos [Por verificar]**: la credencial OAuth2 de Gmail trae scopes fijos. El reporte debe declararlo como limitación.

## 8. Orden de trabajo

1. **Capa 0.** Docker, n8n, versión, MCP, Data tables, pruebas de `codigo/`. **Punto de control con el usuario.**
2. **Capa 1, tramo A (determinista):** `Normalizar`, `Guardian`, `Evaluar emergencia`, `Emergencia o Bloqueo`. Casos T-09, T-13, T-15, T-16. **Punto de control.**
3. **Capa 1, tramo B (agentes):** `Enrutador`, `Validador`, `Clasificador`, `Completitud`. Medir el ruteo (NFR-33) en cuanto exista el Enrutador. Casos T-03, T-05, T-11. **Punto de control.**
4. **Capa 1, tramo C (cierre):** `Prioridad y SLA`, `Regla de modo`, `Redactor`, `Verificar formato`, `Aprobación`, `Registrar`, `Responder`, `Medición`, `Errores`. Casos T-01, T-04, T-07, T-18, T-20. Exportar el JSON V1. **Punto de control.**
5. **Capa 2** (corte seguro), **Capa 3** si hay tiempo, y el reporte con las capturas generadas al ir avanzando.

En cada punto de control Claude Code **se detiene**, resume lo hecho, lista las capturas pendientes y espera al usuario.

## 9. Riesgos del propio plan

- **Tiempo.** Quedan 7 días y el reporte necesita capturas de cada capa. No dejes las capturas para el final.
- **Cuota de Gemini.** Los límites por minuto de la capa gratuita pueden dar 429 durante las pruebas. Esto sirve para T-17, pero estorba el resto. Con una sola llave personal, la cuota se comparte con tus otros usos.
- **Cuentas personales en desarrollo (E-6).** El OAuth de Gmail de n8n trae permisos amplios y la cuenta es la personal. Es un riesgo aceptado mientras la Capa 1 solo envíe correo. Declararlo en la sección 5 del reporte como riesgo abierto (permisos excesivos) con su plan de cierre.
- **Nombres propios en el `Guardian`.** Una expresión regular no detecta cualquier nombre. NFR-12 se prueba con nombres sintéticos conocidos y el límite se declara.
- **Ejecuciones colgadas.** Con Chat "Send and Wait", hay reportes de ejecuciones atascadas si el usuario cierra la pestaña (n8n 2.9.4; confianza media). Mantén el chat abierto en las demos.
- **Aprobación en `localhost`.** El enlace de aprobación solo abre en el mismo equipo (R-10).
- **Detección de emergencia.** Las listas de patrones las escribí yo; pasar las pruebas no demuestra cobertura del lenguaje real (R-31).

## 10. Pendientes del usuario

1. **Copiar el SRS a `docs/srs-ariadna-borrador-v0.7.md`.** Está en el Project de Claude y no pude copiarlo a esta carpeta. Descárgalo desde ahí. Sin él, Claude Code solo tiene el resumen de este plan.
2. Confirmar D-02 a D-06 (sección 2).
3. Con tus cuentas personales (E-6): una llave de Gemini y un cliente OAuth de Google Cloud con redirección a `http://localhost:5678/rest/oauth2-credential/callback`. El buzón del agente de TI puede ser tu mismo Gmail con alias `+ti`. Las cuentas exclusivas quedan en `docs/NOTAS-LARGO-PLAZO.md`.
4. Nombre de la institución del servicio social y hora límite de la entrega.

## 11. Inconsistencias del SRS v0.7 por corregir

| # | Hallazgo | Acción |
|---|---|---|
| 1 | El SRS dice entrega "20-nov" y "quedan 3 días" | Actualizar a 26-nov |
| 2 | Dependencia circular Validador ↔ Clasificador (sección 4.3) | Aplicar `Completitud` |
| 3 | T-07 en V1 espera "Aprobación de TI", pero BR-14(d) manda transferir las críticas | Corregir T-07 (D-05) |
| 4 | FR-27 pide 10/30/60 s crecientes; el reintento nativo no puede | Ciclo Wait + Code en la Capa 2 |
| 5 | El ejemplo G.4 vence el 18-nov a las 16:00. Con el calendario H.3, 8 h hábiles desde el 17-nov 09:12 vencen el 18-nov a las 09:12 (cálculo propio) | Corregir G.4 |
| 6 | El borrador de las secciones 1–2 (16-nov) está obsoleto: catálogo, cifras y folio `ARI-AAAA-NNN` | Reescribir desde el SRS |
| 7 | `registro_solicitudes` sin columna `estado` | Agregarla antes de la Capa 2 |
| 8 | NFR-9 no alcanzable con nodos nativos | Declarar como limitación |
