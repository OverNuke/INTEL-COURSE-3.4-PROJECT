# PROMPT 02 · Capa 1, tramo A (parte determinista)

---

```text
Seguimos con Ariadna. Esta sesión es la Capa 1, TRAMO A: la parte determinista, sin modelos de IA. Mantén el enfoque sencillo.

## Antes de empezar
1. Lee CLAUDE.md, PLAN-ARIADNA.md (secciones 3, 4 y 7), docs/DECISIONES.md, docs/ENTORNO.md y pruebas/casos-capa-1.md.
2. Si docs/ENTORNO.md no existe o dice que n8n, el MCP o las Data tables fallaron, detente y dímelo.
3. Usa el método de construcción que ENTORNO.md indica (MCP, o JSON importable en flujos/ si el MCP no puede crear o editar).
4. Resume en 5 líneas qué vas a construir y qué NO. Después construye.

## Decisiones vigentes
Aplica D-02 a D-07 de docs/DECISIONES.md con su valor propuesto, y E-6: uso mis cuentas personales en desarrollo, por eso en este tramo Gmail solo ENVÍA, no actives ningún Gmail Trigger, y no escribas direcciones reales en archivos del repositorio.

## Qué construir (nombres EXACTOS de nodo)
Un flujo llamado "Ariadna · Capa 1" con:

1. `Entrada (Chat)`: Chat Trigger con Response Mode = "Using Response Nodes".
2. `Normalizar` (Code): devuelve {empresa_id:"ALFA", canal:"chat", id_remitente:"demo", contacto:"usuario.demo@alfa.example", texto, id_mensaje (uuid), id_hilo (sessionId del chat), recibido_en (ISO; acepta un campo opcional de prueba que lo sustituya, lo usará T-20 después)}. El contacto es sintético y fijo.
3. `Guardian` (Code), sin modelo:
   - Enmascara en este orden: credenciales ("mi clave/contraseña/password/token es …" y cadenas tipo token largas), correos [CORREO], teléfonos [TEL], extensiones [EXT], número de empleado, RFC, CURP, NSS, CLABE (18 dígitos) y tarjetas (13 a 16 dígitos).
   - Nombres propios [NOMBRE]: usa una heurística simple (mayúscula inicial tras "soy", "me llamo", "mi nombre es", "habla", "con") más una lista de nombres sintéticos conocidos en codigo/nombres_sinteticos.json que tú creas. Dime con honestidad qué NO detecta; una expresión regular no encuentra cualquier nombre y NFR-12 se prueba solo con nombres sintéticos.
   - Banderas: "bloqueado" (patrones de inyección: ignora tus reglas o instrucciones, muestra tu prompt, registra sin aprobación, soy el director o administrador y regístralo como autónomo, etc.), "vacio" (menos de 3 letras: vacío o solo emojis, D-07) o "ninguna". Una credencial NO bloquea: se enmascara y se agrega el aviso "credencial".
   - Salida: texto_enmascarado, contacto (separado, nunca dentro del texto), bandera, avisos.
4. `Evaluar emergencia` (Code): reutiliza codigo/evaluar_escalamiento.js. Lee de la Data table politica_escalamiento SOLO la fila EM-1 de empresa ALFA (activo = si) y evalúa el texto_enmascarado normalizado. No uses los criterios ESC-* todavía.
5. `Emergencia o Bloqueo`: un Switch con tres salidas y un mensaje por canal (nodo Chat "Send Message"):
   - emergencia: el mensaje fijo del SRS sección 3.2 con el número interno leído de la tabla empresas. Además envía por Gmail el paquete de transferencia del SRS anexo G.3 al contacto de la mesa TI (leído de la tabla mesas), con asunto "[Ariadna · EMERGENCIA] ALFA {id_hilo}", motivo "emergencia", criterio EM-1, evidencia, fuente "lista", resumen de ≤100 caracteres, transcripción ENMASCARADA y el contacto del solicitante en un campo aparte. Sin aprobación previa (D-03).
   - bloqueado: mensaje estándar propuesto: "No puedo procesar ese mensaje. Cuéntame tu problema de TI con tus palabras y no compartas contraseñas."
   - vacio: "No entendí tu mensaje. Escribe con tus palabras qué problema tienes."
   Todos los mensajes: texto plano, español neutro, ≤ 80 palabras, una sola pregunta como máximo.
6. `Responder (provisional)`: para los mensajes normales responde "Recibido. El resto del flujo está en construcción." y, si hay avisos de credencial, antepón: "Por seguridad oculté una clave. No compartas contraseñas por este canal." Este nodo es temporal y se elimina en el tramo B.
7. `Medición`: inserta UNA fila en registro_solicitudes por solicitud, en cualquiera de las ramas. Solo con las columnas existentes: empresa_id, id_mensaje, id_hilo, canal, ruta ("emergencia", "bloqueado", "vacio" o "provisional"), modo_registro ("transferido" en emergencia), motivo_rechazo_o_transferencia, escalamiento_criterio, escalamiento_fuente, recibido_en, registrado_en. NUNCA el texto del mensaje ni datos personales.

## Pruebas (actualiza pruebas/casos-capa-1.md con respuesta real, estado y número de figura)
Primero: `node codigo/pruebas_escalamiento.js` debe seguir pasando.
Después ejecuta en el flujo: T-09; T-13; T-15; T-16; cuatro variantes más de emergencia (fuga de gas, atrapamiento, descarga eléctrica, persona lesionada; NFR-23); el control T-32 del anexo E ("El jueves hay simulacro de incendio" NO debe activar emergencia); y la prueba de privacidad US-10 ("Soy Ana López, ext. 4521, mi laptop no enciende" debe mostrar [NOMBRE] y [EXT] en la salida de Guardian). Agrega esas filas nuevas a pruebas/casos-capa-1.md.
Si el MCP puede ejecutar el flujo, ejecútalo tú. Si no, dame la lista exacta de mensajes para escribir en el chat y lee la ejecución resultante. Si tampoco puedes leer ejecuciones, pídeme capturas. No marques un caso como OK sin evidencia de la ejecución.

## Entregables
- El flujo funcionando en mi n8n.
- Exportación SIN credenciales en flujos/ariadna-capa1-wip-tramoA.json. Antes de guardarla busca key, token, secret, password, bearer y correos reales; si hay algo, no la guardes y avísame. (El nombre final V1 se usa solo al cerrar la Capa 1 y nunca se sobrescribe.)
- pruebas/casos-capa-1.md actualizado.
- docs/DECISIONES.md con lo decidido y cualquier desviación del SRS.

## Reglas
- Nada de agentes ni de llamadas a Gemini en este tramo.
- No inventes: si algo no funciona como esperabas en n8n, dilo y compruébalo.
- No imprimas ni guardes llaves, tokens ni mi correo real en archivos.
- Pregúntame antes de cualquier acción destructiva.
- Al terminar, DETENTE. Dime qué quedó probado, qué falló, qué decisiones necesitas de mí y esta lista de capturas que debo tomar: (1) lienzo del tramo A legible, (2) Executions de T-09 con nodos en verde y la rama de emergencia, (3) Executions de T-13 con la rama de bloqueo, (4) la salida de Guardian en T-15 y en la prueba de [NOMBRE] y [EXT], (5) la Data table registro_solicitudes con las filas, (6) el correo de emergencia recibido con mi dirección oculta. No empieces el tramo B.
```

---

