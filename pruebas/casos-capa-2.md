# Casos de prueba · Tramo C2 (Redactor, Aprobación, Registrar, Errores)

Todos los casos son sintéticos (BR-12). Las ejecuciones son del 2026-11-23 (hora local) sobre n8n 2.47.7, modelo Gemini con respaldo. **Estado:** `OK`, `FALLA`, `parcial` o `pendiente`. **Figura:** las capturas las toma el usuario desde su pantalla; `pendiente` hasta entonces. Las decisiones relacionadas están en `docs/DECISIONES.md` (D-48 a D-56).

**IDs:** `T-01` y `T-04` son los del anexo E del SRS (`T-01b` es una variante completa de T-01). Los `C2-*` son casos propios de este tramo; no se usaron T-25, T-27 ni T-29 porque en el SRS son otros casos (T-27 es Reasignación, FR-46, no construida).

Flujo desplegado: `Ariadna · Capa 1` (69 nodos) y `Ariadna · Errores` (3 nodos). Exportados en `flujos/ariadna-capa1-v1.json` y `flujos/ariadna-capa1-v1-errores.json`.

## Pruebas en Node (sin n8n)

| Archivo | Resultado |
|---|---|
| `codigo/pruebas_aprobacion_registro.js` | 72 pruebas pasan |
| `codigo/pruebas_errores.js` | 12 pruebas pasan |
| `codigo/pruebas_generador_c2.js` | 31 pruebas pasan |

## Ejecuciones reales

| ID | Tipo | Entrada sintética | Esperado | Respuesta real | Estado | Figura |
|---|---|---|---|---|---|---|
| T-01 (literal) | Normal | "No me conecta la VPN desde casa; sale credenciales inválidas. Laptop con Windows 11, desde las 9:00." | Borrador al agente y, al aprobar, un ticket (FR-20, FR-21, FR-24) | **Ejecución 55.** No llegó al `Redactor`: `Completitud` preguntó "¿Qué tipo de conexión estás utilizando para intentar acceder a la VPN?" porque el catálogo exige `tipo_conexion` y `mensaje_error` para VPN. Comportamiento de C1 (D-56) | parcial | pendiente |
| T-01b | Normal (mensaje completo) | "No me conecta la VPN desde casa por Wi-Fi; sale el error \"credenciales inválidas\". Laptop con Windows 11, desde las 9:00 de hoy. Soy Juan Pérez, mi correo es usuario.demo@alfa.example." | Borrador por modelo, correo de aprobación, y al aprobar: folio `ALFA-TI-2026-000001`, 1 fila en `tickets_remedy`, aviso al usuario | **Ejecución 56.** `Redactor` (1 llamada, 889 tokens), `Verificar formato` válido en el primer intento, correo enviado (texto plano, formato legible según el usuario). El usuario pulsó **Aprobar**: `approved: true`, folio `ALFA-TI-2026-000001`, fila con `aprobador = agente TI ALFA`, `modo_registro = aprobado`, contacto sintético solo en esa fila. Mensaje: "Listo, registré tu solicitud. Folio: ALFA-TI-2026-000001. Prioridad: Alta. Fecha límite de atención: martes 24 de noviembre de 2026 a las 18:00. Un agente de TI la atenderá." `Medición`: `ruta=completo`, `modo_registro=aprobado`, `decision_aprobacion=aprobado`, `estado=registrado` | OK | pendiente |
| C2-PII | Privacidad (BR-9, FR-19) | El mismo de T-01b | Ni nombre ni correo llegan al modelo; el contacto no viaja antes de `Registrar` | **Ejecución 56.** Entrada real del `Redactor`: "Soy [NOMBRE], mi correo es [CORREO]." Sin el contacto del solicitante en ningún campo previo. El `Redactor` conservó `[NOMBRE]` en el Impacto ("Afecta al usuario [NOMBRE]"): cumple la regla 4 del prompt, redacción poco natural (D-56) | OK | pendiente |
| T-04 | Normal, rechazo | "No me conecta la VPN desde la oficina por cable; sale el error \"tiempo de espera agotado\". Laptop con Windows 10, desde las 10:00 de hoy." | Rechazar: 0 filas nuevas en `tickets_remedy`, rechazo con fecha en `registro_solicitudes`, aviso al usuario (FR-22) | **Ejecución 57.** El usuario pulsó **Rechazar**: `approved: false`, `Registrar` no corrió, `tickets_remedy` sigue con 1 fila y no consumió folio. `Medición` (id 47): `modo_registro=rechazado`, `decision_aprobacion=rechazado`, `motivo_rechazo_o_transferencia="rechazado por el agente"`, `estado=rechazado`, `registrado_en` con la hora. Mensaje: "Un agente de TI revisó tu solicitud y no la registró. Si falta algo, envía una nueva solicitud con más detalle y la reviso de nuevo." | OK | pendiente |
| C2-EXP | Sin respuesta (FR-25) | "No me conecta la VPN desde casa por Wi-Fi; sale el error \"certificado no válido\". Laptop con macOS, desde las 11:00 de hoy." | A las 24 h sin respuesta: no se registra, el borrador queda expirado, aviso al usuario | **Ejecución 58, con el plazo de `Aprobación` reducido a 2 minutos (alteración temporal, D-55; luego restaurado a 24 h y verificado).** El vencimiento no devuelve `approved`; `Decisión` → `expirado`. `Registrar` no corrió. `Medición` (id 48): `modo_registro=expirado`, `decision_aprobacion=expirado`, `motivo_rechazo_o_transferencia="sin respuesta en plazo"`, `estado=expirado`. Mensaje: "Tu solicitud sigue en revisión y todavía no tiene folio. Si es urgente, comunícate directamente con la mesa de TI." **No se esperaron las 24 h reales** | parcial | pendiente |
| C2-FMT | Formato inválido (NFR-37, G.2) | "No me conecta la VPN desde casa por Wi-Fi; sale el error \"autenticación fallida\". Laptop con Windows 11, desde las 8:30 de hoy." | `Verificar formato` rechaza, vuelve UNA vez al `Redactor` con el motivo y, si falla otra vez, arma plantilla determinista y lo anota | **Ejecución 65, con un prompt del `Redactor` alterado a propósito (D-55; restaurado).** Intento 1: resumen de 160 caracteres, inválido (supera 100 y no tiene la forma). Reintento con "Corrige el borrador anterior. Motivos: …": 166 caracteres, inválido. `usar_plantilla: true` → `Borrador` con `origen: plantilla` (`[Red y VPN] VPN — No indicado`). El correo lleva "Borrador por plantilla: el Redactor no cumplió G.2". La ejecución 65 quedó esperando aprobación (no se registró ticket) | OK | pendiente |
| C2-ERR | Error no controlado (FR-29) | Mensaje cualquiera con una falla provocada en `Normalizar` (`throw new Error('Prueba de Errores C2 (provocada)')`, copia temporal) | Fila en `errores` con workflow, nodo, mensaje, hora e `id_mensaje`, sin PII ni credenciales | **Ejecuciones 59 (manual): no disparó el flujo de errores. 60 (producción): no disparó porque `Ariadna · Errores` no estaba activo. 61 y 63 (producción, con el flujo de errores activo y el contenedor reiniciado): 2 filas en `errores`** (`workflow = Ariadna · Capa 1`, `nodo = Normalizar`, `mensaje_error = [ejecución N] Prueba de Errores C2 (provocada) [line 1]`, hora). `id_mensaje` vacío porque la falla ocurre antes de crearse. El usuario del chat no recibe respuesta (límite conocido). Ver D-54 | OK | pendiente |
| C2-MAIL-A | Correo HTML de aprobación (D-78) | "No me conecta la VPN desde la oficina por cable; sale el error \"tiempo de espera agotado\". Laptop con Windows 10, desde las 10:00 de hoy." | `Armar correo de aprobación` produce `cuerpo_html` en una línea (referencia hilo+mesa, pastilla de prioridad, botón al chat, tabla con Vence y Recibido, descripción, pie) y `Aprobación` lo envía | **Ejecución 106 (manual, 2026-11-25).** `cuerpo_html` generado sin saltos de línea, con `&quot;` escapado en la descripción y la fecha en zona de México (17:04). `Aprobación` quedó en *Waiting* (sendAndWait enviado, plazo 24 h). **Hallazgo en Gmail:** el `<br>` no sobrevivía al envío y la descripción salía en un solo párrafo; se cambió a un `<div>` por línea y se reenvió (**ejecución 111**, fig-27a/b/c; los botones Rechazar/Aprobar de n8n aparecen debajo del pie). Falta que el usuario pulse Aprobar/Rechazar | parcial | fig-27a, 27b, 27c |
| C2-MAIL-T | Correo HTML de transferencia (D-78) | "La VPN está caída para toda la empresa: nadie puede conectarse... Es urgente y bloquea toda la operación." | Transferencia por prioridad crítica; el correo no lleva contacto ni transcripción; motivo legible en la tabla | **Ejecución 108.** `Armar paquete de transferencia` → motivo "La prioridad resultó crítica y no se automatiza", sin pastilla en el encabezado, `Datos extraídos` en líneas; `Enviar transferencia a TI` devolvió `SENT`. Hallazgo: el resumen se cortaba a media palabra → corregido (corta en palabra y añade …); **Ejecución 112** (fig-28a/b, tras el cambio a `<div>`) y **ejecución 110** con el código corregido (retrasada ~50 s por los reintentos de Gemini): el resumen termina en "…tiempo de espera…" y el envío devolvió `SENT` | OK | fig-28a, 28b |
| C2-MAIL-E | Correo HTML de error (D-78) | Evento simulado del Error Trigger (nodo `Clasificador`, error 429 con un correo dentro del mensaje) con `test_workflow`; Gmail y tablas simulados | El HTML trae tipo, nodo, flujo, hora y botón a la ejecución; no lleva `mensaje_error` | **Ejecución 109 (simulada).** `Preparar error` corrió en el runtime real de n8n: `cuerpo_html` sin el mensaje del sistema; el correo del mensaje quedó como `[CORREO]` solo en `mensaje_error` (tabla `errores`); botón con la URL de la ejecución; hora 17:06. **No se envió un correo real de error** | parcial | fig-29 |
| C2-MAIL-ACC | Mensaje de otra área (límite de área) | "Mi usuario del sistema de nómina está bloqueado..." | No transfiere: el área ACC está fuera de alcance en esta versión | **Ejecución 107.** `Interpretar ruta` → `limite_area`, mensaje "Tu solicitud parece del área Accesos y seguridad..."; no se envió ningún correo. Sirvió para descartar la ruta `categoria_sensible` como prueba de transferencia | OK | pendiente |

## No probado o fuera de alcance

| Elemento | Estado |
|---|---|
| T-22 (concurrencia de folios) | **No probado.** Fuera de alcance, demo secuencial (D-49) |
| Espera real de 24 h en `Aprobación` | **No probado**; solo con 2 minutos (C2-EXP) |
| T-20 (SLA con fecha fija) tras retirar `Fecha de prueba` | **No repetido.** Se probó en C1 (ejecución 51, D-47) con el nodo temporal, que ya no está en el V1 |
| `id_mensaje` en `errores` para una falla tardía | **No verificado** |
| Ruta de falla de modelo (D-34) desde `Redactor` (`onError`) | **No probada** en C2 (el `Redactor` no falló en las ejecuciones) |
| Reasignar (FR-46, Should) | No construido (D-53) |
| Textos de mensajes de C1 contra el v0.8 y tabla `mensajes` (FR-31) | Pendiente de la Capa 2 (D-50) |

## Capturas pendientes (las toma el usuario)

Nombre sugerido `fig-NN-descripcion.png`, desde el lienzo de n8n y *Executions*:

1. Lienzo con el bloque nuevo (`Redactor` → `Verificar formato` → `Aprobación` → `¿Decisión?` → `Registrar`).
2. Ejecución 56 (aprobado) con `Registrar` y la fila de `tickets_remedy`.
3. Ejecución 57 (rechazado), con `Registrar` sin ejecutar.
4. Ejecución 58 (expirado) y la fila de `registro_solicitudes`.
5. Ejecución 65 (reintento y plantilla): nodos `Verificar formato` (dos corridas) y `Borrador`.
6. Tabla `errores` con las 2 filas y el flujo `Ariadna · Errores`.
7. Entrada del `Redactor` en la ejecución 56 (prueba de BR-9).
