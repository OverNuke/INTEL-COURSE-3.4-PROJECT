# Especificación delta: modelo-de-pruebas

Capacidad NUEVA. Modelo Flash-Lite para pruebas, disciplina de cuota y evidencia (D-33, D-27, D-24, D-19). Alcance: solo C1.

## ADDED Requirements

### Requirement: Modelo de prueba Flash-Lite, nunca de pago
`Gemini principal` y `Gemini respaldo` DEBEN usar el modelo de clase Flash-Lite indicado en MODELO_PRUEBA (Gemini 3.1 Flash Lite; ID exacto por confirmar en AI Studio, no se asume). NO DEBE usarse ningún modelo Pro ni de pago, ni activarse facturación. Temperatura 0 se conserva.

#### Scenario: Cambio aplicado
- Dado el flujo del tramo B con `models/gemini-3-flash-preview`
- Cuando se aplica el cambio
- Entonces ambos nodos Gemini tienen el ID Flash-Lite, verificado leyendo parámetros

#### Scenario: Modelo de pago prohibido
- Dado cualquier prueba del tramo
- Cuando se elige un modelo
- Entonces es de clase Flash-Lite o Flash (techo D-33), nunca Pro

### Requirement: Registro del cambio y reversión
`docs/DECISIONES.md` DEBE registrar el cambio de modelo (D-33 como aplicada) y una instrucción de una línea para volver al modelo techo de clase Flash en la corrida final de evidencia y la demo. Los casos de prueba DEBEN anotar el modelo usado. Los resultados con Flash-Lite NO sirven como evidencia final (D-33).

#### Scenario: Instrucción de reversión
- Dado D-33 aplicada
- Cuando se lee DECISIONES
- Entonces existe una línea con cómo volver a `gemini-3-flash-preview`

#### Scenario: Modelo anotado por caso
- Dado `pruebas/casos-capa-1.md`
- Cuando se revisan T-07, T-18, T-20 y la falla de modelo
- Entonces cada caso tiene modelo usado y número de ejecución

### Requirement: Disciplina de cuota
Entre mensajes de prueba con modelo DEBE haber pausas de al menos 60 s (una solicitud completa gasta 3 llamadas; límite gratuito observado de ~5 por minuto y 20 por día en Flash). Todo lo determinista DEBE probarse en Node. Las pruebas con modelo se limitan a T-07, T-20 y T-18 (~9 llamadas; los reintentos pueden multiplicarlas). Si un 429 revela un límite real, DEBE anotarse.

#### Scenario: Plan mínimo
- Dado el plan de pruebas de C1
- Cuando se cuentan las solicitudes con modelo
- Entonces hay 3 mensajes completos (T-07, T-20, T-18) y el reporte final informa cuántas llamadas a Gemini se gastaron

#### Scenario: Cuota de Flash-Lite no verificada o conexión caída
- Dado que antes de construir no se puede confirmar la cuota de Flash-Lite o el MCP de n8n no responde
- Cuando se intenta empezar
- Entonces se informa y el trabajo se detiene

### Requirement: Respaldo previo y comparación del flujo
Antes de modificar el flujo, DEBE exportarse su estado actual (método D-19) y compararse con `flujos/ariadna-capa1-wip-tramoB.json`. Si difieren, el estado actual DEBE guardarse como ese archivo y avisarse (D-24: el despliegue por CLI no deja versión a la que volver).

#### Scenario: Estado idéntico
- Dado el flujo desplegado igual al archivo
- Cuando se compara
- Entonces no se sobrescribe nada

#### Scenario: Estado distinto
- Dado diferencias entre el flujo y `ariadna-capa1-wip-tramoB.json`
- Cuando se detectan
- Entonces se guarda el estado actual en ese archivo y se avisa

### Requirement: Export saneado
El export DEBE guardarse en `flujos/ariadna-capa1-wip-tramoC1.json` por el método D-19 (sin bloque `shared`, sin ids de credencial). Antes de guardarlo DEBE buscarse `key`, `token`, `secret`, `password`, `bearer` y correos reales; si hay algo, NO se guarda y se avisa. El export NO es V1: el JSON de V1 no existe aún y no se sobrescribe.

#### Scenario: Export limpio
- Dado el export del flujo
- Cuando se buscan los términos sensibles
- Entonces no hay coincidencias y se guarda el archivo

#### Scenario: Export con hallazgo
- Dado una coincidencia con un correo real o un secreto
- Cuando se detecta
- Entonces no se guarda y se avisa al usuario

### Requirement: Pruebas existentes y evidencia verificable
Las 4 suites existentes (`pruebas_tramo_b.js`, `pruebas_guardian.js`, `pruebas_nodo_emergencia.js`, `pruebas_escalamiento.js`) DEBEN seguir en verde. NO se marca OK ningún caso sin evidencia de ejecución; si no se puede ejecutar o leer una ejecución por MCP, se entregan los mensajes exactos para el panel de chat. No verificado se reporta como "no verificado".

#### Scenario: Regresión
- Dado el código nuevo de C1
- Cuando se corren las 4 suites existentes
- Entonces todas pasan

#### Scenario: Sin ejecución, sin OK
- Dado que no se puede leer una ejecución por MCP
- Cuando se reporta el caso
- Entonces no se marca OK y se entregan los mensajes exactos para el chat

### Requirement: Casos documentados
`pruebas/casos-capa-1.md` DEBE incluir T-07, T-18 (simulación con host inexistente, anotada como tal), T-20 y la falla de modelo (evidencia de falla de API, no T-17), cada uno con entrada, esperado, respuesta real, estado, modelo, número de ejecución y número de figura. T-17, T-03 (segundo turno) y T-05 quedan fuera de C1.

#### Scenario: Reporte de T-07
- Dado la ejecución de T-07
- Cuando se documenta
- Entonces consta la diferencia con el SRS (transferencia en vez de aprobación, D-05)

#### Scenario: Alcance
- Dado el tramo C1
- Cuando se revisa lo construido
- Entonces no existen `Redactor`, `Verificar formato`, `Aprobación`, `Registrar` ni `Errores`

### Requirement: Registro de decisiones del tramo
`docs/DECISIONES.md` DEBE registrar: D-27b y D-33 como aplicadas, la división C1/C2 (PLAN §9 paso 4), los nodos auxiliares nuevos (como D-20 y D-32), el motivo `prioridad_critica` para crítica y la contradicción G.4 vs H.3. `docs/ENTORNO.md` DEBE anotar el tamaño del lienzo.

#### Scenario: Decisiones completas
- Dado el cierre de C1
- Cuando se revisa DECISIONES
- Entonces existen filas con fecha, motivo, alternativa descartada y costo para cada punto anterior
