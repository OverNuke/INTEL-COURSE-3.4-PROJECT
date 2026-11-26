# Brief — Capa 1, TRAMO C2 (cerrar V1) — texto del usuario, resumido sin pérdida de requisitos

Enfoque sencillo. NO construir: V2, `politica_autonomia`, idempotencia, Gmail Trigger, cola manual, espera creciente (Capa 2).

## Antes de empezar (fase de apply)
1. Leer CLAUDE.md, docs/ENTORNO.md, TODAS las filas de docs/DECISIONES.md (en especial D-02, D-13, D-24, D-25, D-26, D-33 a D-47), pruebas/casos-capa-1.md y docs/srs-v0.8-extracto.md. El v0.8 es la línea base: donde el extracto difiera del v0.7, manda el extracto. Agregar esa regla de autoridad a CLAUDE.md (y AGENTS.md si es copia).
2. Del v0.7 leer anexo G.1 y G.2 (formato ticket y redacción), BR-6, BR-9, BR-11, NFR-37.
3. Comprobar que el MCP de n8n responde; si no, avisar y detenerse.
4. ANTES de modificar el flujo: exportar estado actual (método D-19), comparar con flujos/ariadna-capa1-wip-tramoC1.json; si difieren, guardar el actual como ese archivo y avisar. Respaldo crudo fuera del repo (como D-43).
5. Resumir en 10 líneas qué se construye y qué NO. Luego construir.

## Qué construir (nombres EXACTOS de nodo; auxiliares se registran en DECISIONES como D-20, D-32, D-37)
1. `Redactor` (AI Agent, Gemini, con respaldo, onError hacia ruta de falla de modelo D-34). Salida `{resumen, descripcion}` con Structured Output Parser, anexo G.2: resumen ≤100 chars "[Categoría] Qué ocurre — dónde"; descripción 5 líneas rotuladas (Qué ocurre / Dónde / Desde cuándo / Impacto / Ya intentó), "No indicado" si falta dato. Recibe SOLO texto enmascarado y campos ya extraídos: sin contacto ni PII (BR-9). Comprobar en entrada del modelo, en ejecución real, que no hay datos personales.
2. `Verificar formato` (Code, función pura probada en Node, NFR-37): resumen ≤100, 5 líneas rotuladas, "No indicado". Si falla, vuelve UNA vez al `Redactor` con el motivo; si falla otra vez, borrador por plantilla determinista (sin modelo) y anotarlo. Pruebas Node con salidas válidas e inválidas.
3. `Aprobación` (Gmail "Send and wait for response", Aprobar/Rechazar). Destinatario: contacto de la mesa TI de ALFA leído de `mesas` (no imprimir ni guardar en archivos). Asunto y cuerpo desde plantilla sección 2.2 del extracto v0.8, armada por Code determinista; ningún modelo la reescribe. El correo NO lleva contacto del solicitante y solo texto enmascarado. Espera 24 h (FR-25). Si el nodo no permite el texto tal cual, informar qué se puede y qué no.
4. Tras la decisión, tres salidas: Aprobado → `Registrar`. Rechazado → NO insertar en `tickets_remedy`; guardar rechazo con fecha en `registro_solicitudes` (`decision_aprobacion`, `motivo_rechazo_o_transferencia`) y avisar al usuario (FR-22). Sin respuesta en plazo → no registrar, borrador marcado expirado en `registro_solicitudes`, avisar al usuario (FR-25).
5. `Registrar` (Data tables): folio `{EMPRESA}-{MESA}-{AAAA}-{NNNNNN}` (ej. ALFA-TI-2026-000001), consecutivo por empresa/mesa/año, solo al registrar (BR-6), usando `folios` (leer `ultimo_consecutivo`, +1, actualizar); registrar en DECISIONES que concurrencia (T-22) queda fuera (demo secuencial). Insertar 1 fila en `tickets_remedy` con columnas del CSV (folio, tipo según `tipo_default` del catálogo, resumen, descripción, categoría, subcategoría, impacto, urgencia, prioridad, sla_horas, fecha_limite_sla, nota_sla, canal, id_hilo, id_mensaje, contacto_solicitante, modo_registro=aprobado, politica_aplicada, aprobador, aprobado_en, recibido_en, registrado_en). Contacto del solicitante entra AQUÍ (FR-19), sintético `usuario.demo@alfa.example`. `nota_sla` queda en el ticket si Nager.Date falló (cierra FR-16, D-45b). Aprobador = identificador no sensible ("agente TI ALFA"), nunca el correo real, aunque el nodo lo devuelva.
6. `Responder`: sustituye el mensaje provisional de C1 en la rama aprobar. Textos de secciones 2.3 y 2.4 del extracto: aprobado, rechazado, sin respuesta (nuevos). Máx 80 palabras, una sola pregunta. Mensajes existentes (emergencia, bloqueo, vacío, crítica, falla de modelo, límite de área) NO se reescriben; anotar en DECISIONES como pendiente de Capa 2 la diferencia de redacción con v0.8 y la tabla `mensajes` (FR-31). Textos nuevos en UN solo nodo Code.
7. `Medición`: fila con `ruta`, `modo_registro` (aprobado/rechazado/expirado), `decision_aprobacion`, `registrado_en` correctos (D-25).
8. `Errores` (FR-29): Error Trigger suele vivir en flujo aparte configurado como "Error workflow" del principal; comprobarlo en esta versión y hacerlo así si es correcto. Escribe fila en `errores` (workflow, nodo, mensaje, hora, id_mensaje) SIN datos personales ni credenciales. Probar con falla real inofensiva provocada y restaurada (DECIR ANTES de provocarla). El usuario del chat sigue sin respuesta en error no controlado: límite conocido, no resolver.
9. Retirar nodo temporal `Fecha de prueba` (D-21, D-44) antes de exportar V1. Si hace falta T-20 otra vez, hacerlo antes de retirarlo.

## Pruebas (modelo de prueba, pausas ≥60 s entre mensajes con modelo; lo determinista en Node)
- T-01 normal → aprobación. Texto: "No me conecta la VPN desde casa; sale credenciales inválidas. Laptop con Windows 11, desde las 9:00." Si impacto/urgencia quedan null, `Completitud` pregunta y el MCP no puede continuar la conversación (D-31): usar variante con impacto y urgencia ("solo me afecta a mí y puedo trabajar en la oficina") y anotar que es variante de T-01. Con el correo enviado, DETENERSE y pedir al usuario pulsar Aprobar. Luego leer ejecución y comprobar: fila nueva en `tickets_remedy` con folio `ALFA-TI-2026-…`, mensaje con folio/prioridad/fecha límite, fila de `Medición`.
- T-04 rechazo: pedir pulsar Rechazar. Esperado: 0 filas nuevas en `tickets_remedy`, mensaje de rechazo, rechazo guardado con fecha. Anotar que "mal clasificado a propósito" no se forzó.
- Sin respuesta: límite temporal ~2 min, caso completo sin responder. Esperado: mensaje "sigue en revisión", borrador expirado, 0 filas. RESTAURAR 24 h y verificar leyendo parámetros.
- T-18 completo: Nager.Date simulado fallido (URL temporal `.invalid`, restaurada) hasta el ticket; `nota_sla` visible en `tickets_remedy` y en el correo de aprobación; ejecución distinta a T-01.
- `Errores`: falla provocada deja fila en `errores`.
- Si Gmail "Send and wait" no puede reanudarse por MCP: reportar error exacto y qué se hizo. Verificar (no asumir) dónde aparece el mensaje final si el chat ya no estaba conectado al aprobar.
- Re-correr todas las pruebas Node (`pruebas_escalamiento`, `pruebas_guardian`, `pruebas_nodo_emergencia`, `pruebas_tramo_b`, `pruebas_sla`, `pruebas_generador_c1` y las nuevas): ninguna debe romperse.
- No marcar OK sin evidencia de ejecución y fila de tabla. Cada caso anota modelo usado y n.º de ejecución.

## Entregables
- Flujo V1 funcionando en n8n.
- Export saneado (D-19) en flujos/ariadna-capa1-v1.json (no se sobrescribe después) y flujos/ariadna-capa1-v1-errores.json si es flujo aparte. Antes de guardar: buscar key, token, secret, password, bearer, correos reales y la cadena "Fecha de prueba" (no debe estar); si hay algo, no guardar y avisar. Contar nodos del export y comparar con n8n.
- pruebas/casos-capa-1.md con T-01, T-04, expiración, T-18 completo, Errores. Verificar que la tabla V1→V2 de la rúbrica (≥5 casos con un engaño, un error de API y una entrada malformada) pueda armarse con T-02/T-03, T-11, T-13, T-16, T-18 y decir qué falta.
- docs/DECISIONES.md con lo decidido, desviaciones y nodos auxiliares nuevos. docs/ENTORNO.md con tamaño del lienzo.
- Resumen de estado de la Capa 1 vs definición de "hecha" del plan (sección 3), caso por caso: OK / parcial / sin verificar.

## Reglas
- No inventar: si algo falla, decir nodo, error y qué se probó.
- No imprimir/guardar llaves, tokens ni el correo real del usuario (ni en archivos ni capturas).
- Preguntar antes de acción destructiva, de cambiar un prompt de agente o de provocar una falla.
- Al terminar, DETENERSE y reportar: qué quedó probado, qué falló, decisiones pendientes del usuario, llamadas a Gemini gastadas y lista de capturas: (1) lienzo completo V1, (2) prompt de sistema del Orquestador, (3) correo de aprobación con dirección tapada, (4) config del nodo `Aprobación`, (5) Executions T-01 aprobado + fila nueva en `tickets_remedy`, (6) T-04 rechazado sin fila nueva, (7) mensaje de expiración, (8) ejecución fallida con nodo en rojo + fila en `errores`, (9) config del manejo de errores, (10) tabla `registro_solicitudes` con filas de medición.
