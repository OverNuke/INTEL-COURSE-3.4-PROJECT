# Tareas: Ariadna Capa 1 · tramo C2 (cerrar V1)

Cambio: `capa1-tramo-c2`. Fuentes: `brief.md`, `proposal.md`, `design.md` y `specs/*/spec.md` de esta carpeta.

## Leyenda
- `[ ]` pendiente · `[x]` hecha.
- **[USUARIO]** = el usuario debe actuar (clic, captura, permiso). El agente se detiene y espera.
- **[DECISIÓN]** = compuerta de decisión del usuario. Se propone el valor por defecto del diseño; no se avanza hasta que el usuario lo confirme o lo cambie.
- **[NV]** = no verificado: se comprueba en la instancia real antes de darlo por bueno.
- **[STOP]** = punto de control: resumir, listar capturas pendientes y esperar.
- **[TDD]** = Strict TDD: primero la prueba en Node (debe fallar), luego la función en `codigo/` (debe pasar), luego refactor.
- Reglas transversales: no imprimir ni guardar llaves, tokens ni el correo real del usuario. Preguntar antes de cualquier acción destructiva, de cambiar un prompt de agente o de provocar una falla. Pausas de al menos 60 s entre mensajes con modelo. Ante un 429, detenerse y seguir al día siguiente. Cada caso anota modelo usado y n.º de ejecución. No marcar OK sin evidencia de ejecución y fila de tabla.

## Compuertas de decisión (preguntas abiertas del diseño)
Preguntar de una en una, antes de la fase donde se necesitan (se indica en cada fase). Valor por defecto entre paréntesis.

| Id | Pregunta | Por defecto | Se necesita en |
|---|---|---|---|
| G-1 | `politica_aplicada` | `capa1-regla-de-modo` | Fase 1 (`filaTicket`) |
| G-2 | Columna que marca "expirado" | `estado='expirado'` (D-09) y `decision_aprobacion='expirado'` | Fase 1 (`mensajeDecision`) |
| G-3 | `registrado_en` en rechazo o expiración | Hora de la decisión (la "fecha" del rechazo, BR-11) | Fase 1 (`mensajeDecision`) |
| G-4 | `id_mensaje` en `errores` | Vacío y mensaje con prefijo `[ejecución N]` (alternativa: `Normalizar` usa `$execution.id`, toca C1) | Fase 1 (`filaDeError`) |
| G-5 | Conversación abierta durante las 24 h | Se acepta (demo secuencial); alternativa: cerrarla antes de `Aprobación` | Fase 4 |
| G-6 | Prompt del `Redactor` | El usuario lo revisa antes de desplegar (regla del brief) | Fase 4, antes de importar |
| G-7 | FR-23 (concurrencia) y `config.yaml` (v0.7 manda) | Se anotan en DECISIONES; T-22 queda fuera | Fase 9 |
| G-8 | `nota_sla` en el mensaje al usuario | No: texto de §2.3 literal; `nota_sla` va en ticket y correo | Fase 1 (`mensajeDecision`) |
| G-9 | Valor de `estado` del ticket y de `reasignaciones` | `estado='Nuevo'` (G.1) y `reasignaciones=0` (este último sin origen en las fuentes: confirmar) | Fase 1 (`filaTicket`) |
| G-10 | Valores de `decision_aprobacion` y `motivo_rechazo_o_transferencia` | `aprobado/rechazado/expirado`; motivos `''`, `rechazado por el agente`, `sin respuesta en plazo` | Fase 1 (`mensajeDecision`) |
| G-11 | ¿Se corre una vez más con el modelo techo al final? (D-33) | Lo decide el usuario; no se corre sin que lo pida | Fase 14 |

---

## Fase 0 · Pre-flight (sin tocar el flujo)
- [x] 0.1 Leer `CLAUDE.md`, `docs/ENTORNO.md`, TODAS las filas de `docs/DECISIONES.md` (en especial D-02, D-13, D-24, D-25, D-26, D-33 a D-47), `pruebas/casos-capa-1.md` y `docs/srs-v0.8-extracto.md`. El v0.8 es la línea base: donde el extracto difiera del v0.7, manda el extracto.
- [x] 0.2 Leer del v0.7: anexo G.1 y G.2 (formato de ticket y redacción), BR-6, BR-9, BR-11, NFR-37.
- [x] 0.3 Agregar a `CLAUDE.md` la regla de autoridad "v0.8 (extracto) sobre v0.7". Revisar `AGENTS.md`: si es copia de `CLAUDE.md`, aplicar lo mismo; si no, avisar. Anotar `openspec/config.yaml` (hoy dice v0.7 manda) como contradicción; ver G-7.
- [x] 0.4 Comprobar que el MCP de n8n responde (`get_instance_context` o equivalente). Si no responde: avisar y **detenerse**.
- [x] 0.5 Verificar versión de n8n (`docker compose exec n8n n8n --version`; el diseño asume 2.47.7) y registrar la versión real.
- [x] 0.6 Exportar el estado actual del flujo (método D-19) y compararlo con `flujos/ariadna-capa1-wip-tramoC1.json`. Si difieren: guardar el actual como ese archivo (sin credenciales) y avisar al usuario.
- [x] 0.7 Respaldo crudo del export fuera del repo (`%USERPROFILE%\ariadna-respaldos\`, como D-43). Anotar la ruta en el reporte sin pegar contenido.
- [ ] 0.8 Escribir el resumen de 10 líneas: qué se construye y qué NO (V2, `politica_autonomia`, idempotencia, Gmail Trigger, cola manual, espera creciente, tabla `mensajes`, Reasignar, T-22, T-17, responder ante error no controlado). **[USUARIO]** confirma el resumen; luego se construye.
- [x] 0.9 Registrar la cuota: contador de llamadas a Gemini = 0 (presupuesto 16–20; techo 20/día por modelo y proyecto, 5/min). Plan en 2 días.

## Fase 1 · Funciones puras de Node (Strict TDD)
Para cada función: **(a)** escribir la prueba en Node y verla fallar, **(b)** implementar en `codigo/`, **(c)** verla pasar, **(d)** refactor. Patrón D-24/D-39: el mismo archivo se pega byte a byte en el nodo Code; cada nodo elige su papel por `$prevNode.name`. Antes de cada bloque, resolver la compuerta indicada.

### 1A · `codigo/pruebas_aprobacion_registro.js` + `codigo/nodo_aprobacion_registro.js`
- [x] 1.1 [TDD] `verificarFormato(salida, intento)`. Pruebas: válido; resumen de 101 caracteres; sin `[Cat]`; 4 y 6 líneas; rótulo mal escrito o fuera de orden; línea vacía (debe decir "No indicado"); intento 1 inválido → `{valido:false, motivos}`; intento 2 inválido → usar plantilla. (spec `verificacion-formato`)
- [x] 1.2 [TDD] `plantillaBorrador(ctx)`: siempre pasa `verificarFormato`; faltantes con "No indicado"; marca `origen:'plantilla'`.
- [x] 1.3 [TDD] `armarEntradaRedactor(base, motivos?)`: la entrada NO contiene contacto (correo sintético ni teléfono), solo texto enmascarado y campos extraídos (BR-9); incluye `motivos` en el reintento; el texto del usuario no puede alterar prioridad ni formato (BR-3, BR-10).
- [x] 1.4 **[DECISIÓN G-8]** Confirmar que `nota_sla` va en ticket y correo, no en el mensaje al usuario.
- [x] 1.5 [TDD] `armarCorreo(ctx)`: asunto "[Ariadna] Aprobar ticket {EMPRESA}-{MESA} · Prioridad {prioridad} · vence {fecha_limite}"; cuerpo con resumen, categoría/subcategoría, impacto, urgencia, SLA, descripción, hilo y `recibido_en`; `nota_sla` presente y ausente (formato de la línea SLA con nota vacía: decidir y anotar); sin contacto; línea "Borrador por plantilla: el Redactor no cumplió G.2" solo si `origen='plantilla'`; variante `html` con `<br>` disponible.
- [x] 1.6 [TDD] `interpretarDecision(json)`: `{data:{approved:true}}` y `{approved:true}` → aprobado; `false` → rechazado; `{}`, `undefined` y cualquier otra forma → expirado.
- [x] 1.7 [TDD] `calcularFolio(filaFolios, ahora, empresa, mesa)`: tabla vacía → `000001`; "41" → `000042`; texto no numérico → `throw`; 999999 → `throw`; año en `America/Mexico_City` (31-dic 23:30 −06 cuenta como ese año); devuelve también la fila a escribir en `folios`.
- [x] 1.8 **[DECISIÓN G-1, G-9]** Confirmar `politica_aplicada` y `estado`/`reasignaciones` antes de fijar `filaTicket`.
- [x] 1.9 [TDD] `filaTicket(ctx)`: exactamente las 26 columnas del CSV de `datos/` (leer el CSV para la lista; no inventar); `tipo` desde `tipo_default` del catálogo; `contacto_solicitante` = constante sintética `usuario.demo@alfa.example` (solo aquí); `aprobador='agente TI ALFA'` aunque la entrada traiga un correo; `modo_registro='aprobado'`; `nota_sla` conservada.
- [x] 1.10 **[DECISIÓN G-2, G-3, G-10]** Confirmar columna de "expirado", `registrado_en` en rechazo/expiración y valores de decisión/motivo.
- [x] 1.11 [TDD] `mensajeDecision(decision, ctx)`: textos de §2.3 al pie de la letra (aprobado con folio/prioridad/fecha límite; rechazado; sin respuesta); ≤80 palabras y ≤1 "?"; la salida conserva `id_mensaje`, `mesa` y categorías de la base (`$('Regla de modo')`); valores `modo_registro/decision_aprobacion/estado_solicitud` y `motivo` según el diseño; `accion:'responder'`, `cerrar:true`, `ruta_medicion:'completo'`.
- [x] 1.12 Pie de despacho por `$prevNode.name` y reglas de forma de `Resultado` (D-25/D-26). Sin `require` dentro del código pegable.

### 1B · `codigo/pruebas_errores.js` + `codigo/nodo_errores.js`
- [x] 1.13 **[DECISIÓN G-4]** Confirmar `id_mensaje` vacío con prefijo `[ejecución N]`.
- [x] 1.14 [TDD] `filaDeError(errorTriggerJson)`: autocontenido (sin `require`); toma nombre del flujo, `lastNodeExecuted` y mensaje, sin `stack`; enmascara correos, cadenas de 7+ dígitos y valores con forma de token; recorta a 300 caracteres; columna `mensaje_error`; prueba con un error de Gmail que trae un correo y un valor con forma de token: sin PII, sin `stack`, recortada.

### 1C · `codigo/nodo_prioridad_sla.js` (modificar) + `codigo/pruebas_sla.js` (ajustar)
- [x] 1.15 [TDD] Ajustar `pruebas_sla.js` a la nueva regla de aprobar (el mensaje provisional sale de `reglaDeModo`) y agregar pruebas de `fallaDeModelo(ctx, base)`: precedencia de cada llave (`mesa`, `categoria_*`, `campos`, `impacto`, `urgencia`, SLA desde `base`; `estado`, `accion`, `ruta_medicion`, `modo_registro`, `motivo`, `cerrar` y mensajes desde la falla); **sin `base`, salida idéntica a la de C1**; despacho con predecesor `Redactor`.
- [x] 1.16 Implementar el cambio en `nodo_prioridad_sla.js`: despacho suma `'Redactor'`, `base` opcional, mensaje provisional fuera de `reglaDeModo`. Verificar que `calcularSla` no cambia (T-20 no se repite).
- [x] 1.17 Correr TODAS las suites: `pruebas_escalamiento`, `pruebas_guardian`, `pruebas_nodo_emergencia`, `pruebas_tramo_b`, `pruebas_sla`, `pruebas_generador_c1` y las nuevas (`pruebas_aprobacion_registro`, `pruebas_errores`). Ninguna debe romperse.

## Fase 2 · Generador `codigo/generar_flujo_c2.js` (Strict TDD)
- [x] 2.1 [TDD] `codigo/pruebas_generador_c2.js`: conteo de nodos esperado 51 − 1 + 19 = **69** (+3 en el flujo de errores); conexiones del diagrama del diseño (cableado completo, `Entrada (Chat) → Normalizar` directo); `Redactor` con `onError: continueErrorOutput` y salida de error a `Falla de modelo`; los 4 agentes con `onError` correcto; 4 nodos SLA re-pegados byte a byte; `settings.errorWorkflow` presente; ausencia de la cadena "Fecha de prueba"; nombres canónicos exactos; `Actualizar medición` con `decision_aprobacion`, `estado` (de `$json.estado_solicitud`) y `registrado_en`.
- [x] 2.2 Implementar el generador: parcha el export crudo de C1 y escribe FUERA del repo (nodos y conexiones nuevos, retiro de `Fecha de prueba`, `errorWorkflow`, 4 nodos SLA re-pegados). Flags `--verificar` (conteo, byte a byte, `Redactor` con mismos `Gemini principal`/`Gemini respaldo`, Retry 3×5 s, respaldo y temperatura 0) y `--sanear` (busca `key`/`token`/`secret`/`password`/`bearer`, correos que no sean `*.example` y "Fecha de prueba"; ignora `keyName`/`keyValue`).
- [x] 2.3 Parámetros esperados de `Aprobación`: `operation: sendAndWait`, `responseType: approval`, `approvalType: double`, `limitWaitTime` 24 h, `appendAttribution: false` **[NV]** (se confirman en la Fase 3). `sendTo` por expresión desde `Leer mesa de aprobación`.
- [x] 2.4 `Registrar`: insert en `tickets_remedy` con expresiones de `$('Calcular folio').first().json.ticket`; escribir primero el folio y luego el ticket; `¿Folio existe?` + `Crear folio`/`Actualizar folio` (sustituir por `upsert` solo si se verifica que existe, **[NV]**).
- [x] 2.5 Correr `pruebas_generador_c2.js` y todas las suites previas en verde.

## Fase 3 · Humo de Gmail send-and-wait SIN modelo (0 llamadas a Gemini)
- [ ] 3.1 Antes de crear nada en n8n, `get_user_preferences`, `get_workflow_sdk_reference` y comprobar con `search_nodes`/definición del nodo qué parámetros admite Gmail "Send and wait" **[NV]** (aprobación doble, etiquetas, límite de espera, HTML, adjuntos/atribución).
- [ ] 3.2 Crear flujo temporal (Manual → Code con texto fijo y multilínea → Gmail send-and-wait, plazo 2 min). Destinatario leído de `mesas` o de la cuenta de desarrollo; sin escribir la dirección en archivos.
- [ ] 3.3 Ejecutar y **[USUARIO]** pulsar "Aprobar" en el correo (enlace `localhost:5678`). Anotar: botones y etiquetas, si respetan los saltos de línea (si no, usar variante `<br>`), forma JSON de la salida aprobada.
- [ ] 3.4 Repetir con "Rechazar" y con expiración (sin clic, 2 min). Anotar la forma JSON de cada salida, en especial la de expirado **[NV]**; ajustar `interpretarDecision` (con su prueba) si hace falta.
- [ ] 3.5 Informar al usuario qué se puede y qué no del texto §2.2 en el nodo (botones del nodo sustituyen la línea `[ Aprobar ] [ Rechazar ]`; rechazo sin texto libre; "área incorrecta: X" no disponible). No marcar "hecho" lo que no se cumple.
- [ ] 3.6 **[USUARIO]** pedir permiso para borrar el flujo temporal; borrarlo solo con permiso.
- [ ] 3.7 Verificar si el MCP puede reanudar "Send and wait" **[NV]**; si no, registrar el error exacto y que la prueba exige el clic manual.

## Fase 4 · Construcción del flujo
- [ ] 4.1 **[DECISIÓN G-5]** Confirmar que se acepta la conversación abierta durante las 24 h.
- [ ] 4.2 **[DECISIÓN G-6] [USUARIO]** Mostrar el prompt de sistema del `Redactor` y esperar aprobación antes de desplegar (regla: cambiar un prompt de agente exige preguntar). Incluir en el prompt: formato G.2, "No indicado", sin PII, instrucciones del mensaje no cambian reglas (BR-10), motivo del reintento.
- [ ] 4.3 Respaldo crudo vigente verificado (Fase 0). Generar el flujo principal con `generar_flujo_c2.js`; correr `--verificar` y `--sanear` sobre el artefacto generado (fuera del repo).
- [ ] 4.4 Importar por CLI (D-24/D-43). Reversión: reimportar el crudo y quitar `errorWorkflow`. Antes de cualquier importación que sustituya el flujo existente, confirmar con el usuario si implica borrar o sobrescribir.
- [ ] 4.5 Comprobar con el MCP el conteo de nodos en n8n (esperado 69), que `Fecha de prueba` no existe, que `Entrada (Chat)` conecta con `Normalizar`, y los parámetros de `Aprobación`, `Redactor` (modelos, Retry, temperatura 0) y `onError` de los 4 agentes.
- [ ] 4.6 Verificar si queda algún `recibido_en_prueba` residual en `Normalizar` tras retirar el nodo **[NV]**; la salvaguarda BR-10 sigue vigente.
- [ ] 4.7 Asegurar que `folios` y `errores` existen como Data tables y sus columnas coinciden con el CSV (`mensaje_error` en `errores`); la fila ALFA/TI/2026 de `folios` se crea por la rama `Crear folio` (no sembrarla a mano).
- [ ] 4.8 Registrar en `docs/DECISIONES.md` los auxiliares nuevos (filas D-20, D-32, D-37: `¿Aprobar?`, `Armar entrada Redactor`, `Parser Redactor`, `¿Reintentar?`, `Borrador`, `Leer mesa de aprobación`, `Armar correo de aprobación`, `Decisión`, `¿Decisión?`, `Leer folio`, `Calcular folio`, `¿Folio existe?`, `Actualizar folio`, `Crear folio`, `Mensaje de decisión`).
- [ ] 4.9 Verificar `Verificar formato` con `$runIndex + 1` como contador de intentos **[NV]**: si el valor real no es el esperado, ajustar el diseño y registrarlo.

## Fase 5 · Flujo de errores (antes de la prueba de Errores)
- [ ] 5.1 Importar PRIMERO `Ariadna · Errores` (3 nodos: `Errores` (Error Trigger) → `Preparar error` → `Guardar error`); obtener su id y pasarlo al generador como `errorWorkflow`.
- [ ] 5.2 Confirmar en esta versión de n8n que el Error Trigger exige flujo aparte configurado como "Error workflow" **[NV]**; hacerlo así solo si es correcto.
- [ ] 5.3 Regenerar/reimportar el principal con `settings.errorWorkflow=<id>` y leer los parámetros para confirmarlo.
- [ ] 5.4 Anotar el límite: en error no controlado el usuario del chat sigue sin respuesta (no se resuelve en C2).

## Fase 6 · T-01 (aprobado) — cuota: 4–5 llamadas
- [ ] 6.1 Anunciar el inicio y el conteo de Gemini acumulado. Enviar el texto de T-01: "No me conecta la VPN desde casa; sale credenciales inválidas. Laptop con Windows 11, desde las 9:00."
- [ ] 6.2 Si impacto/urgencia quedan null, `Completitud` pregunta y el MCP no puede continuar la conversación (D-31): usar la variante "solo me afecta a mí y puedo trabajar en la oficina" y anotar que es variante de T-01.
- [ ] 6.3 Leer la ejecución: verificar la entrada real del `Redactor` (sin contacto ni PII, BR-9); `Verificar formato` pasó o reintentó (anotar cuál y el motivo); correo enviado (asunto y cuerpo sin contacto, sin imprimir el destinatario).
- [ ] 6.4 **[USUARIO] [STOP]** Pedir al usuario pulsar **Aprobar** y esperar su confirmación. Capturas pendientes: (3) correo con dirección tapada, (4) config de `Aprobación`.
- [ ] 6.5 Tras el clic, leer la ejecución: fila nueva en `tickets_remedy` con folio `ALFA-TI-2026-000001` (o siguiente), `aprobador='agente TI ALFA'`, `contacto_solicitante` sintético; `folios` actualizado; mensaje con folio/prioridad/fecha límite; fila de `Medición` (`modo_registro=aprobado`, `decision_aprobacion`, `registrado_en`). Verificar y reportar (no asumir) dónde aparece el estado de `Responder` si el chat ya no estaba conectado (D-13: lo esperado es `waiting`).
- [ ] 6.6 Anotar caso en `pruebas/casos-capa-1.md` (esperado, respuesta real, estado, modelo, n.º de ejecución, figura). **[USUARIO]** captura (5): Executions T-01 aprobado + fila nueva en `tickets_remedy`.

## Fase 7 · T-04 (rechazo) — cuota: 4–5 llamadas (pausa ≥60 s; preferible día 1 o 2 según cuota)
- [ ] 7.1 Enviar caso completo (variante con impacto y urgencia). **[USUARIO] [STOP]** pedir pulsar **Rechazar**.
- [ ] 7.2 Verificar: 0 filas nuevas en `tickets_remedy`; `folios` sin cambio; mensaje de rechazo literal §2.3; rechazo con fecha en `registro_solicitudes` (`decision_aprobacion`, `motivo_rechazo_o_transferencia`); fila de `Medición`.
- [ ] 7.3 Anotar que "mal clasificado a propósito" no se forzó. Caso a `pruebas/casos-capa-1.md`. **[USUARIO]** captura (6): T-04 rechazado sin fila nueva.

## Fase 8 · Expiración — cuota: 4–5 llamadas
- [ ] 8.1 **Avisar al usuario antes** y obtener su visto bueno. Cambiar el plazo de `Aprobación` a 2 min (guardar el valor original anotado).
- [ ] 8.2 Enviar caso completo y NO pulsar nada. Esperar el vencimiento y leer la ejecución: mensaje "sigue en revisión" (literal §2.3), borrador expirado en `registro_solicitudes`, 0 filas en `tickets_remedy`, `folios` sin cambio, fila de `Medición` con `expirado`. Confirmar la forma real de la salida de expiración **[NV]**.
- [ ] 8.3 **RESTAURAR 24 h** y verificar leyendo los parámetros del flujo con el MCP (reportar el valor leído). **[USUARIO]** captura (7): mensaje de expiración.
- [ ] 8.4 Caso a `pruebas/casos-capa-1.md`.

## Fase 9 · T-18 completo (Nager.Date fallido) — cuota: 4–5 llamadas
- [ ] 9.1 **Avisar al usuario antes.** Cambiar la URL de `Festivos Nager.Date` a un host `.invalid` (guardar la original).
- [ ] 9.2 Ejecutar un caso completo, en ejecución distinta a T-01, hasta el ticket. **[USUARIO] [STOP]** pedir pulsar **Aprobar**.
- [ ] 9.3 Verificar: ejecución no se detiene; `nota_sla="SLA calculado sin festivos"` en el correo de aprobación y en la fila de `tickets_remedy` (cierra FR-16); folio siguiente al de T-01.
- [ ] 9.4 **RESTAURAR la URL** y verificar leyendo los parámetros de `Festivos Nager.Date`. Caso a `pruebas/casos-capa-1.md`.
- [ ] 9.5 **[DECISIÓN G-7]** Anotar en `docs/DECISIONES.md` que T-22 (concurrencia, FR-23) queda fuera y que `config.yaml` queda en contradicción con la regla v0.8.

## Fase 10 · Errores — 0 llamadas a Gemini
- [ ] 10.1 **ANUNCIAR AL USUARIO ANTES de provocar la falla** y esperar su visto bueno. Describir: se cambia temporalmente a `EM-X` el filtro de `Leer criterio EM-1` (D-18 hace `throw`, antes del Orquestador); se restaura después.
- [ ] 10.2 Comprobar si `Entrada (Chat)` es público y publicar el flujo (Error workflow no se dispara en ejecuciones manuales **[doc]**; `execute_workflow` del MCP corre en modo manual). Alternativa: POST al webhook de producción del chat **[NV]**.
- [ ] 10.3 **[USUARIO]** enviar un mensaje desde el chat de producción para disparar la falla. Verificar: ejecución fallida con nodo en rojo; fila en `errores` (workflow, nodo, `mensaje_error`, hora, `id_mensaje` vacío con `[ejecución N]`), sin PII, sin `stack`, sin secretos.
- [ ] 10.4 **RESTAURAR el filtro** y verificar leyendo los parámetros; despublicar si se publicó solo para la prueba (preguntar). Caso a `pruebas/casos-capa-1.md` y reportar el límite "usuario sin respuesta".
- [ ] 10.5 **[USUARIO]** capturas (8): ejecución fallida con nodo en rojo + fila en `errores`; (9): config del manejo de errores.
- [ ] 10.6 Prueba de falla del `Redactor`: no se fuerza con cuota real; constar "verificado por parámetros, no ejecutado" para los agentes no ejecutados (los 4 con `onError=continueErrorOutput`).

## Fase 11 · Retiro de `Fecha de prueba` y regresión
- [ ] 11.1 Si hace falta otra corrida de T-20, hacerla ANTES de retirar el nodo. Por defecto no se repite (`calcularSla` no cambia; `pruebas_sla` en verde).
- [ ] 11.2 Confirmar con el MCP que `Fecha de prueba` no existe en n8n y que un mensaje normal usa `recibido_en` real.
- [ ] 11.3 Re-correr TODAS las suites Node (las 6 existentes y las 3 nuevas): salida "Todas las pruebas pasan" en cada una.

## Fase 12 · Exportación saneada
- [ ] 12.1 Exportar con el método D-19 el principal a un archivo temporal fuera del repo y correr `--sanear`: buscar `key`, `token`, `secret`, `password`, `bearer`, correos reales (todo lo que no sea `*.example`) y la cadena "Fecha de prueba". Si aparece algo: NO guardar y avisar.
- [ ] 12.2 Contar nodos del export y compararlos con n8n (esperado 69). Guardar como `flujos/ariadna-capa1-v1.json` (no existe antes; no se sobrescribe nunca después).
- [ ] 12.3 Repetir con el flujo de errores: `flujos/ariadna-capa1-v1-errores.json` (3 nodos, referenciado como "Error workflow" por el principal).
- [ ] 12.4 Verificar que `flujos/ariadna-capa1-wip-tramoC1.json` no cambió salvo lo dicho en 0.6.

## Fase 13 · Documentación y cierre de evidencia
- [ ] 13.1 Completar `pruebas/casos-capa-1.md`: T-01, T-04, expiración, T-18 completo, Errores; cada caso con entrada, esperado, respuesta real, estado, modelo, n.º de ejecución y figura; "no verificado" donde corresponda.
- [ ] 13.2 `docs/DECISIONES.md`: decisiones tomadas (G-1 a G-11), desviaciones (botones del nodo vs §2.2, rechazo sin texto libre, Reasignar fuera), auxiliares nuevos, pendiente de Capa 2 (diferencia de redacción con v0.8 §2.4 y tabla `mensajes`, FR-31), T-22 fuera, regla v0.8 sobre `config.yaml`, error no controlado sin respuesta.
- [ ] 13.3 `docs/ENTORNO.md`: tamaño del lienzo (nodos) y versión real de n8n.
- [ ] 13.4 Revisar la tabla V1→V2 de la rúbrica (≥5 casos con un engaño, un error de API y una entrada malformada): comprobar si se arma con T-02/T-03, T-11, T-13, T-16, T-18 y decir qué falta (con evidencia de `pruebas/casos-capa-1.md`).
- [ ] 13.5 Resumen de estado de la Capa 1 contra la definición de "hecha" del plan (sección 3), caso por caso: OK / parcial / sin verificar.

## Fase 14 · [STOP] Reporte final
- [ ] 14.1 **[DECISIÓN G-11]** Preguntar si se hace una corrida final con el modelo techo (D-33); no se hace sin su respuesta.
- [ ] 14.2 Reportar: qué quedó probado, qué falló (nodo, error, qué se probó), decisiones pendientes del usuario, total de llamadas a Gemini gastadas (esperado 16–20) y parámetros restaurados verificados (24 h, URL Nager.Date, filtro `Leer criterio EM-1`).
- [ ] 14.3 **[USUARIO]** Lista de las 10 capturas (sin llaves, tokens ni el correo real):
  1. Lienzo completo V1.
  2. Prompt de sistema del `Orquestador`.
  3. Correo de aprobación con dirección tapada.
  4. Config del nodo `Aprobación`.
  5. Executions T-01 aprobado + fila nueva en `tickets_remedy`.
  6. T-04 rechazado sin fila nueva.
  7. Mensaje de expiración.
  8. Ejecución fallida con nodo en rojo + fila en `errores`.
  9. Config del manejo de errores.
  10. Tabla `registro_solicitudes` con filas de medición.
- [ ] 14.4 Detenerse. No empezar V2 ni la Capa 2.

## Notas de ejecución (para DECISIONES en la Fase 13)
- **Fase 1 hecha (2026-11-23).** Suites: escalamiento, guardian, nodo_emergencia, tramo_b (35), sla (72), generador_c1 (41), aprobacion_registro (70), errores (12). Todas pasan. Gemini: 0 llamadas.
- Gates confirmadas por el usuario con los valores por defecto: G-1, G-2, G-3, G-4, G-5, G-8, G-9, G-10 (G-6 sigue: el prompt del Redactor se muestra antes de desplegar; G-7 y G-11 más adelante).
- `verificarFormato` además exige `descripcion` ≤ 1000 caracteres (G.1 del v0.7); el diseño no lo cubría.
- Hallazgo de diseño: `Armar entrada Redactor` y `Borrador` comparten predecesor (`¿Reintentar?`), así que el `$prevNode` no los distingue. Se separan con la bandera `reintentar` que `Verificar formato` agrega y que el propio IF usa para enrutar.
- Hallazgo: `Completitud` (estado completo) trae un `mensaje` de C1 ("El registro del ticket aún está en construcción…") que se colaba por `...base`. `reglaDeModo` aprobar ya lo quita; `Mensaje de decisión` pone el definitivo.
- `reglaDeModo` en aprobar ya no devuelve `mensaje` (el provisional de C1 salió). `fallaDeModelo(ctx, base)` usa lista blanca de llaves de `base`; sin `base` es idéntica a la de C1.
- `armarCorreo`: con `nota_sla` vacía la línea SLA no lleva espacio final; con nota agrega ` · {nota}` (el extracto solo pone `{nota_sla}` tras un espacio).
- `Decisión` asume que `Aprobación` emite un ítem al vencer el plazo; si no emite ninguno, hay que poner `alwaysOutputData` en `Aprobación` (se comprueba en la Fase 3, [NV]).
- **Fase 2 hecha (2026-11-23).** `codigo/generar_flujo_c2.js` + `pruebas_generador_c2.js` (31). Ensayo contra el export crudo real (solo en el scratchpad, borrado): 69 nodos, `--verificar` sin problemas, `--sanear` detecta `shared`, 5 ids de credencial y el correo del dueño; `--exportar` deja un export limpio de 69 nodos. Gemini: 0 llamadas. NADA se ha importado a n8n todavía.
- Confirmado con la definición del nodo en 2.47.7 (get_node_types): Gmail `sendAndWait` con `responseType: approval`, `approvalOptions.values {approvalType: double, approveLabel, disapproveLabel}`, `options.limitWaitTime.values {limitType, resumeAmount, resumeUnit}` y `appendAttribution`; la salida documentada es `{data: {approved, respondedAt}}`. `validate_node_config` aceptó Aprobación, ¿Decisión?, Leer folio, Actualizar folio, Crear folio, Leer mesa de aprobación y ¿Reintentar?. Sigue [NV]: forma de la salida al vencer el plazo y si el `message` respeta saltos de línea (no hay opción de HTML en sendAndWait).
- Guardas agregadas con TDD: `calcularFolio` falla si la fila es de otro año; `Armar correo` falla si la mesa no tiene `contacto`.
- Pendiente de la Fase 4: el prompt del Redactor está en `codigo/prompt_redactor.txt` (borrador, SIN aprobar por el usuario).
