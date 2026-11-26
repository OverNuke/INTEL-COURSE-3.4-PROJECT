# Delta para fecha-prueba-temporal

Base: `openspec/changes/ariadna-capa1-tramo-c1/specs/fecha-prueba-temporal/spec.md`. La capacidad se retira en C2. "Salvaguarda de seguridad" (`recibido_en_prueba` no se fija desde el texto, BR-10) no cambia y sigue vigente.

## MODIFIED Requirements

### Requirement: Retiro en V1
El nodo `Fecha de prueba` DEBE retirarse del flujo antes de exportar V1, y el export NO DEBE contenerlo. Si hace falta repetir T-20, DEBE hacerse antes de retirarlo.
(Previously: el nodo era solo de C1, desactivado, y su retiro quedaba fuera de alcance.)

#### Scenario: Nodo ausente en n8n
- GIVEN el flujo final
- WHEN se leen sus nodos
- THEN no existe `Fecha de prueba` y `Entrada (Chat)` conecta con `Normalizar`

#### Scenario: Export V1 sin el nodo
- GIVEN `flujos/ariadna-capa1-v1.json`
- WHEN se busca la cadena "Fecha de prueba"
- THEN no aparece
- AND el número de nodos del export coincide con el de n8n

#### Scenario: Flujo sin el nodo
- GIVEN el nodo retirado
- WHEN se envía un mensaje normal
- THEN `recibido_en` es la hora real

## REMOVED Requirements

### Requirement: Nodo temporal desactivado por defecto
(Reason: el nodo ya no existe en V1.)

### Requirement: T-20 con evidencia de ejecución
(Reason: T-20 quedó probada en C1, ejecución 51; D-44. En V1 no hay forma de fijar la fecha. Nota: el V1 exportado no es idéntico al flujo probado de T-20.)

### Requirement: Registrar si el Chat Trigger pasa `recibido_en_prueba`
(Reason: resuelto en C1, D-44: el Chat Trigger solo pasa `chatInput` y `sessionId`.)

## Pendientes abiertos
- Si queda algún `recibido_en_prueba` residual en `Normalizar` tras retirar el nodo: no verificado.
