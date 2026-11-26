# Delta para regla-modo-registro

Base: `openspec/changes/ariadna-capa1-tramo-c1/specs/regla-modo-registro/spec.md` (no existe `openspec/specs/`). Sin cambios, y por tanto no repetidos: "Solo la prioridad Crítica transfiere", "Transferencia por prioridad crítica", "La salida completo continúa hacia prioridad y modo" y "Caso T-07 reportado tal cual".

## ADDED Requirements

### Requirement: Modo aprobar continúa hacia la redacción
Con `modo = aprobar`, el flujo DEBE continuar hacia `Redactor` → `Verificar formato` → `Aprobación`, ya no hacia `Responder`.

#### Scenario: Aprobar entra a redacción
- GIVEN `modo = aprobar`
- WHEN termina `Regla de modo`
- THEN la ejecución pasa por `Redactor` y no emite mensaje de cierre todavía

## MODIFIED Requirements

### Requirement: Compatibilidad con Resultado y Actualizar medición
La salida de la rama aprobar DEBE seguir la forma de datos de `Resultado` (D-25, D-26) sin romper `Actualizar medición`. `Responder` sigue siendo el único punto de salida de la rama normal; en esta rama lo alimentan las tres salidas de `Aprobación` (aprobado, rechazado, expirado) y `Medición` DEBE ejecutarse antes del Chat.
(Previously: la rama aprobar llegaba a `Resultado` en un solo paso provisional.)

#### Scenario: Medición de la rama aprobar
- GIVEN `modo = aprobar`
- WHEN la rama llega a `Resultado` tras la decisión
- THEN `Actualizar medición` actualiza la fila por `id_mensaje` sin error y con la ruta real
- AND `modo_registro` es aprobado, rechazado o expirado según la decisión

## REMOVED Requirements

### Requirement: Responder provisional en modo aprobar
(Reason: el mensaje provisional "borrador y registro aún no existen" lo reemplazan los textos de `respuesta-decision`; D-36. El escenario T-18 con `nota_sla` pasa al ticket y al correo, ver `calculo-prioridad-sla`.)

## Pendientes abiertos
- `modo_registro` quedaba vacío en la ruta provisional (D-46); en C2 toma aprobado/rechazado/expirado. Su valor para la columna de expirado sigue abierto (ver `aprobacion-humana`).
