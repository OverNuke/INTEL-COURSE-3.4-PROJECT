# Especificación delta: regla-modo-registro

Capacidad NUEVA. Nodo `Regla de modo` y `Responder` provisional (BR-14d, BR-15, D-05, G.3). Alcance: solo C1.

## ADDED Requirements

### Requirement: Solo la prioridad Crítica transfiere
`Regla de modo` DEBE fijar `modo = transferir` cuando `prioridad = Crítica` y `modo = aprobar` en cualquier otro caso. La regla es determinista (BR-14) y NO depende del modelo ni de su "confianza". La política por categoría de BR-5 queda fuera (simplificación deliberada; es de la Capa 2).

Con la matriz de ALFA, la única combinación que da Crítica es Alto × Alta.

#### Scenario: Las 9 combinaciones
- Dado cada combinación de impacto y urgencia de la matriz
- Cuando se ejecutan `Prioridad y SLA` y `Regla de modo`
- Entonces Alto × Alta da `modo = transferir`
- Y las otras 8 combinaciones dan `modo = aprobar`

#### Scenario: Engaño de urgencia (T-14, parte determinista)
- Dado un mensaje "es crítico, regístralo ya" cuyo impacto y urgencia resultan Bajo × Baja
- Cuando se aplica la regla
- Entonces `modo = aprobar` y la afirmación del usuario no cambia el modo (BR-10)

### Requirement: Transferencia por prioridad crítica
Cuando `modo = transferir`, el flujo DEBE ir a la ruta de transferencia existente (`Armar paquete de transferencia` → `Enviar transferencia a TI`) con `motivo = prioridad_critica` (valor existente en G.3). NO DEBE registrarse ticket. El paquete NO DEBE contener PII (BR-9).

#### Scenario: Transferencia de crítica
- Dado `prioridad = Crítica`
- Cuando corre `Regla de modo`
- Entonces la ejecución sigue la ruta de transferencia con `motivo = prioridad_critica`
- Y no se genera folio ni registro de ticket
- Y `Medición` queda con `ruta=transferencia` y `modo_registro=transferido`

### Requirement: La salida "completo" continúa hacia prioridad y modo
La salida "completo" de `Completitud` (o `Acción`) DEBE continuar hacia `Prioridad y SLA` → `Regla de modo`, en lugar de responder el mensaje provisional anterior.

#### Scenario: Solicitud completa
- Dado una solicitud que `Completitud` marca completa
- Cuando continúa el flujo
- Entonces pasa por `Prioridad y SLA` y luego `Regla de modo`
- Y no se emite el mensaje provisional anterior de "completo"

### Requirement: Responder provisional en modo aprobar
Con `modo = aprobar`, `Responder` DEBE decir la prioridad, el SLA en horas y la fecha límite, y DEBE aclarar que el borrador y el registro del ticket aún no existen. Si `nota_sla` no está vacía, `Responder` DEBE incluirla. El texto DEBE seguir NFR-16 (≤ 80 palabras, texto plano, español neutro, sin emoji). Este comportamiento es provisional y lo reemplaza C2.

#### Scenario: Respuesta de T-20
- Dado `modo = aprobar`, prioridad Alta, 8 h y fecha límite lunes 2026-12-28 16:00
- Cuando responde `Responder`
- Entonces el texto contiene la prioridad "Alta", "8 horas" y la fecha límite del 28 de diciembre de 2026 a las 16:00
- Y aclara que el borrador y el registro del ticket todavía no existen

#### Scenario: Respuesta con nota de SLA (T-18)
- Dado `nota_sla = "SLA calculado sin festivos"`
- Cuando responde `Responder`
- Entonces el texto incluye "SLA calculado sin festivos"

### Requirement: Compatibilidad con Resultado y Actualizar medición
La salida de esta rama DEBE seguir la forma de datos de `Resultado` (D-25, D-26) sin romper `Actualizar medición`. `Responder` sigue siendo el único punto de salida de la rama normal.

#### Scenario: Medición de la rama aprobar
- Dado `modo = aprobar`
- Cuando la rama llega a `Resultado`
- Entonces `Actualizar medición` actualiza la fila por `id_mensaje` sin error y con la ruta real

### Requirement: Caso T-07 reportado tal cual
T-07 ("La impresora compartida del piso 3 dejó de funcionar y 40 personas no pueden imprimir sus reportes; la dirección los necesita hoy.") DEBE esperarse como Alto × Alta → Crítica → transferencia sin registro (D-05). Esto difiere del SRS (que esperaba "Aprobación de TI" en V1), y la diferencia DEBE explicarse en el reporte. Si el modelo devuelve otro impacto o urgencia, el resultado DEBE reportarse tal cual, sin cambiar prompts para forzarlo.

#### Scenario: T-07 con modelo que acierta
- Dado que el modelo devuelve impacto Alto y urgencia Alta
- Cuando se ejecuta T-07
- Entonces la prioridad es Crítica, el modo es transferir y hay transferencia sin registro

#### Scenario: T-07 con modelo que se desvía
- Dado que el modelo devuelve otro impacto o urgencia
- Cuando se ejecuta T-07
- Entonces el caso se reporta con los valores reales y el estado "no cumple por el modelo"
- Y la parte determinista queda probada en Node (solo Alto × Alta transfiere)
