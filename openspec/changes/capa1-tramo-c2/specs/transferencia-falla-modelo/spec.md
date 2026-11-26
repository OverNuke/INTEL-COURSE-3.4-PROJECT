# Delta para transferencia-falla-modelo

Base: `openspec/changes/ariadna-capa1-tramo-c1/specs/transferencia-falla-modelo/spec.md`. Sin cambios, y no repetidos: paquete sin PII, mensaje honesto (D-17), medición de la transferencia, prueba sin gastar cuota y riesgo de n8n declarado (aplican igual a `Redactor`).

## MODIFIED Requirements

### Requirement: Falla de un agente transfiere a una persona
`Orquestador`, `Validador`, `Clasificador` y `Redactor` DEBEN tener `onError: continueErrorOutput`, con su salida de error conectada a la ruta de transferencia existente (`Falla de modelo` → `Armar paquete de transferencia` → `Enviar transferencia a TI`). El motivo DEBE ser `falla_modelo` (G.3). El despacho por predecesor (D-39) DEBE reconocer a `Redactor` como predecesor nuevo.
(Previously: solo `Orquestador`, `Validador` y `Clasificador`.)

#### Scenario: Falla en el Orquestador
- GIVEN que `Gemini principal` y `Gemini respaldo` fallan en `Orquestador`
- WHEN se agotan los reintentos
- THEN la ejecución no termina sin respuesta
- AND sigue la ruta de transferencia con `motivo = falla_modelo` y el usuario recibe un mensaje

#### Scenario: Falla en el Redactor
- GIVEN que ambos Gemini fallan en `Redactor`
- WHEN se agotan los reintentos
- THEN sigue la ruta de transferencia con `motivo = falla_modelo`
- AND no se envía correo de `Aprobación` ni se registra ticket

#### Scenario: Configuración de los cuatro agentes
- GIVEN `Orquestador`, `Validador`, `Clasificador` y `Redactor`
- WHEN se leen los parámetros del flujo
- THEN los cuatro tienen `onError = continueErrorOutput` con la salida de error conectada a la transferencia

#### Scenario: Cobertura honesta
- GIVEN que solo se prueba una falla real
- WHEN se reporta
- THEN los agentes no ejecutados constan como "verificado por parámetros, no ejecutado"

## Pendientes abiertos
- Que el despacho de `Falla de modelo` con `Redactor` como predecesor funcione: no verificado; debe probarse (propuesta, riesgo "Media").
- Si la falla ocurre tras reintento de `Verificar formato`, el motivo sigue siendo `falla_modelo`; no se especificó otro.
