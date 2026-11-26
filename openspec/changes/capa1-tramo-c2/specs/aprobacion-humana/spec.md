# Especificación: aprobacion-humana

Capacidad NUEVA. Nodo `Aprobación` y salidas (FR-20, FR-22, FR-25, BR-9, BR-11, v0.8 §2.1 y §2.2). Alcance: C2.

## Requirements

### Requirement: Correo de aprobación por plantilla
`Aprobación` (Gmail "Send and wait for response", opciones Aprobar y Rechazar) DEBE enviar al contacto de la mesa TI de ALFA leído de `mesas`. Asunto y cuerpo DEBEN salir de la plantilla del v0.8 §2.2, armada por un Code determinista; ningún modelo la reescribe. El correo NO DEBE llevar el contacto del solicitante y SOLO texto enmascarado. El correo NO DEBE imprimirse ni guardarse en archivos.

#### Scenario: Contenido del correo (T-01)
- GIVEN un ticket completo con prioridad y fecha límite
- WHEN se arma el correo
- THEN el asunto sigue "[Ariadna] Aprobar ticket {EMPRESA}-{MESA} · Prioridad {prioridad} · vence {fecha_limite}"
- AND el cuerpo contiene resumen, categoría/subcategoría, impacto, urgencia, SLA, descripción, hilo y recibido_en
- AND no contiene contacto del solicitante

#### Scenario: nota_sla en el correo (T-18)
- GIVEN `nota_sla = "SLA calculado sin festivos"`
- WHEN se arma el correo
- THEN la línea SLA incluye esa nota

#### Scenario: Texto no soportado por el nodo
- GIVEN que "Send and wait" no permite el texto exacto de §2.2
- WHEN se configura
- THEN se informa qué se puede y qué no, sin marcar "hecho"

### Requirement: Plazo de 24 horas
La espera DEBE ser de 24 horas en el flujo final. Cualquier plazo reducido para probar la expiración DEBE restaurarse a 24 h y verificarse leyendo los parámetros.

#### Scenario: Plazo restaurado
- GIVEN terminada la prueba de expiración
- WHEN se leen los parámetros de `Aprobación`
- THEN el plazo es 24 h

### Requirement: Tres salidas tras la espera
Tras `Aprobación` DEBEN existir tres salidas: aprobado, rechazado y sin respuesta en plazo. Solo aprobado DEBE continuar hacia `Registrar`.

#### Scenario: Aprobado
- GIVEN el agente pulsa Aprobar
- WHEN reanuda el flujo
- THEN sigue hacia `Registrar`

#### Scenario: Rechazado (T-04)
- GIVEN el agente pulsa Rechazar
- WHEN reanuda el flujo
- THEN NO se inserta fila en `tickets_remedy`
- AND el rechazo queda guardado con fecha en `registro_solicitudes` (`decision_aprobacion`, `motivo_rechazo_o_transferencia`)
- AND se avisa al usuario (FR-22)

#### Scenario: Sin respuesta en plazo
- GIVEN vence el plazo sin respuesta
- WHEN el flujo reanuda
- THEN NO se registra ticket (0 filas)
- AND el borrador queda marcado como expirado en `registro_solicitudes`
- AND se avisa al usuario (FR-25)

### Requirement: Aprobador no sensible
El identificador del aprobador DEBE ser "agente TI ALFA" y NUNCA el correo real, aunque el nodo lo devuelva.

#### Scenario: Aprobador guardado
- GIVEN que el nodo devuelve un correo real
- WHEN se guarda el dato del aprobador
- THEN se guarda "agente TI ALFA"

### Requirement: Reasignación fuera de alcance
No se construye Reasignar (FR-46). Para otra área se usa Rechazar con motivo "área incorrecta: X".

#### Scenario: Área incorrecta
- GIVEN el agente quiere reasignar
- WHEN usa Rechazar con "área incorrecta: X"
- THEN el flujo lo trata como rechazo

## Pendientes abiertos (NO son decisiones)
1. Valores exactos de `decision_aprobacion` y `motivo_rechazo_o_transferencia` para rechazado y expirado: no definidos.
2. Columna que marca "expirado" en `registro_solicitudes`: no definida. El brief (punto 7) lista `modo_registro` con aprobado/rechazado/expirado; la propuesta dice que no hay columna definida. Decide el usuario.
3. Columna que guarda la "fecha" del rechazo: no definida.
4. Dónde reanuda y se entrega el mensaje final si el chat ya no está conectado (D-13): no verificado.
5. Si el MCP puede reanudar "Send and wait": no verificado; si no, la prueba exige el clic manual del usuario en un enlace `localhost`.
