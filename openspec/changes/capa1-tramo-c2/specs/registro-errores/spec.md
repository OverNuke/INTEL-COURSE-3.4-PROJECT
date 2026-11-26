# Especificación: registro-errores

Capacidad NUEVA. Nodo `Errores` (FR-29). Alcance: C2.

## Requirements

### Requirement: Fila en `errores` por ejecución fallida
Toda ejecución fallida no controlada DEBE dejar una fila en `errores` con workflow, nodo, mensaje de error (columna `mensaje_error`, no `mensaje`), hora e `id_mensaje`. La fila NO DEBE contener datos personales ni credenciales. Si Error Trigger exige un flujo aparte configurado como "Error workflow", DEBE comprobarse en esta versión de n8n y hacerse así solo si es correcto.

#### Scenario: Falla provocada
- GIVEN una falla real inofensiva provocada
- WHEN falla la ejecución
- THEN existe una fila en `errores` con workflow, nodo, `mensaje_error`, hora e `id_mensaje`
- AND el nodo falla en rojo en Executions

#### Scenario: Sin PII ni secretos
- GIVEN una fila de `errores`
- WHEN se inspecciona
- THEN no contiene contacto, llaves, tokens ni correos reales

### Requirement: Falla provocada avisada y restaurada
Antes de provocar la falla DEBE avisarse al usuario. Tras la prueba, el parámetro alterado DEBE restaurarse y verificarse leyendo los parámetros.

#### Scenario: Restauración
- GIVEN terminada la prueba
- WHEN se leen los parámetros alterados
- THEN tienen el valor original

### Requirement: Límite conocido del usuario
En un error no controlado el usuario del chat sigue sin respuesta. Es un límite conocido y NO se resuelve en C2.

#### Scenario: Error no controlado
- GIVEN un error no controlado
- WHEN termina la ejecución
- THEN solo se registra la fila; no se responde al usuario y se reporta como límite

### Requirement: Flujo de errores exportado
Si el manejo vive en un flujo aparte, su export DEBE ir a `flujos/ariadna-capa1-v1-errores.json`, saneado.

#### Scenario: Export
- GIVEN un flujo de errores aparte
- WHEN se exporta
- THEN el archivo no contiene credenciales y el principal lo referencia como "Error workflow"

## Pendientes abiertos
1. Si el Error Trigger funciona sin flujo aparte en n8n 2.47.7: no verificado.
2. Qué `id_mensaje` queda si el fallo ocurre antes de `Normalizar`: no definido.
