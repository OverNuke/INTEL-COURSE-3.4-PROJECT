# Especificación: verificacion-formato

Capacidad NUEVA. Nodo `Verificar formato` (NFR-37, FR-18). Alcance: C2.

## Requirements

### Requirement: Validación determinista
`Verificar formato` DEBE ser una función pura probada en Node (patrón D-24: el mismo archivo corre en n8n). DEBE aceptar solo si `resumen` ≤ 100 caracteres, `descripcion` tiene las 5 líneas rotuladas (Qué ocurre / Dónde / Desde cuándo / Impacto / Ya intentó) y los datos faltantes dicen "No indicado". Si no cumple, DEBE devolver el motivo.

#### Scenario: Salida válida
- GIVEN `{resumen, descripcion}` que cumplen G.2
- WHEN corre la verificación
- THEN el resultado es válido y sigue hacia `Aprobación`

#### Scenario: Salidas inválidas
- GIVEN un resumen de 101 caracteres, o una descripción con 4 líneas, o sin rótulo
- WHEN corre la verificación
- THEN el resultado es inválido con un motivo legible

### Requirement: Un solo reintento con motivo
Si falla la primera verificación, el flujo DEBE volver UNA vez a `Redactor` pasándole el motivo. NO DEBE haber más de un reintento.

#### Scenario: Falla y luego pasa
- GIVEN una primera salida inválida
- WHEN se reintenta con el motivo y la segunda salida es válida
- THEN se usa la segunda salida y no hay borrador por plantilla

### Requirement: Plantilla determinista tras el segundo fallo
Si el reintento también falla, el borrador DEBE armarse con una plantilla determinista sin modelo y la ejecución DEBE anotarlo (campo visible en la ejecución). El borrador resultante DEBE cumplir el mismo formato.

#### Scenario: Dos fallas
- GIVEN dos salidas inválidas seguidas
- WHEN se agota el reintento
- THEN `resumen` y `descripcion` salen de la plantilla, cumplen G.2 y queda anotado "plantilla"
- AND no hay una tercera llamada al modelo

### Requirement: Cobertura de pruebas Node
La suite nueva DEBE incluir salidas válidas e inválidas y DEBE correr sin romper las suites existentes.

#### Scenario: Suite
- GIVEN la suite de `Verificar formato`
- WHEN se ejecuta con Node
- THEN termina en éxito junto con `pruebas_escalamiento`, `pruebas_guardian`, `pruebas_nodo_emergencia`, `pruebas_tramo_b`, `pruebas_sla` y `pruebas_generador_c1`
