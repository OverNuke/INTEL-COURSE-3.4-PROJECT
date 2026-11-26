# Decisiones abiertas · Ariadna (D-02 a D-21)

**Cómo responder:** marca una opción con `[x]` y, si quieres, escribe una nota en "Tu comentario". Si no cambias nada, mi recomendación se queda. Al terminar, avísame y actualizo `docs/DECISIONES.md`.

Estado tomado de `docs/DECISIONES.md` (2026-11-20).

---

## Bloque A · Decisiones que siguen abiertas

### D-02 · Preguntas de seguimiento
**Qué es:** cuando falta información, Ariadna pregunta. Se resuelve con un ciclo dentro de una sola ejecución, usando el nodo Chat en modo "Send and Wait".
**Costo:** si el usuario cierra la pestaña, la ejecución queda colgada. No sirve tal cual con Gmail (Capa 2).
**Alternativa:** una ejecución por mensaje y una tabla de estado. Es más robusta, pero más compleja.

- [ ] **Mantener el ciclo con Send and Wait en la Capa 1 y revisar en la Capa 2 (recomendado)**
- [x] Usar la tabla de estado desde ahora
- Tu comentario:

### D-03 · Qué es irreversible y quién aprueba
**Qué es:** registrar el ticket (folio + SLA) es lo irreversible. Lo aprueba el agente de TI por un enlace en Gmail, no el solicitante.
**Costo:** el enlace apunta a `localhost`, así que solo funciona desde tu equipo. Para la demo está bien.
**Alternativa:** aprobar con botones en el Chat. El solicitante se aprobaría a sí mismo, lo que rompe el sentido de la aprobación.

- [x ] **Confirmar (recomendado)**
- [ ] Cambiar a botones en el Chat
- **Pregunta:** ¿qué buzón recibe las aprobaciones? ¿El mismo Gmail que conectaste? Respuesta:Lo recibe el mismo Gmail que conecté, pero no lo escribo en archivos del repo.
- Tu comentario:

### D-04 · Errores en la Capa 1
**Qué es:** Retry (3 intentos, 5 s) + modelo de respaldo + registro en la tabla `errores`.
**Costo:** no cumple FR-27 (esperas de 10/30/60 s) hasta la Capa 2. Hay que declararlo en el reporte.
**Alternativa:** un ciclo Wait + Code desde ahora. Más trabajo ahora, y la Capa 2 lo pide de todos modos.

- [ x] **Confirmar y declarar la brecha de FR-27 en el reporte (recomendado)**
- [ ] Construir el ciclo Wait + Code ya
- **Pregunta:** ¿ya existe la credencial "Gemini respaldo"? Respuesta:
- Tu comentario:

### D-05 · Prioridad crítica
**Qué es:** si la matriz da prioridad Crítica, se transfiere a una persona y no se registra (BR-14d). Esto contradice el esperado de T-07 en el SRS, que decía aprobación normal.
**Costo:** el reporte debe explicar por qué T-07 difiere del SRS. En `casos-capa-1.md` ya lo ajusté.
**Alternativa:** aprobación normal también para críticas. Contradice una regla del SRS.

- [x ] **Confirmar (recomendado)**
- [ ] Aprobación normal
- Tu comentario:

### D-06 · Impacto y urgencia desconocidos
**Qué es:** el modelo puede devolver `null` en impacto o urgencia. `Completitud` pregunta en vez de adivinar.
**Costo:** puede gastar una de las 3 preguntas permitidas.
**Alternativa:** valor por defecto "Medio". Es más rápido, pero inventa un dato y la prioridad deja de ser fiable (BR-3).

- [x ] **Confirmar (recomendado)**
- [ ] Usar "Medio" por defecto
- Tu comentario:

### D-07 · T-16 (vacío o solo emojis) lo resuelve `Guardian`
**Qué es:** menos de 3 letras → respuesta fija, sin llamar al modelo. Ya aplicada y probada (ejecuciones 13 y 14).
**Costo:** un texto con letras pero sin sentido sí pasa al modelo.
**Nota:** el SRS pide "1 pregunta" y mi respuesta es una instrucción ("Escribe con tus palabras…"). ¿La cambio a pregunta?

- [x ] **Confirmar D-07 (recomendado)**
- [ x] Reformular el mensaje como pregunta ("¿Qué problema tienes?") (recomendado, es un cambio de una línea)
- [ ] Devolver T-16 al `Orquestador`
- Tu comentario:

### D-21 · T-20 (cálculo del SLA con una fecha de prueba)
**Qué es:** `Normalizar` acepta `recibido_en_prueba`, pero el Chat Trigger no lo pasa. Sin eso, no se puede probar el caso del 24-dic con festivo.
**Opciones:**
- [x ] **A. Probar la función de SLA con pruebas en Node (como las de `codigo/`) y además hacer una ejecución real con la fecha fijada en un nodo de prueba claramente marcado, que se retira en V1 (recomendado)**
- [ ] B. Aceptar una etiqueta en el mensaje (`[PRUEBA fecha=…]`). **No lo recomiendo:** es una instrucción dentro del mensaje del usuario y roza BR-10
- [ ] C. Probar T-20 solo con Node y declararlo como limitación
- Tu comentario:

---

## Bloque B · Decisiones ya aplicadas: solo necesito tu visto bueno

Si todas están bien, marca la casilla de abajo. Si alguna no, escribe su ID.

| ID | Resumen | Lo que más pesa |
|---|---|---|
| D-12 | "T-32" es el texto de la línea de producción; el del simulacro es el control T-32b | Dos controles en vez de uno |
| D-13 | `Medición` va antes de los nodos Chat | La fila registra la ruta decidida, no que el mensaje se entregue |
| D-14 | Emergencia > bloqueado > vacío | Alguien puede disparar un correo a TI metiendo "fuego" en un mensaje de ataque |
| D-15 | Orden de enmascarado a prueba de colisiones | Ninguno |
| D-16 | "llama ahora al 911 y a la ext. 100" | Una palabra distinta del SRS |
| D-17 | Si falla el correo en emergencia, el mensaje al usuario lo dice | El fallo solo se ve en la ejecución hasta que exista `Errores` |
| D-18 | `Evaluar emergencia` falla con error si no hay fila EM-1 | El flujo se detiene hasta corregir la tabla |
| D-19 | El export en `flujos/` va sin el bloque `shared` ni credenciales | La importación pide reasignar Gmail |
| D-20 | 9 nodos auxiliares fuera de la lista canónica | El reporte debe explicarlos |

- [x ] **Doy el visto bueno a D-12 a D-20 (recomendado)**
- Excepciones o comentarios:

---

## Bloque C · Pendientes de orden (no son decisiones del SRS)

1. **Numeración rota:** `ENTORNO.md` cita D-08, D-09, D-10 y D-11 (renombre de columna `mesa`, columna `estado`, ubicación del SRS, `errores` sin `empresa_id`), pero **no están en `DECISIONES.md`**. Además, `ENTORNO.md` usa "D-07" para algo distinto (el compose). Las agrego a la tabla y renumero la del compose.
   - [x ] Hazlo (recomendado)
2. **Versión de n8n:** ¿fijo `:2.47.7` en `docker-compose.yml`? (el compose no gestiona el contenedor actual)
   - [x ] Sí (recomendado)  [ ] No
3. **SRS:** ¿lo muevo a `docs/` como pide `CLAUDE.md`?
   - [ x] Sí (recomendado)  [ ] No
4. **Correo de emergencia:** con Gmail ya conectado, reprobaré T-09 a T-09e. Para eso necesito que pongas **tú, solo en n8n**, un destinatario en `mesas` (fila ALFA/TI, columna `contacto`). No lo escribas en archivos del repo.
   - [x ] Listo, ya lo puse

---

## Después de que respondas
1. Actualizo `docs/DECISIONES.md` con tus respuestas.
2. Reprobamos T-09 a T-09e con el correo real y tomamos las capturas.
3. Empezamos el **tramo B** (`Orquestador`, `Validador`, `Clasificador`, `Completitud`) y nos detenemos en el punto de control.
