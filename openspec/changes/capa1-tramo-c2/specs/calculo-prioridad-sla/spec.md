# Delta para calculo-prioridad-sla

Base: `openspec/changes/ariadna-capa1-tramo-c1/specs/calculo-prioridad-sla/spec.md`. Solo cambia el destino de `nota_sla`; los demás requisitos (matriz, contrato, horas hábiles, fuera de horario, fin de jornada, SLA largo, datos, código probado) NO cambian y no se repiten.

## MODIFIED Requirements

### Requirement: Festivos de Nager.Date con falla tolerada (FR-16)
La llamada HTTP a Nager.Date DEBE ser sin llaves, con timeout corto y `continueOnFail`. Si falla, el nodo DEBE calcular sin festivos y fijar `nota_sla = "SLA calculado sin festivos"`. Si no falla, `nota_sla` DEBE ser cadena vacía. `nota_sla` DEBE llegar al correo de `Aprobación` y a la fila de `tickets_remedy` (cierra FR-16).
(Previously: `nota_sla` solo se mostraba en `Responder` porque en C1 no había ticket.)

#### Scenario: Lista de festivos vacía
- GIVEN `recibido_en` = jueves 2026-12-24 16:00, SLA de 8 h y lista de festivos vacía
- WHEN se calcula
- THEN el 25 cuenta como día hábil y `fecha_limite` = viernes 2026-12-25 16:00

#### Scenario: Nager.Date falla, T-18 completo
- GIVEN que la URL de Nager.Date apunta a un host inexistente (simulación temporal `.invalid`, no un bloqueo de red real)
- WHEN se ejecuta un caso completo hasta el ticket, en ejecución distinta a T-01
- THEN la ejecución no se detiene y `nota_sla = "SLA calculado sin festivos"`
- AND la nota aparece en el correo de aprobación y en la fila de `tickets_remedy`

#### Scenario: Nager.Date responde bien
- GIVEN que Nager.Date devuelve la lista de festivos
- WHEN se calcula
- THEN `nota_sla` es cadena vacía en el correo y en el ticket

#### Scenario: URL restaurada
- GIVEN terminada la prueba T-18
- WHEN se leen los parámetros de `Festivos Nager.Date`
- THEN la URL es la original, no `.invalid`

## Pendientes abiertos
- El v0.8 §2.2 imprime `{nota_sla}` al final de la línea SLA; si va vacía, el formato exacto de la línea no se especifica aquí.
