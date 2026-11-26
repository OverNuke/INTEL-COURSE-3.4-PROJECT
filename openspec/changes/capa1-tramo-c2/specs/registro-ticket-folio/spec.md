# Especificación: registro-ticket-folio

Capacidad NUEVA. Nodo `Registrar` (FR-19, FR-21, FR-23, FR-38, BR-6, BR-9). Alcance: C2.

## Requirements

### Requirement: Folio consecutivo solo al registrar
El folio DEBE tener la forma `{EMPRESA}-{MESA}-{AAAA}-{NNNNNN}` (ej. `ALFA-TI-2026-000001`), consecutivo por empresa, mesa y año, y generarse SOLO al registrar (BR-6). DEBE leerse `ultimo_consecutivo` de `folios`, sumar 1 y actualizar. Una solicitud rechazada o expirada NO DEBE consumir folio.

#### Scenario: Primer folio del año (T-01)
- GIVEN no existe fila ALFA/TI/2026 en `folios`
- WHEN se aprueba el primer ticket
- THEN se crea la fila con `ultimo_consecutivo` = 1 y el folio es `ALFA-TI-2026-000001`

#### Scenario: Consecutivo siguiente
- GIVEN `ultimo_consecutivo` = 1 para ALFA/TI/2026
- WHEN se aprueba otro ticket
- THEN el folio es `ALFA-TI-2026-000002` y `folios` queda en 2

#### Scenario: Sin folio sin aprobación
- GIVEN un rechazo o una expiración
- WHEN termina la ejecución
- THEN `folios` no cambia

### Requirement: Fila en tickets_remedy
`Registrar` DEBE insertar UNA fila en `tickets_remedy` con las columnas del CSV: folio, tipo (según `tipo_default` del catálogo), resumen, descripción, categoría, subcategoría, impacto, urgencia, prioridad, sla_horas, fecha_limite_sla, nota_sla, canal, id_hilo, id_mensaje, contacto_solicitante, modo_registro=aprobado, politica_aplicada, aprobador, aprobado_en, recibido_en, registrado_en, y las columnas `empresa_id`, `mesa`, `estado` y `reasignaciones` que existen en la tabla.

#### Scenario: Ticket aprobado
- GIVEN un ticket aprobado
- WHEN corre `Registrar`
- THEN hay exactamente 1 fila nueva con `modo_registro = aprobado` y `aprobador = "agente TI ALFA"`

#### Scenario: nota_sla en el ticket (T-18, cierra FR-16)
- GIVEN Nager.Date falló
- WHEN se registra
- THEN `nota_sla` de la fila es "SLA calculado sin festivos"

### Requirement: Contacto solo al registrar (BR-9, FR-19)
`contacto_solicitante` DEBE entrar únicamente en `Registrar`, con el valor sintético `usuario.demo@alfa.example` (el Chat no trae contacto; BR-12).

#### Scenario: Contacto
- GIVEN el ticket registrado
- WHEN se lee la fila
- THEN `contacto_solicitante` es la constante sintética
- AND ningún nodo de modelo ni el correo de aprobación lo recibieron

### Requirement: Concurrencia fuera de alcance
La demo es secuencial. FR-23 pide no repetir folios en registros simultáneos; T-22 queda fuera y DEBE anotarse en `docs/DECISIONES.md`.

#### Scenario: Registro de la limitación
- GIVEN el cierre de C2
- WHEN se revisa `docs/DECISIONES.md`
- THEN consta que T-22 (concurrencia) queda fuera

## Pendientes abiertos (NO son decisiones)
1. Valores de `estado` y `politica_aplicada` en `tickets_remedy`: no tienen origen en las fuentes; los decide el usuario.
2. `folios` está vacía en el CSV: la creación de la fila ALFA/TI/2026 si falta se especifica arriba, pero el valor inicial del contador lo fija el diseño.
3. Valor de `reasignaciones` para un ticket sin reasignar: no definido.
