# Especificación: respuesta-decision

Capacidad NUEVA. Nodo `Responder` en la rama aprobar y `Medición` (FR-24, FR-30, D-25, D-26, v0.8 §2.3). Alcance: C2.

## Requirements

### Requirement: Mensajes del v0.8 §2.3
`Responder` DEBE sustituir el mensaje provisional de C1 en la rama aprobar con los textos nuevos (aprobado, rechazado, sin respuesta) del v0.8 §2.3, en el mismo canal e hilo, máximo 80 palabras y una sola pregunta. Los textos DEBEN vivir en UN solo nodo Code (no se crea la tabla `mensajes`).

#### Scenario: Aprobado
- GIVEN folio `ALFA-TI-2026-000001`, prioridad y fecha límite
- WHEN responde `Responder`
- THEN el texto es "Listo, registré tu solicitud. Folio: {folio}. Prioridad: {prioridad}. Fecha límite de atención: {fecha_limite}. Un agente de TI la atenderá." con valores reales

#### Scenario: Rechazado
- GIVEN una decisión de rechazo
- WHEN responde `Responder`
- THEN el texto es "Un agente de TI revisó tu solicitud y no la registró. Si falta algo, envía una nueva solicitud con más detalle y la reviso de nuevo."

#### Scenario: Sin respuesta en plazo
- GIVEN un borrador expirado
- WHEN responde `Responder`
- THEN el texto es "Tu solicitud sigue en revisión y todavía no tiene folio. Si es urgente, comunícate directamente con la mesa de TI."

#### Scenario: Límites de longitud
- GIVEN cualquiera de los tres textos
- WHEN se cuentan las palabras y los signos de pregunta
- THEN hay ≤ 80 palabras y ≤ 1 pregunta

### Requirement: Mensajes existentes sin cambios
Los mensajes existentes (emergencia, bloqueo, vacío, crítica, falla de modelo, límite de área) NO DEBEN reescribirse. La diferencia de redacción con v0.8 §2.4 y la tabla `mensajes` (FR-31) DEBEN anotarse en `docs/DECISIONES.md` como pendiente de Capa 2.

#### Scenario: Texto de falla de modelo
- GIVEN una falla de modelo
- WHEN responde el flujo
- THEN el texto es el de C1, no el del v0.8 §2.4

### Requirement: Medición y compatibilidad con Resultado
Las tres salidas (aprobado, rechazado, expirado) DEBEN alimentar tanto `Responder` como `Actualizar medición` con la forma de `Resultado` (D-25, D-26). `Medición` DEBE ejecutarse antes del Chat. La fila de `registro_solicitudes` DEBE tener `ruta`, `modo_registro` (aprobado / rechazado / expirado), `decision_aprobacion` y `registrado_en` correctos.

#### Scenario: Fila por cada decisión
- GIVEN una ejecución aprobada, otra rechazada y otra expirada
- WHEN terminan
- THEN cada fila de `registro_solicitudes` tiene su `modo_registro` y `decision_aprobacion`

#### Scenario: Entrega tras reanudar
- GIVEN que el chat ya no estaba conectado al reanudar
- WHEN se lee la ejecución
- THEN se reporta dónde apareció el mensaje final (verificado, no asumido)

## Pendientes abiertos (NO son decisiones)
1. Valores de `decision_aprobacion` y del campo de expirado: ver `aprobacion-humana`.
2. Dónde llega `Responder` tras reanudar (D-13): no verificado.
3. Con `registrado_en` en una fila rechazada o expirada: si queda vacío o con la hora de la decisión, no definido.
