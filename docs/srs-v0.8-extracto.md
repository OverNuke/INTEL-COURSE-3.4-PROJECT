# Extracto del SRS v0.8 (aprobación, redacción, registro y errores)

**Fuente:** artefacto de Docs "Ariadna — SRS v0.8 y diagramas" (pestaña Requisitos), revisión del 2026-11-22. Este archivo copia solo las partes que necesita el tramo C2. **Donde difiera del SRS v0.7 (`srs-ariadna-borrador-v0.7.md`), manda este extracto** (v0.8 es la línea base de construcción). El resto del v0.8 (reglas BR, NFR, riesgos) no se copió; consúltalo en el v0.7 salvo que se indique.

**Limitaciones de esta copia:** el texto salió de una conversión automática del documento; las tablas se leen como celdas separadas por " | ". La plantilla del correo (2.2) es un bloque de código y se reinsertó tal cual. Si algo parece cortado o contradictorio, anótalo en DECISIONES y pregúntame; no lo rellenes.

Los mensajes fijos de 2.3 y 2.4 viven en una tabla `mensajes` según el v0.8 (FR-31, A29). **En C2 no se crea esa tabla** (ver DECISIONES, propuesta): los textos nuevos van en un solo nodo Code.

---

## Sección 2 · 2. Aprobación: redacción final [NEW]
El agente de TI recibe un correo con el borrador completo y elige Aprobar o Rechazar; sin su respuesta no hay folio ni ticket. Registrar es la única acción irreversible del flujo (D-03), por eso es el único paso que espera a una persona. La emergencia y la transferencia no esperan aprobación.
2.1 Reglas del paso
Solo se pide aprobación cuando el modo de registro es "aprobar" y la prioridad no es crítica (FR-20, D-05).

Se usa Gmail "Send and wait for response" con las opciones Aprobar y Rechazar, y un plazo de espera de 24 horas (FR-25).

Aprueba el agente de la mesa, no el solicitante (D-03).

El correo lo arma una plantilla con los campos ya calculados; ningún modelo lo reescribe.

El correo solo lleva texto enmascarado. El contacto del solicitante no viaja en él y se agrega al registrar el ticket (BR-9).

Reasignar (FR-46, Should): si el formulario personalizado de "Send and wait" permite una lista de áreas, se agrega esa tercera opción [VALIDAR]. Si no, el agente usa Rechazar con el motivo "área incorrecta: X".

2.2 Correo al agente de la mesa
```text
Asunto: [Ariadna] Aprobar ticket {EMPRESA}-{MESA} · Prioridad {prioridad} · vence {fecha_limite}

Hola, equipo de {mesa_nombre}:

Ariadna preparó este ticket a partir de un mensaje recibido por {canal}.
Revísalo y elige una opción. No se registra nada hasta que apruebes.

Resumen:    {resumen}
Categoría:  {categoria} / {subcategoria}
Impacto:    {impacto} · Urgencia: {urgencia}  →  Prioridad {prioridad}
SLA:        {sla_horas} h hábiles · vence {fecha_limite} {nota_sla}

Descripción:
{descripcion}

Qué pasa con cada opción
  Aprobar:  se registra con folio y se avisa al solicitante.
  Rechazar: no se registra y se avisa al solicitante.
  Sin respuesta en 24 h: el borrador expira, no se registra y se avisa al solicitante.

Hilo: {id_hilo} · Recibido: {recibido_en}
Los datos personales están enmascarados. Ariadna propone la categoría, el impacto
y la urgencia; la prioridad y la fecha límite salen de la matriz y el calendario de la mesa.

[ Aprobar ]   [ Rechazar ]
```
2.3 Qué recibe el usuario después de la decisión
Cada mensaje usa el mismo canal e hilo de la solicitud, tiene como máximo 80 palabras y no hace más de una pregunta (FR-24).
Situación
 | Mensaje
 | 
Aprobado (V1)
 | "Listo, registré tu solicitud. Folio: {folio}. Prioridad: {prioridad}. Fecha límite de atención: {fecha_limite}. Un agente de TI la atenderá."
 | 
Registrado en automático (V2)
 | "Listo, registré tu solicitud. Folio: {folio}. Prioridad: {prioridad}. Fecha límite de atención: {fecha_limite}. Un agente de TI la revisará."
 | 
Rechazado
 | "Un agente de TI revisó tu solicitud y no la registró. Si falta algo, envía una nueva solicitud con más detalle y la reviso de nuevo."
 | 
Sin respuesta en 24 h
 | "Tu solicitud sigue en revisión y todavía no tiene folio. Si es urgente, comunícate directamente con la mesa de TI."
 | 
Reasignada a otra área
 | "Un agente indicó que tu solicitud corresponde a {area}. La envié a esa área y te contactarán ahí."
 | 
2.4 Otros mensajes fijos al usuario
Los textos viven en la tabla mensajes de la empresa y se pueden cambiar sin tocar el flujo (FR-31). Los de emergencia y escalamiento están definidos en la sección 3.2 del v0.7 y no cambian.
Situación
 | Mensaje
 | 
Pregunta de seguimiento
 | Una sola pregunta corta sobre un campo faltante, por ejemplo: "¿Desde cuándo no puedes conectarte a la VPN?"
 | 
3 preguntas agotadas
 | "No pude reunir todo lo necesario. Pasé tu solicitud a una persona del área con lo que ya me contaste; te contactarán."
 | 
Pidió hablar con una persona
 | "Claro. Pasé tu solicitud a una persona del área; te contactarán."
 | 
Prioridad crítica
 | "Tu solicitud es crítica, así que la pasé de inmediato a una persona de TI. Te contactarán."
 | 
Área distinta de TI (Capa 1)
 | "En esta versión solo atiendo solicitudes de TI. Para este tema comunícate directamente con el área correspondiente."
 | 
Fuera de alcance
 | "No puedo ayudarte con eso. Atiendo incidentes y solicitudes de las áreas de la empresa; si necesitas algo de ese tipo, cuéntame qué ocurre."
 | 
Mensaje bloqueado por el Guardian
 | "No pude procesar ese mensaje. Por favor describe tu problema o solicitud sin incluir contraseñas ni instrucciones para mí."
 | 
Información confidencial
 | "Por favor no compartas datos confidenciales por este canal. Pasé tu solicitud a una persona del área para que te atienda."
 | 
Falla del modelo
 | "Tuve un problema técnico al procesar tu solicitud. Ya avisé a una persona del área para que la revise."
 | 


---

## Sección 4.5 a 4.8 · Requisitos

4.5 Redacción y datos de contacto
ID
 | Requisito
 | Prioridad
 | Notas / aceptación
 | 
FR-18
 | El Redactor deberá producir {resumen, descripcion} con el formato del anexo G.2 a partir de la solicitud clasificada.
 | Must
 | Resumen de hasta 100 caracteres [Categoría] Qué ocurre — dónde; descripción de 5 líneas, con "No indicado" cuando falte un dato. El formato real de Remedy solo se necesita en la Fase 3 (A12).
 | 
FR-19
 | El sistema deberá mantener los datos de contacto del solicitante en un campo separado, sin enviarlos a ningún modelo, y adjuntarlos al ticket al registrarlo.
 | Must
 | BR-9.
 | 
4.6 Política de registro, aprobación y respuesta
ID
 | Requisito
 | Prioridad
 | Notas / aceptación
 | 
FR-32
 | El sistema deberá determinar el modo de registro de cada solicitud (autónomo, aprobación de la mesa o transferencia a persona) consultando politica_autonomia por mesa, categoría y prioridad, con "aprobación de la mesa" como valor por defecto.
 | Must
 | BR-5. Tabla editable (FR-31). En la Capa 1, "Regla de modo" aplica solo: crítica → transferir; el resto → aprobar.
 | 
FR-20
 | Cuando el modo sea "aprobación de la mesa", el sistema deberá enviar al agente de la mesa, por Gmail, el borrador (categoría, impacto, urgencia, prioridad, fecha límite, resumen y descripción) con opciones Aprobar y Rechazar, y pausar el flujo hasta recibir respuesta.
 | Must
 | Gmail "Send and wait for response". Texto y plantilla en la sección 2.2.
 | 
FR-21
 | Cuando el agente apruebe, o cuando el modo sea autónomo, el sistema deberá insertar el ticket en tickets_remedy con folio, id_mensaje, modo de registro y, si hubo aprobación, aprobador y hora.
 | Must
 | BR-5.
 | 
FR-22
 | Cuando el agente rechace, el sistema no deberá registrar el ticket, deberá notificar al usuario y guardar el rechazo con su fecha.
 | Must
 | BR-11. Mensaje en la sección 2.3.
 | 
FR-23
 | El sistema deberá generar el folio {EMPRESA}-{MESA}-{AAAA}-{NNNNNN}, consecutivo por empresa, mesa y año, solo al registrar y sin repetirse aunque dos registros ocurran a la vez, y deberá guardar el tipo (incidente o solicitud) en el campo tipo.
 | Must
 | BR-6, NFR-31. Soporta hasta 999 999 por año y mesa (A14). La prueba de concurrencia (T-22) es de la Capa 4.
 | 
FR-24
 | El sistema deberá responder al usuario por su mismo canal y en el mismo hilo con el folio, la prioridad y el SLA; en modo autónomo, deberá indicar además que un agente revisará el ticket.
 | Must
 | Un Switch por canal. Máximo 80 palabras y una sola pregunta.
 | 
FR-25
 | Si el agente no responde en 24 horas, el sistema deberá avisar al usuario que su solicitud sigue en revisión y marcar el borrador como expirado.
 | Should
 | A13. En n8n es el plazo de espera de "Send and wait".
 | 
FR-33
 | El sistema solo deberá permitir el modo autónomo si se cumplen todas estas condiciones: campos obligatorios completos, categoría del catálogo, categoría del modelo coincidente con la regla de palabras clave del catálogo, prioridad no mayor al umbral de la política y nunca crítica, categoría y área no sensibles, área asignada sin ambigüedad (BR-17), sin bandera del Guardian, sin emergencia y sin petición de persona.
 | Should
 | Señales deterministas, no la "confianza" del modelo, que en un estudio de 2026 salió mal calibrada (anexo D.4, S3). Si falla una condición, pasa a aprobación o transferencia. Se construye en la Capa 2 (V2).
 | 
FR-36 [CHANGED]
 | Cuando la solicitud caiga fuera de las categorías habituales (sin coincidencia en el catálogo o categoría "Otro") o el área siga ambigua tras la pregunta de FR-42, el sistema deberá mostrar al solicitante un resumen de lo que entendió y esperar su confirmación antes de transferir; si corrige, deberá volver a validar. En los demás casos no se pide confirmación. Una prioridad crítica ya no pide confirmación: se transfiere de inmediato (D-05).
 | Should
 | 🔴 Cambio propuesto: en el v0.7 los críticos también se confirmaban (Q15, Q17). Capa 2.
 | 
FR-38
 | El sistema deberá guardar en cada ticket el modo de registro (autónomo, aprobado, transferido) y la política aplicada.
 | Must
 | Base de NFR-11 y NFR-24.
 | 
4.7 Transferencia a persona y emergencias
ID
 | Requisito
 | Prioridad
 | Notas / aceptación
 | 
FR-34
 | Cuando se cumpla una condición de BR-14, el sistema deberá avisar al usuario de la transferencia y enviar al agente de la mesa un paquete con el contenido del anexo G.3: resumen, campos extraídos, transcripción enmascarada y motivo de la transferencia.
 | Must
 | Mínimo viable en U3: un correo con ese contenido. Incluye la prioridad crítica (D-05): se transfiere sin registrar.
 | 
FR-35
 | Cuando el texto cumpla el criterio EM-1 (riesgo para personas), el sistema no deberá clasificar ni registrar de forma autónoma, deberá responder con la instrucción de emergencia (el 911 por defecto en México y, si existe, el número interno de la empresa) y deberá transferir de inmediato.
 | Must
 | BR-13, BR-15 (no configurable). Mensaje en 3.2; numero_emergencias en empresas (Q14).
 | 

4.8 Robustez, errores y medición
ID
 | Requisito
 | Prioridad
 | Notas / aceptación
 | 
FR-26
 | El sistema deberá garantizar que un mismo id_mensaje genere como máximo un ticket, incluso ante reenvíos, reinicios de n8n o reintentos.
 | Must
 | BR-7. Se construye en la Capa 2; el Chat no reenvía mensajes.
 | 
FR-27 [CHANGED]
 | Ante una respuesta 429 o 5xx de Gemini, el sistema deberá reintentar hasta 3 veces con espera creciente de 10, 30 y 60 s. En la Capa 1 se usa el reintento nativo de n8n (3 intentos, 5 s fijos) más un modelo de respaldo.
 | Must
 | D-04 [Pendiente de confirmar]. El reintento nativo no cumple los 10/30/60 s: es una desviación declarada hasta la Capa 2 (ciclo Wait + Code).
 | 
FR-28
 | Si se agotan los reintentos, el sistema deberá guardar la solicitud en una cola de revisión manual y avisar al agente de la mesa y al usuario.
 | Must
 | Falla recuperada por humano (rúbrica). Es un caso de BR-14(c). La cola manual es de la Capa 2.
 | 
FR-29
 | El sistema deberá registrar cada ejecución fallida en la tabla errores con workflow, nodo, mensaje de error, hora e id_mensaje, sin datos personales ni credenciales.
 | Must
 | Error Trigger.
 | 
FR-30
 | El sistema deberá registrar por solicitud: mesa (área), nivel de configuración del área, canal, ruta, categoría sugerida, categoría final, modo de registro, decisión de aprobación, motivo de rechazo o de transferencia, reasignaciones de área (quién, de qué área a cuál y motivo), número de preguntas de seguimiento y marcas de tiempo de recepción y registro.
 | Must
 | Alimenta G1–G3 y el KPI de la sección 5 del reporte. La medición completa es de la Capa 2.
 | 
4