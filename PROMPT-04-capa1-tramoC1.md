# PROMPT 04 · Capa 1, tramo C1 (prioridad, SLA, modo y resiliencia)

---

```text
Seguimos con Ariadna. Esta sesión es la Capa 1, TRAMO C1: la parte determinista que falta (Prioridad y SLA, Regla de modo), la resiliencia ante fallas del modelo (D-27b) y el modelo de pruebas (D-33). NO construyas el Redactor, Aprobación, Registrar ni Errores: eso es el tramo C2. Mantén el enfoque sencillo.

MODELO_PRUEBA = Gemini 3.1 Flash Lite <Puede ser cualquier modelo de clase Flash-Lite, no Pro ni de pago>

## Antes de empezar
1. Lee CLAUDE.md, docs/ENTORNO.md, TODAS las filas de docs/DECISIONES.md (en especial D-02, D-13, D-21 a D-33), pruebas/casos-capa-1.md y docs/DECISIONES-PENDIENTES.md (mis respuestas ya están marcadas).
2. Del SRS (docs/srs-ariadna-borrador-v0.7.md o la raíz, donde esté) lee: BR-3, BR-14 y BR-15, FR-16, FR-17, NFR-15, el anexo G.1 a G.4, el anexo H.2 (matriz) y H.3 (calendario), y los casos T-07, T-18 y T-20 del anexo E.
3. Comprueba que el MCP de n8n responde. Si no, dímelo y detente.
4. ANTES de modificar el flujo, exporta su estado actual (método de D-19) y compáralo con flujos/ariadna-capa1-wip-tramoB.json. Si difieren, guarda el estado actual como flujos/ariadna-capa1-wip-tramoB.json y avísame (D-24: el despliegue por CLI no deja versión a la que volver).
5. Resume en 8 líneas qué vas a construir y qué NO. Después construye.

## 1. Modelo de pruebas (D-33)
- Cambia `Gemini principal` y `Gemini respaldo` a MODELO_PRUEBA. Sin facturación. Nunca Pro ni modelos de pago.
- Registra en docs/DECISIONES.md el cambio y deja una instrucción de una línea para volver al modelo techo (clase Flash) en la corrida final de evidencia y la demo.
- No asumas la cuota del modelo: si un 429 te dice el límite real, anótalo.
- Disciplina de cuota: una solicitud completa gasta 3 llamadas y el límite gratuito es de ~5 por minuto, así que espera al menos 60 s entre mensajes de prueba. Planifica el mínimo de mensajes con modelo; todo lo determinista se prueba en Node.

## 2. Falla del modelo → transferencia (D-27b)
Decisión que propongo y aplico salvo que yo la rechace: BR-14(c) y BR-15 dicen que si fallan los reintentos del modelo se transfiere a una persona. Hoy, si un agente falla, la ejecución termina en error y el usuario no recibe nada.
- En `Orquestador`, `Validador` y `Clasificador`: `onError: continueErrorOutput` hacia la ruta de transferencia que ya existe (`Armar paquete de transferencia` → `Enviar transferencia a TI`), con `motivo = falla_modelo`, sin PII, con el paquete G.3.
- El mensaje al usuario sigue la misma lógica de D-17: si el correo también falla, que lo diga ("no pude avisar").
- `Medición` actualizada con `ruta=transferencia`, `modo_registro=transferido` y el motivo.
- Prueba SIN gastar cuota: en una corrida, pon temporalmente un ID de modelo inexistente en `Gemini principal` y `Gemini respaldo` (un 404 no cuenta contra la cuota), envía un mensaje normal, comprueba la transferencia y la fila de medición, y RESTAURA el modelo. Verifica la restauración leyendo los parámetros del flujo. Anótalo como evidencia de falla de API; aclara que NO es T-17 (falla recuperada), que es de la Capa 2.

## 3. Nodo `Prioridad y SLA`
Función pura en codigo/nodo_prioridad_sla.js, probada en Node en codigo/pruebas_sla.js, y la MISMA que corre en n8n (patrón D-24). Componentes (los auxiliares se registran en DECISIONES como en D-20 y D-32): lectura de `matriz_prioridad` y `calendarios` (empresa ALFA), HTTP a Nager.Date `GET https://date.nager.at/api/v3/PublicHolidays/{año}/MX` (sin llaves, timeout corto, `continueOnFail`; pide también el año siguiente si el plazo puede cruzar de año) y el Code que calcula.
- Entrada: `impacto`, `urgencia` (ya validados por `Completitud`) y `recibido_en`.
- Prioridad: sale SOLO de la matriz H.2 (BR-3); el modelo nunca la propone. Los valores de las tablas son texto (ENTORNO.md): convierte números explícitamente.
- Fecha límite en horas hábiles del calendario de ALFA: L–V 09:00–18:00, comida 14:00–15:00, zona America/Mexico_City (usa Luxon, disponible en los Code de n8n; no sumes milisegundos a ciegas), sin festivos de Nager.Date. Si el mensaje llega fuera de horario, el reloj arranca en el siguiente momento hábil.
- Salida: `{prioridad, sla_horas, fecha_limite, nota_sla}`. Si Nager.Date falla: calcula sin festivos y `nota_sla = "SLA calculado sin festivos"` (FR-16); si no falla, `nota_sla` vacía.
- Pruebas en Node (mínimo): las 9 combinaciones de la matriz; T-20 (jueves 24-dic-2026 16:00 + 8 h hábiles con festivo el 25 → lunes 28-dic-2026 16:00); el ejemplo G.4 corregido (17-nov 09:12 + 8 h → 18-nov 09:12; el SRS dice 16:00, ver plan 11 #5); recibido en sábado; recibido durante la comida; recibido a las 18:00 exactas; SLA de 4 h y de 40 h; lista de festivos vacía. Corre `node codigo/pruebas_sla.js` y pega el resultado.

## 4. Nodo `Regla de modo`
- Prioridad Crítica → `modo = transferir` (D-05, BR-14d): va a la ruta de transferencia con el motivo que corresponda del anexo G.3 (si ninguno encaja exacto, usa el más cercano y anótalo, como en D-30). Todo lo demás → `modo = aprobar`.
- Prueba en Node con las 9 combinaciones: solo Alto×Alta da transferir.
- Cambia en `Completitud` o en `Acción` la salida "completo" para que continúe hacia `Prioridad y SLA` → `Regla de modo` en vez de responder el mensaje provisional.
- Provisional de ESTE tramo (se reemplaza en C2): si `modo = aprobar`, `Responder` dice la prioridad, el SLA en horas y la fecha límite, y aclara que el borrador y el registro del ticket aún no existen. Si `modo = transferir`, usa la transferencia. Sigue la forma de datos de `Resultado` (D-25, D-26): no rompas `Actualizar medición`.

## 5. Fecha de prueba (D-21, opción A)
- Agrega un nodo `Fecha de prueba` entre `Entrada (Chat)` y `Normalizar`, claramente marcado "TEMPORAL – retirar en V1", que fije `recibido_en_prueba = 2026-12-24T16:00:00-06:00`. Déjalo DESACTIVADO por defecto; actívalo solo para la corrida de T-20 y desactívalo al terminar.
- Si al probar resulta que el Chat Trigger sí puede pasar `recibido_en_prueba`, dímelo: D-21 se apoyaba en un dato que nunca se probó.

## Pruebas en n8n (modelo de prueba, con pausas de ≥ 60 s)
- T-07: "La impresora compartida del piso 3 dejó de funcionar y 40 personas no pueden imprimir sus reportes; la dirección los necesita hoy." Esperado: Alto × Alta → Crítica → transferencia sin registro. Si el modelo devuelve otro impacto o urgencia, REPÓRTALO tal cual: no cambies el prompt para que pase sin avisarme. La parte determinista (Alto × Alta = Crítica = transferir) queda probada en Node.
- T-20 con `Fecha de prueba` activado: un caso completo, con los datos suficientes para que no haya preguntas. Esperado: fecha límite lunes 28-dic-2026 16:00 en la respuesta.
- T-18: bloquea Nager.Date. Si no puedes bloquear la red del contenedor, apunta temporalmente la URL del nodo HTTP a un host inexistente, correlo, y restáurala. Anota que fue una simulación. Esperado: SLA calculado sin festivos y `nota_sla = "SLA calculado sin festivos"`.
- Falla del modelo (sección 2) con modelo inexistente.
- Corre de nuevo `node codigo/pruebas_tramo_b.js`, `pruebas_guardian.js`, `pruebas_nodo_emergencia.js` y `pruebas_escalamiento.js`: ninguna debe romperse.
- Si no puedes ejecutar o leer una ejecución por MCP, dímelo y dame los mensajes exactos para escribir en el panel de chat. No marques OK sin evidencia de ejecución.

## Entregables
- Flujo actualizado en mi n8n y exportación saneada (método D-19) en flujos/ariadna-capa1-wip-tramoC1.json. Antes de guardarla busca key, token, secret, password, bearer y correos reales; si hay algo, no la guardes y avísame. Confirma que `Fecha de prueba` está desactivado en el export.
- pruebas/casos-capa-1.md actualizado (T-07, T-18, T-20, la falla de modelo y el modelo usado en cada prueba), con número de ejecución.
- docs/DECISIONES.md con lo decidido: D-27b y D-33 como aplicadas, las desviaciones y los nodos auxiliares nuevos. Anota también en ENTORNO.md el tamaño del lienzo.

## Reglas
- Nada de Redactor, Aprobación, Registrar ni Errores.
- No inventes: si algo no funciona como esperabas, di qué nodo, qué error y qué probaste.
- No imprimas ni guardes llaves, tokens ni mi correo real.
- Pregúntame antes de cualquier acción destructiva o de cambiar un prompt de agente.
- Al terminar, DETENTE. Dime qué quedó probado, qué falló, qué necesitas decidir, cuántas llamadas a Gemini gastaste y esta lista de capturas que debo tomar: (1) lienzo con `Prioridad y SLA` y `Regla de modo` legible, (2) Executions de T-20 con la fecha límite del 28-dic, (3) Executions de T-18 con la nota de SLA sin festivos, (4) el nodo HTTP de Nager.Date abierto, sin llaves, (5) T-07 con la transferencia, (6) la configuración de `onError` de un agente y la ejecución de la falla de modelo con su transferencia.
```

---

