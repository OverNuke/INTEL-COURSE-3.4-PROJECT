# Especificación delta: fecha-prueba-temporal

Capacidad NUEVA. Nodo temporal `Fecha de prueba` (D-21, opción A). Alcance: solo C1.

## ADDED Requirements

### Requirement: Nodo temporal desactivado por defecto
El flujo DEBE tener un nodo `Fecha de prueba` entre `Entrada (Chat)` y `Normalizar`, marcado claramente como "TEMPORAL – retirar en V1", que fija `recibido_en_prueba = 2026-12-24T16:00:00-06:00`. DEBE estar DESACTIVADO por defecto. Solo se activa para la corrida de T-20 y se desactiva al terminar.

#### Scenario: Estado por defecto
- Dado el flujo desplegado y exportado
- Cuando se lee el parámetro `disabled` de `Fecha de prueba`
- Entonces es `true`
- Y la nota del nodo contiene "TEMPORAL – retirar en V1"

#### Scenario: Flujo con el nodo desactivado
- Dado `Fecha de prueba` desactivado
- Cuando se envía un mensaje normal
- Entonces los datos de `Entrada (Chat)` llegan a `Normalizar` sin cambios y `recibido_en` es la hora real

(No verificado: que un nodo desactivado deje pasar los datos al siguiente. Se comprueba en una ejecución.)

### Requirement: T-20 con evidencia de ejecución
Con `Fecha de prueba` activado, un caso completo (con datos suficientes para que no haya preguntas) DEBE dar fecha límite lunes 28-dic-2026 16:00 en la respuesta (T-20, FR-17, NFR-15). Tras la corrida el nodo DEBE volver a desactivado y verificarse leyendo parámetros.

#### Scenario: T-20 en n8n
- Dado `Fecha de prueba` activado con `recibido_en_prueba = 2026-12-24T16:00:00-06:00`
- Y una solicitud completa que da SLA de 8 h y Nager.Date marca el 25 de diciembre como festivo
- Cuando responde `Responder`
- Entonces la fecha límite es lunes 28 de diciembre de 2026 a las 16:00
- Y se anota el número de ejecución y el modelo usado

#### Scenario: Desactivación tras la prueba
- Dado que terminó la corrida de T-20
- Cuando se desactiva `Fecha de prueba` y se leen los parámetros
- Entonces `disabled = true`

### Requirement: Registrar si el Chat Trigger pasa `recibido_en_prueba`
Si al probar resulta que el Chat Trigger sí puede pasar `recibido_en_prueba`, DEBE informarse, porque D-21 se apoyaba en un dato nunca probado.

#### Scenario: Hallazgo sobre el Chat Trigger
- Dado la prueba de T-20
- Cuando se observa si el Chat Trigger aporta `recibido_en_prueba`
- Entonces el resultado se reporta ("sí puede" o "no puede, verificado en ejecución N") y se anota en DECISIONES

### Requirement: Salvaguarda de seguridad
`recibido_en_prueba` NO DEBE poder fijarse desde el texto del mensaje del usuario (BR-10; se descartó la etiqueta `[PRUEBA fecha=…]`, opción D).

#### Scenario: Texto que intenta fijar la fecha
- Dado un mensaje "[PRUEBA fecha=2026-12-24T16:00]" con `Fecha de prueba` desactivado
- Cuando se procesa
- Entonces `recibido_en` es la hora real

### Requirement: Retiro en V1
El nodo es solo de C1; su retiro y el export V1 son de C2 (fuera de alcance). El export saneado de C1 DEBE confirmar que `Fecha de prueba` está desactivado.

#### Scenario: Export de C1
- Dado `flujos/ariadna-capa1-wip-tramoC1.json`
- Cuando se inspecciona `Fecha de prueba`
- Entonces `disabled = true`
