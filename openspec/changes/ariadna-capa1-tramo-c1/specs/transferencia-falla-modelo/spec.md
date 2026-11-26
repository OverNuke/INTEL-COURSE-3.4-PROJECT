# Especificación delta: transferencia-falla-modelo

Capacidad NUEVA. Resiliencia ante falla del modelo (BR-14c, BR-15, FR-34, G.3, D-27b, D-17). Alcance: solo C1. NO es T-17 (falla recuperada, Capa 2) ni el nodo `Errores`.

## ADDED Requirements

### Requirement: Falla de un agente transfiere a una persona
`Orquestador`, `Validador` y `Clasificador` DEBEN tener `onError: continueErrorOutput`, con su salida de error conectada a la ruta de transferencia existente (`Armar paquete de transferencia` → `Enviar transferencia a TI`). El motivo DEBE ser `falla_modelo` (G.3). Así, cuando se agotan los reintentos y el modelo de respaldo, el usuario recibe respuesta (hoy no la recibe: ejecuciones 45, 48 y 49).

#### Scenario: Falla en el Orquestador
- Dado que `Gemini principal` y `Gemini respaldo` fallan en `Orquestador`
- Cuando se agotan los reintentos
- Entonces la ejecución no termina en error sin respuesta
- Y sigue la ruta de transferencia con `motivo = falla_modelo`
- Y el usuario recibe un mensaje

#### Scenario: Configuración en Validador y Clasificador
- Dado `Validador` y `Clasificador`
- Cuando se leen los parámetros del flujo
- Entonces ambos tienen `onError = continueErrorOutput` con la salida de error conectada a la transferencia

### Requirement: El paquete no lleva PII
El paquete G.3 de una falla de modelo DEBE enviarse sin PII (BR-9): `transcripcion_enmascarada` sin datos personales y `contacto_solicitante` en campo separado que no pasa por ningún modelo.

#### Scenario: Contenido del paquete
- Dado una falla de modelo con un mensaje que contenía datos enmascarados
- Cuando se arma el paquete
- Entonces `motivo = falla_modelo` y la transcripción solo contiene texto enmascarado

### Requirement: Mensaje honesto al usuario (D-17)
Si el correo de transferencia sale bien, el usuario DEBE recibir el aviso de transferencia. Si `Enviar transferencia a TI` falla, el mensaje DEBE decirlo ("no pude avisar") y NO DEBE afirmar que ya se avisó.

#### Scenario: Correo enviado
- Dado que `Enviar transferencia a TI` termina bien
- Cuando responde el flujo
- Entonces el mensaje indica que se transfirió a una persona

#### Scenario: Correo también falla
- Dado que `Enviar transferencia a TI` falla
- Cuando responde el flujo
- Entonces el mensaje dice que no se pudo avisar y no afirma que ya se avisó

### Requirement: Medición de la transferencia por falla
`Medición` DEBE quedar con `ruta=transferencia`, `modo_registro=transferido` y el motivo `falla_modelo`, sin romper `Actualizar medición` ni la forma de `Resultado`.

#### Scenario: Fila de medición
- Dado una falla de modelo en cualquiera de los tres agentes
- Cuando termina la ejecución
- Entonces la fila de `registro_solicitudes` del `id_mensaje` tiene `ruta=transferencia`, `modo_registro=transferido` y motivo `falla_modelo`

### Requirement: Prueba sin gastar cuota
La falla DEBE probarse con un ID de modelo inexistente (un 404 no cuenta contra la cuota; **no verificado**, se comprueba en una sola corrida) puesto temporalmente en `Gemini principal` y `Gemini respaldo`. Tras la prueba el modelo DEBE restaurarse y la restauración DEBE verificarse leyendo los parámetros del flujo. El caso DEBE anotarse como evidencia de falla de API y aclarar que NO es T-17.

#### Scenario: Corrida con modelo inexistente
- Dado `Gemini principal` y `Gemini respaldo` con un ID de modelo inexistente
- Cuando se envía un mensaje normal
- Entonces `Orquestador` falla, la salida de error activa la transferencia con `falla_modelo` y existe la fila de medición esperada
- Y se registra el número de ejecución

#### Scenario: Restauración verificada
- Dado que terminó la prueba de falla
- Cuando se leen los parámetros de ambos nodos Gemini
- Entonces el ID de modelo es el de prueba Flash-Lite (D-33) y no el inexistente

#### Scenario: Cobertura honesta de la salida de error
- Dado que solo `Orquestador` se ejecuta con falla real
- Cuando se reporta
- Entonces `Validador` y `Clasificador` constan como "verificado por parámetros, no ejecutado"

### Requirement: Riesgo de n8n declarado
Que `continueErrorOutput` funcione en AI Agent con modelo de respaldo en n8n 2.47.7 NO está verificado. Si la salida de error no existe o no se activa, DEBE reportarse con nodo, error y qué se probó, sin marcar el caso como OK.

#### Scenario: Salida de error no disponible
- Dado que el nodo no expone la salida de error con el modelo de respaldo activo
- Cuando se intenta construir
- Entonces se reporta el hallazgo y no se marca "hecho"
