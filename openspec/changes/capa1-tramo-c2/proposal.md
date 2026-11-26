# Propuesta: Ariadna Capa 1 · tramo C2 (cerrar V1)

Brief completo y autoritativo: `openspec/changes/capa1-tramo-c2/brief.md`.

## Intención
La rama "aprobar" termina hoy en un `Responder` provisional (D-36): falta poner el registro del ticket detrás de la aprobación humana, registrar las fallas y exportar la V1.

## Alcance
**Dentro:** `Redactor`, `Verificar formato` (1 reintento y luego plantilla), `Aprobación` (24 h), salidas aprobado/rechazado/expirado, `Registrar` con folio, `Responder` (v0.8 §2.3), `Medición`, `Errores`, retirar `Fecha de prueba`, export V1 y regla de autoridad v0.8 en `CLAUDE.md` (y en `AGENTS.md` si es copia).

**Fuera:** V2, `politica_autonomia`, idempotencia, Gmail Trigger, cola manual, espera creciente, tabla `mensajes`, Reasignar (FR-46; se usa Rechazar con "área incorrecta: X"), T-22, T-17, reescribir mensajes existentes (la diferencia con v0.8 §2.4 queda para la Capa 2), responder ante un error no controlado.

## Capacidades
`openspec/specs/` no existe porque C1 no se archivó; los deltas van contra `changes/ariadna-capa1-tramo-c1/specs/`.
**Nuevas:** `redaccion-ticket`, `verificacion-formato`, `aprobacion-humana`, `registro-ticket-folio`, `respuesta-decision`, `registro-errores`.
**Modificadas:** `regla-modo-registro`, `calculo-prioridad-sla` (`nota_sla` en el ticket), `transferencia-falla-modelo` (se suma `Redactor`), `fecha-prueba-temporal` (se retira).

## Enfoque
Funciones puras en `codigo/` probadas en Node y desplegadas por CLI (D-24/D-39), con correo armado por plantilla determinista.

## Hallazgos de datos
- `folios` está vacía en el CSV: hay que crear la fila ALFA/TI/2026 si falta.
- `errores` usa `mensaje_error`, no `mensaje`.
- `tickets_remedy` incluye `empresa_id`, `mesa`, `estado` y `reasignaciones`. `estado` y `politica_aplicada` no tienen origen: los decide el usuario.
- No está definida la columna que marca "expirado" en `registro_solicitudes`.
- `contacto_solicitante` es una constante sintética porque el Chat no trae contacto.

## Contradicciones
| Fuentes | Qué pasa |
|---|---|
| `CLAUDE.md`/`config.yaml` vs brief | Esos archivos dan prioridad al v0.7. `config.yaml` no aparece en el brief: se anota |
| FR-23 vs brief | FR-23 pide no repetir folios en registros simultáneos, pero T-22 queda fuera |

## Riesgos
| Riesgo | Prob. | Mitigación |
|---|---|---|
| Aprobar exige el clic del usuario en un enlace `localhost` | Alta | Detenerse y pedirlo |
| No se sabe dónde llega `Responder` tras reanudar (D-13) | Alta | Leer la ejecución |
| `Responder` y `Actualizar medición` leen `Resultado` por nombre (D-25/26); `Medición` debe ir antes del Chat | Alta | Las 3 salidas alimentan ambos, `Medición` primero |
| `Falla de modelo` despacha por `$prevNode.name` (D-39): `Redactor` es un predecesor nuevo | Media | Extender el despacho y probarlo |
| Que el nodo acepte el texto de §2.2: no verificado | Media | Informar los límites |
| Cuota: 16 llamadas o más | Media | Pausas; contarlas |
| Plazo, URL o falla provocada sin restaurar | Media | Avisar antes; verificar parámetros |

## Reversión
Respaldo crudo (D-43) y comparación con `flujos/ariadna-capa1-wip-tramoC1.json`; reimportar si algo falla y quitar el "Error workflow". `ariadna-capa1-v1.json` no se sobrescribe nunca.

## Criterios de éxito
- [ ] Todas las suites Node en verde.
- [ ] T-01: folio `ALFA-TI-2026-…` en `tickets_remedy`. T-04 y expiración: 0 filas. Fila de `Medición` con aprobado/rechazado/expirado.
- [ ] Plazo restaurado a 24 h, verificado.
- [ ] T-18: `nota_sla` en el ticket y en el correo. `Redactor` sin PII.
- [ ] Fila en `errores` por la falla provocada.
- [ ] Export V1 saneado, sin "Fecha de prueba", con el mismo número de nodos que n8n.
