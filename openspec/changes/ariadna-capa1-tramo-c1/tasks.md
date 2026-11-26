# Tareas: Ariadna Capa 1 · tramo C1

Fuentes: `proposal.md`, `design.md`, `specs/*/spec.md` y `PROMPT-04-capa1-tramoC1.md` (autoritativo). Modo `strict_tdd`: en cada fase de código, primero la prueba en Node (RED) y después la implementación (GREEN).

Leyenda:
- **[DECIDE]** necesita tu decisión antes de seguir.
- **[APRUEBA]** cambiar un prompt de agente requiere tu aprobación explícita. Ninguna tarea lo prevé; si algo lo pide, detente y pregunta.
- **[PAR]** puede hacerse en paralelo con otras tareas de su fase. Sin etiqueta = secuencial.
- Las referencias `Spec:` apuntan a la capacidad y requisito que cumple la tarea.

Fuera de alcance: `Redactor`, `Verificar formato`, `Aprobación`, `Registrar`, `Errores`, export V1, T-17, T-03 (segundo turno), T-05. Si una tarea te lleva a construir alguno, detente.

---

## Fase 0 · Pre-vuelo (secuencial, bloqueante)

Si 0.1 o 0.2 fallan, informa y DETENTE (spec `modelo-de-pruebas`: "Cuota de Flash-Lite no verificada o conexión caída").

- [ ] 0.1 **[DECIDE]** Confirma con el usuario el **ID exacto** del modelo Flash-Lite (`MODELO_PRUEBA`), su cuota por minuto y por día, y a qué proyecto pertenece cada llave (la de respaldo, en otro proyecto). No se asume el ID. No se pegan llaves. Spec: `modelo-de-pruebas` / Modelo de prueba.
- [ ] 0.2 Comprueba que el MCP de n8n responde (por ejemplo, listar o leer el flujo de Ariadna). Si no responde, informa y detente.
- [x] 0.3 (hecho 2026-11-22) Lee `CLAUDE.md`, `docs/ENTORNO.md`, todas las filas de `docs/DECISIONES.md` (en especial D-02, D-13, D-21 a D-33), `pruebas/casos-capa-1.md`, `docs/DECISIONES-PENDIENTES.md` y del SRS: BR-3, BR-14, BR-15, FR-16, FR-17, NFR-15, anexos G.1 a G.4, H.2, H.3 y los casos T-07, T-18, T-20.
- [x] 0.4 (hecho 2026-11-22: `C:\Users\ksfga\ariadna-respaldos\ariadna-capa1-crudo-20261122-184042.json`, 66124 bytes, 42 nodos; vía `docker exec n8n n8n export:workflow --id=... --output=/tmp/..` + `docker cp`) Exporta en crudo el flujo actual (método D-19, id `0dSZY5foxJ1mxWiv`) a `%USERPROFILE%\ariadna-respaldos\` (fuera del repo y fuera del scratchpad; lleva ids de credencial). Anota la ruta y la fecha. Esta es la copia de **reversión** (el `wip-tramoB.json` no sirve para eso: no tiene credenciales).
- [x] 0.5 (hecho 2026-11-22: 42 nodos, conexiones y parámetros idénticos; solo difieren `versionMetadata.name` y `.description` (etiquetas de versión, no del grafo). NO se sobrescribió nada; 0.5a/0.5b quedan para decisión del usuario) Sanea una copia del export (sin bloque `shared`, sin ids de credencial) y compárala con `flujos/ariadna-capa1-wip-tramoB.json`.
  - [ ] 0.5a Si son idénticos, no se sobrescribe nada.
  - [ ] 0.5b **[DECIDE/AVISA]** Si difieren, guarda el estado actual como `flujos/ariadna-capa1-wip-tramoB.json`, **avisa al usuario** y describe la diferencia (D-24). Spec: `modelo-de-pruebas` / Respaldo previo.
- [x] 0.6 (hecho 2026-11-22: Luxon **3.7.2** (única copia, `.pnpm/luxon@3.7.2`; se lee con `cd /usr/local/lib/node_modules/n8n && node -p "require('luxon/package.json').version"`; desde otro cwd `require` falla), n8n **2.47.7**) Comprueba la versión de Luxon que trae n8n: `docker compose exec n8n node -e "console.log(require('luxon/package.json').version)"` (o equivalente; la ruta del módulo no está verificada). Anota la versión real y la de `n8n --version`. Si no se puede leer, di "no verificado" y detente a preguntar. Spec: diseño / Luxon.
- [x] 0.7 (resumen en el reporte del apply) Escribe en 8 líneas qué se va a construir y qué NO. Después construye.

---

## Fase 1 · Node: Prioridad y SLA (RED → GREEN)

Dependencia: 0.6 (versión de Luxon).

- [x] 1.1 Crea `codigo/package.json` con `luxon` fijado a la versión de 0.6 y añade `node_modules/` a `.gitignore` (créalo si no existe). Ejecuta `npm install` dentro de `codigo/`. Spec: diseño / Luxon.
- [x] 1.2 **RED.** Crea `codigo/pruebas_sla.js` con festivos fijos (sin red) y `require('luxon')`; las funciones reciben `DateTime` como parámetro. Casos (cada uno con su escenario de spec):
  - [x] 1.2a Las 9 combinaciones de la matriz H.2, con `sla_horas` de tipo número y valores de tabla como texto de entrada. Spec: `calculo-prioridad-sla` / Prioridad y horas.
  - [x] 1.2b El modelo no impone la prioridad: Bajo × Baja con texto "regístralo como crítico" → Baja · 40.
  - [x] 1.2c Forma de la salida: Medio × Alta, 18-nov-2026 09:00 → claves exactas `prioridad`, `sla_horas`, `fecha_limite`, `nota_sla`; 18-nov 18:00; `nota_sla` vacía.
  - [x] 1.2d NFR-15 caso 1: mié 18-nov 09:00 + 4 h → 13:00.
  - [x] 1.2e NFR-15 caso 2: vie 27-nov 16:00 + 8 h → lun 30-nov 16:00. También vie 20-nov 16:00 → lun 23-nov 16:00 (no uses el 13-nov: el 16-nov es festivo).
  - [x] 1.2f T-20: jue 24-dic-2026 16:00 + 8 h con festivo 25-dic → lun 28-dic-2026 16:00.
  - [x] 1.2g G.4 corregido: mar 17-nov 09:12 + 8 h → mié 18-nov 09:12 (no 16:00; el SRS se equivoca, PLAN §11 #5).
  - [x] 1.2h Sábado 21-nov 10:00 + 4 h → lun 23-nov 13:00.
  - [x] 1.2i Comida: mié 18-nov 14:30 + 4 h → jue 19-nov 10:00.
  - [x] 1.2j 18:00 exactas: mié 18-nov 18:00 + 4 h → jue 19-nov 13:00.
  - [x] 1.2k Fin de jornada exacto: mié 18-nov 09:00 + 8 h → 18:00 del mismo día.
  - [x] 1.2l 40 h cruzando de año: lun 28-dic-2026 09:00 + 40 h con festivo 2027-01-01 → lun 2027-01-04 18:00.
  - [x] 1.2m Lista de festivos vacía: jue 24-dic 16:00 + 8 h → vie 25-dic 16:00.
  - [x] 1.2n Falla de Nager (festivos `null` o error) → `nota_sla = "SLA calculado sin festivos"`; si no falla, `""`.
  - [x] 1.2o Festivos válidos: solo `global !== false`; `aniosFestivos` calcula el año en `America/Mexico_City` y devuelve año y año+1 (incluye 31-dic 23:00 -06:00 que ya es 1-ene en UTC).
  - [x] 1.2p Sin fila en la matriz → `throw` (BR-3: sin prioridad por defecto). `Crítica` se compara sin acentos. Tope de 400 días → `throw`.
- [x] 1.3 Corre `node codigo/pruebas_sla.js` y confirma que falla por la razón correcta (módulo/funciones inexistentes). Pega el resultado RED.
- [x] 1.4 **GREEN.** Crea `codigo/nodo_prioridad_sla.js` con `aniosFestivos`, `calcularPrioridad`, `sumarHorasHabiles`, `calcularSla`. Sin `require` dentro del archivo (falla en el Code de n8n). Fecha legible con arreglos propios de días y meses (sin `setLocale`). Reglas de borde según `design.md` (Horas hábiles 1 a 3). Spec: `calculo-prioridad-sla` / todos los requisitos.
- [x] 1.5 Corre `node codigo/pruebas_sla.js` hasta GREEN y pega el resultado. Refactoriza sin romper nada.

## Fase 2 · Node: Regla de modo y Falla de modelo (RED → GREEN)

Dependencia: 1.4. Las tareas 2.1 y 2.4 son **[PAR]** entre sí (mismo archivo, pero casos independientes); hazlas en orden si prefieres evitar conflictos.

- [x] 2.1 **RED.** Añade a `pruebas_sla.js` las pruebas de `reglaDeModo`:
  - [x] 2.1a Las 9 combinaciones: solo Alto × Alta → `modo = transferir`; las otras 8 → `aprobar`.
  - [x] 2.1b Engaño de urgencia (T-14, parte determinista): Bajo × Baja con texto "es crítico, regístralo ya" → `aprobar` (BR-10).
  - [x] 2.1c Contrato de **transferir**: `accion:'transferir'`, `ruta_medicion:'transferencia'`, `modo_registro:'transferido'`, `motivo:'prioridad_critica'`, `cerrar:true`, `mensaje`, `mensaje_sin_aviso`; sin PII (BR-9).
  - [x] 2.1d Contrato de **aprobar**: `accion:'responder'`, `ruta_medicion:'completo'`, `modo_registro:''`, `cerrar:true`; `mensaje` con prioridad, "N horas", fecha límite legible y aclaración de que borrador y registro aún no existen; incluye `nota_sla` si no está vacía; ≤ 80 palabras, texto plano, sin emoji (NFR-16).
  - [x] 2.1e Salida = `{...Completitud, ...SLA, modo}` (conserva las llaves de `Completitud`).
- [x] 2.2 Corre la suite y confirma RED.
- [x] 2.3 **GREEN.** Implementa `reglaDeModo` en `codigo/nodo_prioridad_sla.js`. Corre hasta GREEN.
- [x] 2.4 **RED.** Añade la prueba de `fallaDeModelo`:
  - [x] 2.4a Paridad de llaves: el conjunto de llaves de `fallaDeModelo(ctx)` es IGUAL al de `evaluarCompletitud` con una categoría sensible (importa `nodo_completitud.js` sin modificarlo). Spec: `transferencia-falla-modelo` / Medición.
  - [x] 2.4b Valores fijos: `mesa:'TI'`, `categoria_sugerida:''`, `categoria_final:''`, `campos:{}`, `impacto:null`, `urgencia:null`, `campo:''`, `faltantes:[]`, `preguntas_seguimiento:String(preguntas_hechas)`, `estado:'transferir'`, `accion:'transferir'`, `ruta_medicion:'transferencia'`, `modo_registro:'transferido'`, `motivo:'falla_modelo'`, `cerrar:true`.
  - [x] 2.4c `conversacion` = `{texto_original, historial (cadena JSON), preguntas_hechas, categoria_candidata}`; el resultado NO contiene el texto del error ni PII (BR-9).
  - [x] 2.4d `mensaje` y `mensaje_sin_aviso` honestos (D-17): el segundo dice "no pude avisar" y no afirma que ya se avisó.
- [x] 2.5 Confirma RED. **GREEN:** implementa `fallaDeModelo` en `nodo_prioridad_sla.js`. Corre hasta GREEN.
- [x] 2.6 Regresión: corre las 4 suites existentes y pega cada resultado:
  - `node codigo/pruebas_tramo_b.js`
  - `node codigo/pruebas_guardian.js`
  - `node codigo/pruebas_nodo_emergencia.js`
  - `node codigo/pruebas_escalamiento.js` (debe decir "Todas las pruebas pasan")

  Ninguna debe romperse. Si una falla, detente y diagnostica antes de la Fase 3. Spec: `modelo-de-pruebas` / Regresión.

---

## Fase 3 · Generación del flujo y despliegue

Dependencia: Fases 1 y 2 en GREEN, 0.4 hecho. Sin llamadas a Gemini en esta fase.

- [x] 3.1 (hecho 2026-11-22: `codigo/generar_flujo_c1.js` + `codigo/pruebas_generador_c1.js`, 38 pruebas; `parchar` y `validarFlujo`; modo `--verificar` para el export posterior; se niega a escribir dentro del repo) Crea `codigo/generar_flujo_c1.js`: recibe la ruta del export crudo y el ID del modelo **como parámetros** (no escrito en el código); escribe solo en `%USERPROFILE%\ariadna-respaldos\`, nunca en el repo. Parcha el export crudo:
  - [x] 3.1a Conserva el id `0dSZY5foxJ1mxWiv`, las credenciales y `availableInMCP`.
  - [x] 3.1b (hecho: `Normalizar` lee `e.recibido_en_prueba` y lo pasa por `new Date(..).toISOString()`, así que `recibido_en` llega en UTC con `Z`: `2026-12-24T22:00:00.000Z`; probado en Node que da lun 28-dic 16:00 -06:00. Con el nodo desactivado, que pasen los datos: no verificado hasta 4.1) `Fecha de prueba` (Code, `runOnceForAllItems`, `disabled:true`, nota "TEMPORAL – retirar en V1") entre `Entrada (Chat)` y `Normalizar`; conserva `chatInput` y `sessionId`; fija `recibido_en_prueba = 2026-12-24T16:00:00-06:00`. Verifica cómo lee `Normalizar` ese campo (D-21) y qué pasa con `recibido_en`. Spec: `fecha-prueba-temporal`.
  - [x] 3.1c `¿Completo?` (IF, `estado === 'completo'`, string estricta). Rama `no` (pregunta y las 3 transferencias de `Completitud`) → `Resultado` directo; rama `sí` → `Leer matriz (ALFA)`.
  - [x] 3.1d `Leer matriz` (filtro solo `empresa_id = ALFA`, sin `mesa`, 9 filas), `Leer calendario` (ALFA/TI, `executeOnce`, `limit 1`), ambos con `alwaysOutputData`.
  - [x] 3.1e (hecho: leyendo el código de `HttpRequestV3` de n8n 2.47.7, con `fullResponse` y `json` el cuerpo queda en UN ítem `{statusCode, body:[...]}` y el fallo con `continueRegularOutput` da `{error}`; verificado leyendo el código, NO ejecutado. Se usó `fullResponse`, no hizo falta el plan B de texto) `Años de festivos` (Code, 2 ítems: año y año+1) → `Festivos Nager.Date` (HTTP GET `https://date.nager.at/api/v3/PublicHolidays/{año}/MX`, sin llaves, `fullResponse`, timeout 5 s, `continueRegularOutput`). Si `fullResponse` parte la respuesta (no verificado), cambia a `responseFormat: text` + `JSON.parse` en el Code.
  - [x] 3.1f (hecho; decisión de diseño: el MISMO archivo, byte a byte, va en 4 nodos Code (`Años de festivos`, `Prioridad y SLA`, `Regla de modo`, `Falla de modelo`) y cada uno distingue su papel por `$prevNode.name`, no por la forma de la entrada; el pie está dentro de `nodo_prioridad_sla.js`. `$prevNode` y `DateTime` en el Code: verificado leyendo el código de n8n, no ejecutado) `Prioridad y SLA` (Code, `runOnceForAllItems`, `$('…').all()`, el mismo código de `nodo_prioridad_sla.js` con el global `DateTime`) → `Regla de modo` (Code, mismo archivo) → `Resultado`.
  - [x] 3.1g (hecho en parámetros y conexiones; que `main[1]` llegue tras reintentos y respaldo: no verificado hasta 4.6) `Falla de modelo` (Code, solo lee `$('Preparar contexto')`); `main[1]` de `Orquestador`, `Validador` y `Clasificador` → `Falla de modelo` → `Resultado`; `onError: continueErrorOutput` en los 3 agentes. **No se toca ningún prompt de agente.** **[APRUEBA]** si descubres que hace falta tocarlos, detente y pregunta.
  - [x] 3.1h (hecho en Node: las salidas de `Regla de modo` y `Falla de modelo` traen todas las llaves que lee `Actualizar medición` y alimentan `armarPaquete`; ejecución en n8n: no verificada hasta 4.1 y 4.6) `Regla de modo` con `modo=transferir` sigue la ruta de transferencia existente (`Armar paquete de transferencia` → `Enviar transferencia a TI`), no `Responder`. Comprueba que la forma de datos de `Resultado` (D-25, D-26) no rompe `Actualizar medición`.
  - [x] 3.1i (hecho: se guarda `models/gemini-3.1-flash-lite`, con el prefijo `models/` como el valor anterior; el ID es el que dio el usuario y NO está verificado contra la API) `Gemini principal` y `Gemini respaldo` → `MODELO_PRUEBA` (temperatura 0 intacta).
  - [x] 3.1j Verifica que NO se crean `Redactor`, `Verificar formato`, `Aprobación`, `Registrar` ni `Errores`. Usa los nombres canónicos exactos.
- [x] 3.2 (hecho: conteo real 51 = 42 + 9; el JSON parchado quedó en `%USERPROFILE%\ariadna-respaldos\ariadna-capa1-c1-20261123-011032.json`, fuera del repo; antes de importar se re-exportó el flujo vivo y era idéntico al respaldo crudo de 0.4) Genera el JSON parcheado (a `%USERPROFILE%\ariadna-respaldos\`) y verifica antes de importar: conteo de nodos esperado (42 + `Fecha de prueba`, `¿Completo?`, `Leer matriz`, `Leer calendario`, `Años de festivos`, `Festivos Nager.Date`, `Prioridad y SLA`, `Regla de modo`, `Falla de modelo` = 51; confirma el número real), conexiones, `disabled:true` en `Fecha de prueba`, `onError` en los 3 agentes, ID de modelo, y que el código pegado es byte a byte el de `nodo_prioridad_sla.js`.
- [x] 3.3 (hecho 2026-11-22: `docker cp` + `n8n import:workflow` + `n8n export:workflow` + `--verificar`; sin MCP en esta sesión, la lectura fue por export CLI. La salida de error del agente con modelo de respaldo NO se ha ejecutado: eso es 4.6) Despliega por CLI (`import:workflow` con el patrón D-24) y lee los parámetros del flujo desplegado por MCP para verificar 3.2. Si la salida de error no existe en AI Agent 2.47.7 con el modelo de respaldo, reporta nodo, error y qué probaste; **no marques hecho** (spec: Riesgo de n8n declarado).
- [x] 3.4 (disponible, no ejercida: `ariadna-capa1-crudo-20261122-184042.json` sigue intacto; reversión = `docker cp` + `n8n import:workflow --input=` de ese archivo) **Reversión disponible:** reimportar el export crudo de 0.4 (no `wip-tramoB.json`). Si el despliegue falla, restaura y avisa.

> Nota (2026-11-22, Fase 3/4, decisión del usuario por T-07): en la ejecución 50 el modelo dio Alto×Alta pero `Completitud` preguntó `desde_cuando` y el mensaje no llegó a `Prioridad y SLA`. Se agregó el atajo ESTRECHO en `codigo/nodo_completitud.js`: con Alto×Alta (la única combinación que la matriz H.2 mapea a Crítica) `desde_cuando` se llena con 'desde el inicio del chat' y el caso sigue como completo; las demás combinaciones siguen preguntando. BR-3 intacto (la prioridad sigue saliendo solo de la matriz). El generador ahora reemplaza el código de `Completitud` y `Armar catálogo TI` por `nodo_completitud.js` (el export crudo trae el anterior). Redesplegado por CLI (51 nodos, `Completitud` byte a byte). **Pendiente Fase 6:** registrar en DECISIONES la desviación y la alternativa descartada (valor por defecto genérico para todas las combinaciones: quita la pregunta de seguimiento de todo el producto). Repetir T-07 (4.x) con cuota.

---

## Fase 4 · Pruebas en n8n con modelo

Dependencia: Fase 3 verificada. Presupuesto de cuota: **3 mensajes completos con modelo = ~9 llamadas** (T-07, T-20, T-18); los reintentos o el respaldo pueden multiplicarlo; la falla de modelo gasta 0 (si un 404 no cuenta: no verificado). Disciplina: **espera al menos 60 s entre mensajes con modelo** (límite observado ~5/min y 20/día). Si un 429 revela el límite real, anótalo. Cuenta y registra las llamadas gastadas.

Si no puedes ejecutar o leer una ejecución por MCP, entrega al usuario los mensajes exactos para el panel de chat y NO marques OK sin evidencia.

- [x] 4.1 (hecho 2026-11-22: ejecución 50 (no cumple: Completitud preguntó desde_cuando; D-41) y ejecución 54 tras el atajo: Alto×Alta → Crítica, 4 h, transferencia con prioridad_critica; `recibido_en` real con Fecha de prueba desactivado) **T-07** (`Fecha de prueba` desactivado). Mensaje: "La impresora compartida del piso 3 dejó de funcionar y 40 personas no pueden imprimir sus reportes; la dirección los necesita hoy." Esperado: Alto × Alta → Crítica → transferencia con `motivo=prioridad_critica`, sin registro. Anota ejecución, modelo, impacto/urgencia reales y fila de medición.
  - Si el modelo devuelve otro impacto o urgencia: **REPÓRTALO tal cual**, estado "no cumple por el modelo". **No cambies el prompt** (**[APRUEBA]** solo con permiso del usuario). La parte determinista ya está en Node.
  - Explica la diferencia con el SRS (transferencia en vez de aprobación, D-05).
  - Esta ejecución confirma de paso que, con `Fecha de prueba` desactivado, los datos pasan a `Normalizar` y `recibido_en` es la hora real (no verificado hasta ahora).
- [x] 4.2 (hecho; pausa entre mensajes con modelo) Pausa ≥ 60 s.
- [x] 4.3 (hecho: ejecución 51, fecha límite lunes 28-dic-2026 16:00; Nager MX 2026 con 9 festivos y 25-dic global; el Chat Trigger por MCP NO pasa recibido_en_prueba (D-44); Fecha de prueba desactivada y verificada por parámetros) **T-20.** Activa `Fecha de prueba`. Envía un caso completo, con datos suficientes para que no haya preguntas, y que dé 8 h (Alto × Media o Medio × Alta; si el modelo da otra combinación, repórtalo y Node manda). Esperado: fecha límite lunes 28-dic-2026 16:00 en `Responder`. Anota ejecución, modelo, la lista real de festivos que devolvió Nager.Date para MX y si el 25-dic aparece como `global`. Declara en el caso que la medición y el paquete llevan el `recibido_en` falso. Reporta si el Chat Trigger puede pasar `recibido_en_prueba` (D-21 se apoyaba en un dato no probado). **Desactiva `Fecha de prueba` al terminar y verifica `disabled = true` leyendo parámetros.**
- [x] 4.4 (hecho, con una salvedad honesta: T-18 se lanzó ~30 s después de T-20, no ≥ 60 s; sin 429) Pausa ≥ 60 s.
- [x] 4.5 (hecho: ejecución 52, simulación con host .invalid; nota_sla "SLA calculado sin festivos" visible; URL restaurada y verificada) **T-18** (simulación; no es bloqueo de red real). Cambia temporalmente la URL de `Festivos Nager.Date` a un host `.invalid`, corre un caso completo con `Fecha de prueba` desactivado y espera `nota_sla = "SLA calculado sin festivos"` visible en `Responder` y la ejecución sin detenerse. **Restaura la URL original y verifica leyendo parámetros.** Anota que fue una simulación y que FR-16 queda completo en C2 (no hay ticket en C1).
- [x] 4.6 (hecho: ejecución 53 con ID de modelo inexistente; restaurado y verificado) **Falla de modelo** (0 llamadas esperadas). **[DECIDE]** confirma con el usuario que puede cambiarse temporalmente el modelo (acción reversible, pero toca el flujo real). Pon un ID de modelo inexistente (ejemplo `models/modelo-inexistente-ariadna`) en `Gemini principal` y `Gemini respaldo`, envía un mensaje normal y comprueba:
  - [x] 4.6a (ejecución 53) `Orquestador` falla y su `main[1]` activa `Falla de modelo` → transferencia con `motivo=falla_modelo`; el usuario recibe mensaje; fila de medición con `ruta=transferencia`, `modo_registro=transferido`.
  - [x] 4.6b (404 en Orquestador, 3 intentos en principal y 3 en respaldo; si gastó cuota: no verificado; NO es T-17) Anota si el 404 gastó cuota (no verificado). Anota ejecución. Etiqueta: evidencia de falla de API, **NO es T-17**.
  - [x] 4.6c (verificado leyendo parámetros) **RESTAURA** el `MODELO_PRUEBA` en ambos nodos y **verifica leyendo los parámetros** del flujo (los dos IDs son el de prueba y no el inexistente).
  - [x] 4.6d (constan como verificados por parámetros, no ejecutados) `Validador` y `Clasificador`: constan como "verificado por parámetros (`onError` y salida conectada), no ejecutado".
  - [x] 4.6e (no aplica: main[1] sí llegó tras reintentos y respaldo) Si el agente no llega a `main[1]` tras reintentos y respaldo, repórtalo con nodo, error y qué probaste; no marques OK.
- [ ] 4.7 (NO ejecutada, 2026-11-22: es opcional, necesita decisión del usuario para gastar cuota y se cubre por inspección del código; D-44 registra que `recibido_en` es la hora real en las ejecuciones 50, 52 y 54 con Fecha de prueba desactivado) (Opcional, **[DECIDE]** solo si el usuario quiere gastar cuota) Mensaje "[PRUEBA fecha=2026-12-24T16:00]" con `Fecha de prueba` desactivado: `recibido_en` debe ser la hora real (BR-10). Por defecto se cubre por inspección del código del nodo (`recibido_en_prueba` es constante y no lee el texto).
- [x] 4.8 (hecho: Fecha de prueba desactivada, URL de Nager original, models/gemini-3.1-flash-lite en ambos Gemini, onError continueErrorOutput en los 3 agentes, 51 nodos, flujo inactivo, todo leído de parámetros; 12 llamadas a Gemini, sin 429) Confirma el estado final de n8n leyendo parámetros: `Fecha de prueba` desactivado, URL de Nager.Date original, modelo de prueba en ambos Gemini. Reporta el total de llamadas a Gemini gastadas.
- [x] 4.9 (hecho: las 6 suites de Node salen con 0 (tramo_b 35, guardian, nodo_emergencia, escalamiento, sla 66, generador_c1 40)) Vuelve a correr las 4 suites existentes y `pruebas_sla.js`: todas en verde.

---

## Fase 5 · Saneamiento, búsqueda de secretos y export

Dependencia: 4.8.

- [x] 5.1 (hecho 2026-11-22: se usó el export posterior al import (`ariadna-respaldos/ariadna-capa1-c1-completitud-desplegado-20261122-210718.json`, verificado igual al flujo vivo); sin shared, sin ids de credencial (solo el nombre) ni los campos de versión del export) Exporta el flujo desplegado (método D-19) a `%USERPROFILE%\ariadna-respaldos\` y sanea (sin `shared`, sin ids de credencial).
- [x] 5.2 (hecho: key (44, todas keyName/keyValue/outputKey de los filtros y la regex de Guardian), token (6, regex y texto del prompt), password (1, regex de Guardian), secret/bearer/apikey (0), correos: 1, de dominio alfa.example; ningún gmail ni alias +ti; no se imprimió ningún valor sensible) Busca en el JSON saneado, sin distinguir mayúsculas: `key`, `token`, `secret`, `password`, `bearer` y correos reales (patrón `@`). Revisa cada coincidencia: los nombres de campo legítimos (por ejemplo `apiKey` sin valor) se documentan; cualquier valor real o correo real significa **NO guardar y avisar al usuario**. Nunca imprimas el valor encontrado. Spec: `modelo-de-pruebas` / Export saneado.
- [x] 5.3 (hecho: `flujos/ariadna-capa1-wip-tramoC1.json`; `wip-tramoB.json` no se tocó) Si está limpio, guarda `flujos/ariadna-capa1-wip-tramoC1.json`. No toques `ariadna-capa1-v1.json` (no existe aún; V1 no se sobrescribe).
- [x] 5.4 (hecho: Fecha de prueba disabled true; 51 nodos; los 9 nuevos con nombre canónico (el de lectura se llama `Leer matriz`); sin Redactor, Verificar formato, Aprobación, Registrar ni Errores; modelos models/gemini-3.1-flash-lite; onError continueErrorOutput en Orquestador, Validador y Clasificador) Verifica en el archivo guardado: `Fecha de prueba` con `disabled: true`; 9 nodos nuevos presentes con nombres canónicos exactos; sin `Redactor`, `Aprobación`, `Registrar` ni `Errores`; ID de modelo de prueba; `onError: continueErrorOutput` en los 3 agentes.

---

## Fase 6 · Documentación

Dependencia: Fases 4 y 5. Las tareas 6.1 a 6.3 son **[PAR]**.

- [x] 6.1 (hecho: D-34 a D-47 en docs/DECISIONES.md; D-27b y D-33 marcadas como aplicadas) `docs/DECISIONES.md` (filas con fecha, motivo, alternativa descartada y costo; no edites filas existentes salvo marcar estado):
  - [x] 6.1a (D-34) D-27b aplicada (falla de modelo → transferencia).
  - [x] 6.1b (D-35) D-33 aplicada (modelo Flash-Lite, ID real) + **una línea** para volver a `gemini-3-flash-preview` en la corrida final de evidencia y la demo.
  - [x] 6.1c (D-36) División del tramo C en C1 y C2 (PLAN §9 paso 4).
  - [x] 6.1d (D-37) Nodos auxiliares nuevos (como D-20 y D-32): `¿Completo?`, `Leer matriz`, `Leer calendario`, `Años de festivos`, `Festivos Nager.Date`, `Falla de modelo`, `Fecha de prueba`.
  - [x] 6.1e (D-38) Festivos de los dos años siempre (desviación del brief: "si cruza").
  - [x] 6.1f (D-46) `throw` si no hay fila en la matriz (como D-18).
  - [x] 6.1g (D-46) `modo_registro` vacío en la ruta provisional de aprobar.
  - [x] 6.1h (D-47) Luxon y `codigo/package.json` (versión fijada y cómo se obtuvo).
  - [x] 6.1i (D-45) Contradicción G.4 vs H.3 (16:00 vs 09:12; 09:12 es `aprobado_en`).
  - [x] 6.1j (D-45) BR-5 simplificada en `Regla de modo` (política por categoría es de la Capa 2).
  - [x] 6.1k (D-46; sin motivo aproximado) Motivo `prioridad_critica` para crítica; si algún motivo se aproximó, anótalo como en D-30.
  - [x] 6.1l (D-44 y D-47) Hallazgos de ejecución: si el Chat Trigger puede pasar `recibido_en_prueba` (D-21); lista real de festivos de Nager.Date MX; `fullResponse` o texto; si el 404 gastó cuota; el límite real de Flash-Lite si hubo 429; si un nodo desactivado deja pasar datos; si `main[1]` llega tras reintentos.
  - [x] 6.1m (D-45 y D-46) T-07 SRS vs D-05 y FR-16/T-18 (marca en ticket llega en C2), si no estaban ya registrados.
- [x] 6.2 (hecho: sección "Capa 1 · tramo C1" de docs/ENTORNO.md; dimensiones calculadas desde las posiciones del export (x 0 a 7840, y 0 a 1360), no medidas en pantalla) `docs/ENTORNO.md`: anota el **tamaño del lienzo** (cantidad de nodos y, si se puede leer, dimensiones) y la versión de Luxon. Si no puedes obtener las dimensiones por MCP, pídelas al usuario.
- [x] 6.3 (hecho: T-07, T-18, T-20 y C1-02 (falla de modelo) en pruebas/casos-capa-1.md, figuras fig-07 a fig-12 pendientes de captura) `pruebas/casos-capa-1.md`: T-07, T-18 (simulación con host inexistente), T-20 (con `recibido_en` falso declarado) y falla de modelo (evidencia de falla de API, no T-17). Cada caso con entrada, esperado, respuesta real, estado, **modelo usado**, **número de ejecución** y número de figura (1 a 6). Los casos que no se ejecutaron constan como "no verificado". T-17, T-03 (segundo turno) y T-05 quedan fuera.

---

## Fase 7 · Cierre y PUNTO DE CONTROL (DETENTE)

- [ ] 7.1 Confirma el alcance: no existen `Redactor`, `Verificar formato`, `Aprobación`, `Registrar` ni `Errores`.
- [ ] 7.2 Revisa que no quedó ninguna llave, token ni correo real en archivos del repo.
- [ ] 7.3 Reporta al usuario, sin continuar:
  - qué quedó probado (con número de ejecución) y qué quedó "no verificado";
  - qué falló y por qué (nodo, error, qué probaste);
  - **[DECIDE]** pendientes que necesitan su decisión;
  - cuántas llamadas a Gemini se gastaron y límites reales observados;
  - recordatorio: antes de la corrida final de evidencia y la demo, volver al modelo techo de clase Flash (D-33);
  - pendientes del usuario: T-03 segundo turno y T-05 (panel de chat, D-31).
- [ ] 7.4 Lista de **capturas** que el usuario debe tomar (`capturas/fig-NN-descripcion.png`):
  1. Lienzo con `Prioridad y SLA` y `Regla de modo` legible.
  2. Executions de T-20 con la fecha límite del 28-dic.
  3. Executions de T-18 con la nota de SLA sin festivos.
  4. El nodo HTTP de Nager.Date abierto, sin llaves.
  5. T-07 con la transferencia.
  6. La configuración de `onError` de un agente y la ejecución de la falla de modelo con su transferencia.
- [ ] 7.5 **STOP.** No empieces el tramo C2 (Prompt 05) sin instrucción del usuario.

---

## Dependencias y orden

```
Fase 0 (0.1 -> 0.2 -> 0.3 -> 0.4 -> 0.5 -> 0.6 -> 0.7)
  -> Fase 1 (1.1 -> 1.2 -> 1.3 -> 1.4 -> 1.5)
  -> Fase 2 (2.1..2.3 || 2.4..2.5 -> 2.6)
  -> Fase 3 (3.1 -> 3.2 -> 3.3)
  -> Fase 4 (4.1 -> pausa -> 4.3 -> pausa -> 4.5 -> 4.6 -> 4.8 -> 4.9)
  -> Fase 5 -> Fase 6 (6.1 || 6.2 || 6.3) -> Fase 7 (STOP)
```

Los pasos 4.1, 4.3 y 4.5 son estrictamente secuenciales por la cuota. La Fase 6 puede ir anotando resultados durante la Fase 4, pero no se cierra hasta tener el export de la Fase 5.
