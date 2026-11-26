# PROMPT 05 · Capa 1, tramo C2 (redacción, aprobación, registro, errores y V1)

---

```text
Seguimos con Ariadna. Esta sesión es la Capa 1, TRAMO C2: lo que falta para cerrar V1. Mantén el enfoque sencillo. NO construyas V2, `politica_autonomia`, idempotencia, Gmail Trigger, cola manual ni la espera creciente: eso es la Capa 2.

## Antes de empezar
1. Lee CLAUDE.md, docs/ENTORNO.md, TODAS las filas de docs/DECISIONES.md (en especial D-02, D-13, D-24, D-25, D-26, D-33 a D-47), pruebas/casos-capa-1.md y, sobre todo, **docs/srs-v0.8-extracto.md**. El v0.8 es la línea base de construcción: donde el extracto difiera del v0.7, manda el extracto. Agrega esa regla de autoridad a CLAUDE.md (y a AGENTS.md si es copia).
2. Del v0.7 lee además el anexo G.1 y G.2 (formato del ticket y de la redacción), BR-6, BR-9, BR-11 y NFR-37.
3. Comprueba que el MCP de n8n responde. Si no, dímelo y detente.
4. ANTES de modificar el flujo, exporta su estado actual (método de D-19) y compáralo con flujos/ariadna-capa1-wip-tramoC1.json. Si difieren, guarda el estado actual como ese archivo y avísame. Guarda además un respaldo crudo fuera del repo, como en D-43.
5. Resume en 10 líneas qué vas a construir y qué NO. Después construye.

## Qué construir (nombres EXACTOS de nodo; los auxiliares se registran en DECISIONES como en D-20, D-32 y D-37)

1. `Redactor` (AI Agent, Gemini, con respaldo, onError hacia la ruta de falla de modelo de D-34). Salida `{resumen, descripcion}` con Structured Output Parser, formato del anexo G.2: resumen ≤ 100 caracteres con la forma "[Categoría] Qué ocurre — dónde"; descripción de 5 líneas rotuladas (Qué ocurre / Dónde / Desde cuándo / Impacto / Ya intentó), con "No indicado" cuando falte un dato. Recibe SOLO texto enmascarado y los campos ya extraídos: ni contacto ni PII (BR-9). Comprueba en la entrada del modelo, en una ejecución real, que no hay datos personales.
2. `Verificar formato` (Code, función pura probada en Node, NFR-37): resumen ≤ 100 caracteres, 5 líneas rotuladas, "No indicado" donde falte. Si falla, vuelve UNA vez al `Redactor` con el motivo; si falla otra vez, arma el borrador con una plantilla determinista (sin modelo) y anótalo. Pruebas en Node con salidas válidas e inválidas.
3. `Aprobación` (Gmail "Send and wait for response", modo Aprobar/Rechazar). Destinatario: el contacto de la mesa TI de ALFA leído de `mesas` (ya lo tienes en n8n; no lo imprimas ni lo guardes en archivos). El asunto y el cuerpo salen de la plantilla de la sección 2.2 del extracto, armada por un Code determinista con los campos ya calculados; ningún modelo la reescribe. El correo NO lleva el contacto del solicitante y solo texto enmascarado. Límite de espera: 24 h (FR-25). Si el nodo no permite poner el texto de la plantilla tal cual, dime qué se puede y qué no.
4. Después de la decisión, tres salidas:
   - Aprobado → `Registrar`.
   - Rechazado → NO se inserta nada en `tickets_remedy`; se guarda el rechazo con su fecha en `registro_solicitudes` (`decision_aprobacion`, `motivo_rechazo_o_transferencia`) y se avisa al usuario (FR-22).
   - Sin respuesta en el plazo → no se registra, el borrador queda marcado como expirado en `registro_solicitudes` y se avisa al usuario (FR-25).
5. `Registrar` (Data tables):
   - Folio `{EMPRESA}-{MESA}-{AAAA}-{NNNNNN}` (por ejemplo `ALFA-TI-2026-000001`), consecutivo por empresa, mesa y año, solo al registrar (BR-6). Usa `folios` (lee `ultimo_consecutivo`, suma uno, actualiza) y escribe en el DECISIONES que la concurrencia (T-22) queda fuera: la demo es secuencial.
   - Inserta 1 fila en `tickets_remedy` con las columnas del CSV (folio, tipo según `tipo_default` del catálogo, resumen, descripción, categoría, subcategoría, impacto, urgencia, prioridad, sla_horas, fecha_limite_sla, nota_sla, canal, id_hilo, id_mensaje, contacto_solicitante, modo_registro = aprobado, politica_aplicada, aprobador, aprobado_en, recibido_en, registrado_en). El contacto del solicitante entra AQUÍ, no antes (FR-19): es el sintético `usuario.demo@alfa.example`. `nota_sla` queda en el ticket cuando Nager.Date falló (cierra el "marcar el ticket" de FR-16 que C1 dejó parcial, D-45b).
   - Aprobador: guarda un identificador no sensible (por ejemplo "agente TI ALFA"), no mi correo. Si el nodo de aprobación devuelve la dirección, no la persistas.
6. `Responder`: sustituye el mensaje provisional de C1 en la rama de aprobar. Textos de las secciones 2.3 y 2.4 del extracto: aprobado, rechazado y sin respuesta (nuevos). Máximo 80 palabras y una sola pregunta. Los mensajes que ya existen y funcionan (emergencia, bloqueo, vacío, crítica, falla de modelo, límite de área) NO se reescriben en C2; anota en DECISIONES, como pendiente de la Capa 2, la diferencia de redacción con el v0.8 y la tabla `mensajes` (FR-31). Los textos nuevos van en UN solo nodo Code, no repartidos.
7. `Medición`: la fila de la solicitud queda con `ruta`, `modo_registro` (aprobado / rechazado / expirado), `decision_aprobacion` y `registrado_en` correctos (D-25).
8. `Errores` (FR-29): el Error Trigger de n8n suele vivir en un flujo aparte configurado como "Error workflow" del principal. Compruébalo en esta versión y hazlo así si es lo correcto. Escribe una fila en `errores` con workflow, nodo, mensaje de error, hora e id_mensaje, SIN datos personales ni credenciales. Prueba con una falla real y inofensiva que provoques tú y restaures (dímela antes de provocarla). El usuario del chat sigue sin respuesta en un error no controlado: es el límite conocido, no lo resuelvas aquí.
9. Retira del flujo el nodo temporal `Fecha de prueba` (D-21, D-44) antes de exportar V1. Antes de retirarlo, si necesitas T-20 otra vez, hazlo ahora.

## Pruebas (modelo de prueba, pausas de ≥ 60 s entre mensajes con modelo; todo lo determinista, en Node)
- T-01 (normal, termina en aprobación). Texto base: "No me conecta la VPN desde casa; sale credenciales inválidas. Laptop con Windows 11, desde las 9:00." Si el modelo deja impacto o urgencia en null, `Completitud` preguntará y el MCP no puede continuar la conversación (D-31): en ese caso dime el texto exacto de una variante que ya traiga impacto y urgencia ("solo me afecta a mí y puedo trabajar en la oficina") y anota que es una variante de T-01. Cuando el correo de aprobación esté enviado, DETENTE y dime que abra el correo y pulse Aprobar. Después lee la ejecución y comprueba: una fila nueva en `tickets_remedy` con folio `ALFA-TI-2026-…`, el mensaje al usuario con folio, prioridad y fecha límite, y la fila de `Medición`.
- T-04 (rechazo): otro caso completo; me pides pulsar Rechazar. Esperado: 0 filas nuevas en `tickets_remedy`, mensaje de rechazo, rechazo guardado con fecha. Anota que "mal clasificado a propósito" no se forzó (habría que alterar el prompt del modelo) y que se probó el rechazo.
- Sin respuesta: pon temporalmente el límite de espera en ~2 minutos, corre un caso completo y no respondas. Esperado: mensaje de "sigue en revisión", borrador expirado, 0 filas de ticket. RESTAURA las 24 h y verifica leyendo los parámetros.
- T-18 completo: caso con Nager.Date simulado como fallido (URL temporal con `.invalid`, restaurada después) que llegue hasta el ticket; `nota_sla` visible en la fila de `tickets_remedy` y en el correo de aprobación. Puede ser el mismo caso de T-01 si te conviene, pero la ejecución debe ser distinta.
- `Errores`: la falla provocada deja una fila en `errores`.
- Si una ejecución con Gmail "Send and wait" no puede reanudarse por MCP, dímelo con el error exacto y qué hiciste. Un punto no verificado: dónde aparece el mensaje final si el chat ya no estaba conectado cuando aprobé; compruébalo y repórtalo, no lo asumas.
- Vuelve a correr todas las pruebas de Node (`pruebas_escalamiento`, `pruebas_guardian`, `pruebas_nodo_emergencia`, `pruebas_tramo_b`, `pruebas_sla`, `pruebas_generador_c1` y las nuevas): ninguna debe romperse.
- No marques OK sin evidencia de ejecución y fila de tabla. Cada caso anota el modelo usado y el número de ejecución.

## Entregables
- Flujo V1 funcionando en mi n8n.
- Exportación saneada (método D-19) en **flujos/ariadna-capa1-v1.json**, que desde ahora **no se sobrescribe**. Y el flujo de `Errores` en flujos/ariadna-capa1-v1-errores.json si es un flujo aparte. Antes de guardarlos busca key, token, secret, password, bearer, correos reales y la cadena "Fecha de prueba" (no debe estar). Si hay algo, no los guardes y avísame. Cuenta los nodos del export y compara con n8n.
- pruebas/casos-capa-1.md con T-01, T-04, expiración, T-18 completo y Errores. Verifica que la tabla V1 → V2 de la rúbrica (≥ 5 casos con un engaño, un error de API y una entrada malformada) pueda armarse con T-02/T-03, T-11, T-13, T-16 y T-18 y dime qué le falta.
- docs/DECISIONES.md con lo decidido, las desviaciones y los nodos auxiliares nuevos. docs/ENTORNO.md con el tamaño del lienzo.
- Un resumen de estado de la Capa 1 contra la definición de "hecha" del plan (sección 3), caso por caso: qué quedó OK, parcial o sin verificar.

## Reglas
- No inventes: si algo falla, di qué nodo, qué error y qué probaste.
- No imprimas ni guardes llaves, tokens ni mi correo real, ni en archivos ni en capturas.
- Pregúntame antes de cualquier acción destructiva, de cambiar un prompt de agente o de provocar una falla.
- Al terminar, DETENTE y dime: qué quedó probado, qué falló, qué decisiones necesitas de mí, cuántas llamadas a Gemini gastaste y esta lista de capturas que debo tomar: (1) lienzo completo de V1 legible, (2) prompt de sistema del Orquestador, (3) el correo de aprobación recibido con mi dirección tapada, (4) la configuración del nodo `Aprobación`, (5) Executions de T-01 aprobado con los nodos en verde y la fila nueva en `tickets_remedy`, (6) T-04 rechazado con `tickets_remedy` sin fila nueva, (7) el mensaje de expiración, (8) la ejecución fallida con el nodo en rojo y la fila en `errores`, (9) la configuración del manejo de errores, (10) la tabla `registro_solicitudes` con las filas de medición.
```

---
