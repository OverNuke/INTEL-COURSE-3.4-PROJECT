# Especificación delta: calculo-prioridad-sla

Capacidad NUEVA. Nodo `Prioridad y SLA` (FR-14 a FR-17, BR-3, NFR-15, anexos H.2 y H.3). Alcance: solo tramo C1.

## ADDED Requirements

### Requirement: Prioridad y horas de SLA salen solo de la matriz
`Prioridad y SLA` DEBE obtener `prioridad` y `sla_horas` exclusivamente de `matriz_prioridad` (empresa ALFA) usando `impacto` y `urgencia`. El modelo NO DEBE proponer ni influir en la prioridad ni en las horas (BR-3). Los valores de las tablas son texto, así que `sla_horas` DEBE convertirse explícitamente a número.

Matriz esperada (H.2, empresa ALFA):

| Impacto \ Urgencia | Alta | Media | Baja |
|---|---|---|---|
| Alto | Crítica · 4 | Alta · 8 | Media · 24 |
| Medio | Alta · 8 | Media · 24 | Baja · 40 |
| Bajo | Media · 24 | Baja · 40 | Baja · 40 |

#### Scenario: Las 9 combinaciones de la matriz
- Dado que `impacto` y `urgencia` ya fueron validados por `Completitud`
- Cuando se calcula cada una de las 9 combinaciones
- Entonces la salida coincide con la tabla anterior y `sla_horas` es de tipo número (no texto)

#### Scenario: El modelo no puede imponer la prioridad
- Dado un mensaje del usuario que pide "regístralo como crítico"
- Cuando se calcula con `impacto=Bajo` y `urgencia=Baja`
- Entonces `prioridad = Baja` y `sla_horas = 40`

### Requirement: Contrato de entrada y salida
La entrada DEBE ser `impacto`, `urgencia` y `recibido_en`. La salida DEBE ser `{prioridad, sla_horas, fecha_limite, nota_sla}`. `fecha_limite` DEBE ser una fecha-hora ISO 8601 con desplazamiento de America/Mexico_City (supuesto de especificación: el SRS no fija el formato; `Responder` la presenta en formato legible).

#### Scenario: Forma de la salida
- Dado `impacto=Medio`, `urgencia=Alta`, `recibido_en=2026-11-18T09:00:00-06:00`
- Cuando se calcula
- Entonces la salida tiene exactamente las claves `prioridad`, `sla_horas`, `fecha_limite`, `nota_sla`
- Y `prioridad = Alta`, `sla_horas = 8`, `fecha_limite = 2026-11-18T18:00:00-06:00` (ver "Fin de jornada exacto")
- Y `nota_sla` es cadena vacía si Nager.Date respondió

### Requirement: Horas hábiles según el calendario de ALFA
La fecha límite DEBE calcularse en horas hábiles del calendario de ALFA (H.3): lunes a viernes, 09:00 a 18:00, comida de 14:00 a 15:00 (no cuenta), zona America/Mexico_City, con 8 horas netas por día. DEBE excluir fines de semana y festivos. El cálculo DEBE usar aritmética de fecha-hora con zona (Luxon), NO sumar milisegundos.

#### Scenario: Mismo día (NFR-15 caso 1)
- Dado `recibido_en` = miércoles 2026-11-18 09:00 y SLA de 4 h
- Cuando se calcula la fecha límite
- Entonces `fecha_limite` = miércoles 2026-11-18 13:00

#### Scenario: Cruzando un fin de semana (NFR-15 caso 2)
- Dado `recibido_en` = viernes 2026-11-27 16:00 y SLA de 8 h
- Cuando se calcula la fecha límite
- Entonces quedan 2 h el viernes y 6 h el lunes (09:00 a 14:00 y 15:00 a 16:00)
- Y `fecha_limite` = lunes 2026-11-30 16:00

#### Scenario: Cruzando un festivo, T-20 (NFR-15 caso 3)
- Dado `recibido_en` = jueves 2026-12-24 16:00, SLA de 8 h y 2026-12-25 en la lista de festivos
- Cuando se calcula la fecha límite
- Entonces quedan 2 h el jueves, el viernes 25 no cuenta y el fin de semana no cuenta
- Y el lunes 28 corren 6 h más
- Y `fecha_limite` = lunes 2026-12-28 16:00

#### Scenario: Ejemplo G.4 corregido
- Dado `recibido_en` = martes 2026-11-17 09:12 y SLA de 8 h (prioridad Alta)
- Cuando se calcula la fecha límite
- Entonces `fecha_limite` = miércoles 2026-11-18 09:12 (4 h 48 min antes de la comida, 3 h después, 12 min al día siguiente)
- Y NO es 16:00 (el valor del SRS G.4 es incorrecto; ver contradicción G.4 vs H.3, PLAN §11 #5)
- Y se aclara que 09:12 es la hora de `aprobado_en` en G.4, no `recibido_en`; la prueba usa 09:12 como entrada solo porque así lo fija el brief

### Requirement: Mensaje recibido fuera de horario
Si `recibido_en` cae fuera de la jornada hábil, el reloj DEBE arrancar en el siguiente momento hábil.

#### Scenario: Recibido en sábado
- Dado `recibido_en` = sábado 2026-11-21 10:00 y SLA de 4 h
- Cuando se calcula
- Entonces el reloj arranca el lunes 2026-11-23 09:00
- Y `fecha_limite` = lunes 2026-11-23 13:00

#### Scenario: Recibido durante la comida
- Dado `recibido_en` = miércoles 2026-11-18 14:30 y SLA de 4 h
- Cuando se calcula
- Entonces el reloj arranca a las 15:00
- Y quedan 3 h ese día (15:00 a 18:00) y 1 h el jueves
- Y `fecha_limite` = jueves 2026-11-19 10:00

#### Scenario: Recibido a las 18:00 exactas
- Dado `recibido_en` = miércoles 2026-11-18 18:00 y SLA de 4 h
- Cuando se calcula
- Entonces 18:00 ya está fuera de la jornada y el reloj arranca el jueves 2026-11-19 09:00
- Y `fecha_limite` = jueves 2026-11-19 13:00

### Requirement: Fin de jornada exacto
Cuando las horas hábiles se agotan exactamente a las 18:00, la fecha límite DEBE ser las 18:00 de ese día (no las 09:00 del día siguiente). Supuesto de especificación: el SRS no lo define; es coherente con "vence a las 16:00" de T-20.

#### Scenario: Se agota justo a las 18:00
- Dado `recibido_en` = miércoles 2026-11-18 09:00 y SLA de 8 h
- Cuando se calcula
- Entonces `fecha_limite` = miércoles 2026-11-18 18:00

### Requirement: SLA largo cruzando de año
Para SLA de 40 h, `Prioridad y SLA` DEBE poder cruzar el cambio de año. Si el plazo puede cruzar de año, DEBE consultarse también el año siguiente en Nager.Date.

#### Scenario: 40 h cruzando el 1 de enero con festivos
- Dado `recibido_en` = lunes 2026-12-28 09:00, SLA de 40 h y festivos que incluyen 2027-01-01
- Cuando se calcula
- Entonces cuentan 28, 29, 30 y 31 de diciembre (32 h), el 1 de enero no cuenta y el fin de semana no cuenta
- Y `fecha_limite` = lunes 2027-01-04 18:00

#### Scenario: Consulta del año siguiente
- Dado `recibido_en` en diciembre con un SLA que puede pasar al año siguiente
- Cuando se consultan festivos
- Entonces se piden los de `{año}` y los de `{año+1}` a `https://date.nager.at/api/v3/PublicHolidays/{año}/MX`

### Requirement: Festivos de Nager.Date con falla tolerada (FR-16)
La llamada HTTP a Nager.Date DEBE ser sin llaves, con timeout corto y `continueOnFail`. Si falla, el nodo DEBE calcular sin festivos y fijar `nota_sla = "SLA calculado sin festivos"`. Si no falla, `nota_sla` DEBE ser cadena vacía.

#### Scenario: Lista de festivos vacía
- Dado `recibido_en` = jueves 2026-12-24 16:00, SLA de 8 h y lista de festivos vacía
- Cuando se calcula
- Entonces el 25 cuenta como día hábil y `fecha_limite` = viernes 2026-12-25 16:00

#### Scenario: Nager.Date falla, T-18
- Dado que la URL de Nager.Date apunta a un host inexistente (simulación; se anota que no es un bloqueo de red real)
- Cuando se ejecuta un caso completo con `Prioridad y SLA`
- Entonces la ejecución no se detiene
- Y `nota_sla = "SLA calculado sin festivos"`
- Y `Responder` muestra esa nota (en C1 no hay ticket; FR-16 queda completo en C2)

#### Scenario: Nager.Date responde bien
- Dado que Nager.Date devuelve la lista de festivos
- Cuando se calcula
- Entonces `nota_sla` es cadena vacía

### Requirement: Datos de las tablas
Las lecturas DEBEN filtrar por `empresa_id = ALFA`. `calendarios` tiene columna `mesa`; `matriz_prioridad` NO tiene columna `mesa`, así que la consulta no DEBE filtrar por ella.

#### Scenario: Filtro de la matriz
- Dado que `matriz_prioridad` no tiene `mesa`
- Cuando se lee la matriz
- Entonces el filtro es solo por `empresa_id` y devuelve las 9 filas de ALFA

### Requirement: Código probado y desplegado igual
La lógica DEBE vivir como función pura en `codigo/nodo_prioridad_sla.js`, probada con `node codigo/pruebas_sla.js`, y ese mismo archivo DEBE ser el que corre en el Code node de n8n (patrón D-24). `pruebas_sla.js` DEBE ejecutarse en Node sin dependencias no instaladas (la forma de obtener Luxon la decide el diseño).

#### Scenario: La suite pasa
- Dado el repositorio sin `package.json`
- Cuando se ejecuta `node codigo/pruebas_sla.js`
- Entonces cubre las 9 combinaciones, mismo día, fin de semana, festivo (T-20), G.4 corregido, sábado, comida, 18:00 exactas, 40 h cruzando año y festivos vacíos
- Y termina en éxito
