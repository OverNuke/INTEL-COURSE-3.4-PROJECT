# Diseño: Ariadna Capa 1 · tramo C2 (cerrar V1)

## Enfoque
Se sigue el patrón D-24/D-39: funciones puras en `codigo/`, probadas en Node, y el mismo archivo pegado byte a byte en los nodos Code. Cada nodo elige su papel por `$prevNode.name`. Toda la rama "aprobar" se inserta **entre `Regla de modo` y `Resultado`**. Así, `Resultado → Actualizar medición → Acción → Cerrar conversación → Responder` no cambia y D-13, D-25 y D-26 se mantienen: la medición se escribe antes del Chat, que es terminal.

Etiquetas: **[doc]** = documentado por n8n; **[NV]** = no verificado (se comprueba en apply con el MCP: `search_nodes`/definición del nodo o una ejecución).

## Cableado (flujo principal)
```
Entrada (Chat) → Normalizar …            (se retira Fecha de prueba; Entrada→Normalizar directo)
Regla de modo → ¿Aprobar? ─no(transferir)→ Resultado
   └sí→ Armar entrada Redactor → Redactor ─error(main[1])→ Falla de modelo → Resultado
          ↑ reintento (1 vez)       └→ Verificar formato → ¿Reintentar? ─sí─┘
                                                           └no→ Borrador → Leer mesa de aprobación
        → Armar correo de aprobación → Aprobación (Gmail send-and-wait, 24 h) → Decisión → ¿Decisión?
            ├ aprobado  → Leer folio → Calcular folio → ¿Folio existe? ─sí→ Actualizar folio ┐
            │                                                    └no→ Crear folio ──────────┤→ Registrar → Mensaje de decisión
            ├ rechazado ───────────────────────────────────────────────────────────────────→ Mensaje de decisión
            └ expirado  ───────────────────────────────────────────────────────────────────→ Mensaje de decisión
Mensaje de decisión → Resultado → Actualizar medición → Acción(responder) → Cerrar conversación → Responder
```
Canónicos nuevos: `Redactor`, `Verificar formato`, `Aprobación`, `Registrar`. Auxiliares nuevos (fila de DECISIONES como D-20/32/37): `¿Aprobar?`, `Armar entrada Redactor`, `Parser Redactor`, `¿Reintentar?`, `Borrador`, `Leer mesa de aprobación`, `Armar correo de aprobación`, `Decisión`, `¿Decisión?`, `Leer folio`, `Calcular folio`, `¿Folio existe?`, `Actualizar folio`, `Crear folio`, `Mensaje de decisión`. Conteo esperado: 51 − 1 + 19 = **69** (lo valida el generador). Flujo aparte: `Ariadna · Errores`, con 3 nodos.

## Decisiones
| Tema | Elección | Descartado / por qué |
|---|---|---|
| Unión con D-25/26 | Las 3 salidas terminan en **un** Code `Mensaje de decisión` → `Resultado`. Salida = `{...$('Regla de modo').first().json, accion:'responder', cerrar:true, ruta_medicion:'completo', mensaje, modo_registro, decision_aprobacion, estado_solicitud, motivo, registrado_en}`. Lleva la base completa porque `Actualizar medición` filtra por `id_mensaje` y escribe `mesa`, las categorías y `preguntas_seguimiento`. Valores: aprobado → `aprobado/aprobado/registrado`, `motivo:''`; rechazado → `rechazado/rechazado/rechazado`, `motivo:'rechazado por el agente'`; expirado → `expirado/expirado/expirado`, `motivo:'sin respuesta en plazo'` (en orden `modo_registro/decision_aprobacion/estado_solicitud`) | Un Chat por salida: rompe D-26 y la escritura de la medición |
| Reintento | `Verificar formato` usa `intento = $runIndex + 1` **[NV]**; la función pura recibe `intento`. Un fallo en el intento 1 lleva `{motivos}` a `Armar entrada Redactor`. Un fallo en el intento 2 usa `plantillaBorrador()` | Contador dentro del ítem: el agente solo devuelve la salida del parser y lo pierde |
| Lectura tras el bucle | `Borrador` (Code de unión, corre una vez) entrega `{resumen, descripcion, origen:'modelo'|'plantilla', motivos}`. Después **nadie** lee `$('Redactor')` ni `$('Verificar formato')` | No está verificado qué ejecución devuelve `.first()` |
| Falla del `Redactor` | `onError: continueErrorOutput` → `Falla de modelo` (D-34). El despacho de `nodo_prioridad_sla.js` suma `'Redactor'` y llama `fallaDeModelo(ctx, base=$('Regla de modo'))`. Precedencia: la clasificación (`mesa`, `categoria_*`, `campos`, `impacto`, `urgencia`, SLA) sale de `base`; `estado`, `accion`, `ruta_medicion`, `modo_registro`, `motivo`, `cerrar` y los mensajes salen de la falla. **Sin `base`, la salida es idéntica** a la de C1. Prueba en Node de cada llave. El `Redactor` usa los mismos `Gemini principal`/`Gemini respaldo`, Retry 3×5 s, respaldo y temperatura 0, y `--verificar` lo comprueba | Usar la plantilla ante la falla: más barato, pero se aparta de BR-14c y del brief |
| Plantilla al fallar dos veces | Se anota en la ejecución y en una línea del correo ("Borrador por plantilla: el Redactor no cumplió G.2") | Solo en la ejecución: la persona que aprueba no se entera |
| Salidas de `Aprobación` | `interpretarDecision(json)`: `approved===true` → aprobado; `===false` → rechazado; **cualquier otra forma** → expirado. Qué devuelve el nodo al vencer el plazo es **[NV]** | Ramificar según la forma exacta de la salida |
| Folio | `Calcular folio`: con la tabla vacía (`alwaysOutputData`), `ultimo=0`; usa `Number()` y `padStart(6)`; `throw` si el valor no es numérico o supera 999 999. El año se toma de `aprobado_en` en `America/Mexico_City`. Se escribe **primero el folio y después el ticket**: un hueco es tolerable, un folio repetido no | `upsert` del nodo Data table: no verificado que exista [NV]; si existe, sustituye al IF y a los 2 nodos. Sembrar la fila a mano: falla en 2027 |
| `Registrar` | Insert en `tickets_remedy` con las expresiones de `$('Calcular folio').first().json.ticket` (las 26 columnas del CSV). `contacto_solicitante` = `$('Guardian').first().json.contacto` (constante sintética de `Normalizar`). `aprobador='agente TI ALFA'`. `estado='Nuevo'` (G.1). `modo_registro='aprobado'` | Usar el correo que devuelva Gmail (BR-9, E-6) |
| `Actualizar medición` | Suma `decision_aprobacion = {{$json.decision_aprobacion || ''}}`, `estado = {{$json.estado_solicitud || ''}}` (nunca `$json.estado`, que ya trae `completo`/`transferir`) y `registrado_en = {{$json.registrado_en || $('Preparar medición').first().json.registrado_en}}`; las demás rutas no cambian | Un segundo insert (rompe D-25) |
| Destinatario | `Leer mesa de aprobación` (`mesas` ALFA/TI) → `sendTo` por expresión; el correo nunca queda en archivos | Copiar `Leer contacto de transferencia`: arrastra su rama |
| `Errores` | Flujo aparte, como dice PLAN §4.1 #18: `Errores` (Error Trigger) → `Preparar error` (Code) → `Guardar error` (insert en `errores`). En el principal, `settings.errorWorkflow=<id>`. El flujo de errores se importa **primero** y su id se pasa al generador | Un nodo de error dentro del flujo: no atrapa los fallos no controlados |

## Aprobación (Gmail send-and-wait) **[NV en 2.47.7]**
Parámetros esperados: `operation: sendAndWait`, `responseType: approval`, `approvalType: double` (etiquetas "Aprobar"/"Rechazar"), `limitWaitTime` de 24 h y `appendAttribution: false`. Límites que hay que verificar e informar:
- La línea `[ Aprobar ] [ Rechazar ]` de §2.2 se sustituye por los botones del nodo.
- Puede que los saltos de línea no se respeten. Si es así, `armarCorreo` devuelve una variante con `<br>` (opción `html`).
- Los botones apuntan a `localhost:5678`: el clic lo da el usuario.
- La respuesta tipo *approval* no trae texto libre, así que el rechazo se guarda con `motivo='rechazado por el agente'`. "Área incorrecta: X" (FR-46) exigiría un formulario propio.

## Errores **[NV]**
Según la documentación de n8n, un flujo de errores no se dispara en ejecuciones manuales **[doc]**, y `execute_workflow` del MCP corre en modo manual (ENTORNO). Por eso la prueba necesita una ejecución de producción: flujo publicado y un mensaje del usuario en el chat. Hay que comprobar si `Entrada (Chat)` es público; la alternativa es un POST al webhook de producción del chat [NV]. La falla se provoca **antes del Orquestador** cambiando temporalmente a `EM-X` el filtro de `Leer criterio EM-1` (D-18 hace `throw`). Esa prueba gasta 0 llamadas a Gemini; después se restaura y se verifica. `Preparar error` toma el nombre del flujo, `lastNodeExecuted` y el mensaje, sin `stack`. `nodo_errores.js` es autocontenido, porque un Code no puede hacer `require`. Enmascara correos (D-15 no los cubre y Gmail puede repetir el destinatario), cadenas de dígitos de 7 o más y valores con forma de token, y recorta el mensaje a 300 caracteres. El Error Trigger **no trae `id_mensaje`**: por defecto se guarda vacío y el mensaje se prefija con `[ejecución N]`.

## Archivos
| Archivo | Acción |
|---|---|
| `codigo/nodo_aprobacion_registro.js` | Crear: `armarEntradaRedactor`, `verificarFormato`, `plantillaBorrador`, `armarCorreo`, `interpretarDecision`, `calcularFolio`, `filaTicket`, `mensajeDecision`, más el pie de despacho |
| `codigo/nodo_errores.js` | Crear: `filaDeError` |
| `codigo/nodo_prioridad_sla.js` | Modificar: despacho `Redactor`, `base` opcional y `mensaje` provisional fuera de `reglaDeModo` |
| `codigo/generar_flujo_c2.js` | Crear. Parcha el export crudo de C1 y escribe fuera del repo: nodos y conexiones nuevos, retiro de `Fecha de prueba`, `errorWorkflow` y los 4 nodos SLA re-pegados. `--verificar` comprueba el conteo y el byte a byte. `--sanear` busca `key`/`token`/`secret`/`password`/`bearer`, correos que no sean `*.example` y "Fecha de prueba", e ignora `keyName`/`keyValue` |
| `codigo/pruebas_aprobacion_registro.js`, `pruebas_errores.js`, `pruebas_generador_c2.js` | Crear |
| `codigo/pruebas_sla.js` | Ajustar a la nueva regla de aprobar y probar `base` |
| `flujos/ariadna-capa1-v1.json`, `flujos/ariadna-capa1-v1-errores.json` | Crear, saneados (no se sobrescriben) |
| `CLAUDE.md`, `AGENTS.md`, `openspec/config.yaml` | Regla de autoridad: v0.8 sobre v0.7 |
| `docs/DECISIONES.md`, `docs/ENTORNO.md`, `pruebas/casos-capa-1.md` | Actualizar |

## Pruebas en Node
- `verificarFormato`: válido; resumen de 101 caracteres; sin `[Cat]`; 4 y 6 líneas; rótulo mal escrito o fuera de orden; línea vacía (debe decir "No indicado"); intento 2 → plantilla.
- `plantillaBorrador` siempre pasa `verificarFormato`.
- `armarEntradaRedactor` no contiene el contacto (correo sintético o teléfono).
- `armarCorreo`: asunto §2.2 completo, con `nota_sla` presente y ausente, y sin contacto.
- `interpretarDecision` con `{data:{approved:true|false}}`, `{approved:…}` plano, `{}` y undefined.
- `calcularFolio`: tabla vacía → 000001; "41" → 000042; texto no numérico → `throw`; 999999 → `throw`; año en zona MX (31-dic 23:30 −06).
- `filaTicket`: 26 columnas exactas del CSV.
- `mensajeDecision`: textos de §2.3 al pie de la letra, ≤80 palabras y ≤1 "?".
- `filaDeError`: con un error de Gmail que trae un correo y un valor con forma de token, la fila sale sin PII, sin `stack` y recortada.
- `fallaDeModelo` con `base`: la precedencia de cada llave.
- `mensajeDecision`: la salida conserva `id_mensaje`, `mesa` y las categorías de la base.
- Generador: conteo y conexiones.
- Las 6 suites existentes en verde.

## Secuencia de pruebas en n8n y cuota
Cada corrida de la rama aprobar gasta 4 llamadas (Orquestador, Validador, Clasificador y Redactor), más 1 por cada reintento. Cada intento fallido y el respaldo también cuentan. Pausa ≥ 60 s; ante un 429, se detiene y se sigue al día siguiente.

| # | Prueba | Llamadas | Parada |
|---|---|---|---|
| 0 | Humo del correo en un flujo temporal (Manual → Code fijo → Gmail send-and-wait, 2 min): botones, saltos de línea y forma de las 3 salidas | 0 | Pedir clic; borrar el flujo **con permiso** |
| 1 | T-01 (o la variante con impacto y urgencia). Después del clic, leer en la ejecución el estado de `Responder`: lo esperado es `waiting` (D-13), y va para la captura 5 | 4–5 | Pedir clic en Aprobar |
| 2 | T-04 | 4–5 | Pedir clic en Rechazar |
| 3 | Expiración: plazo de 2 min **→ restaurar 24 h y leer parámetros** | 4–5 | Avisar antes |
| 4 | T-18: URL `.invalid` **→ restaurar** | 4–5 | Avisar antes |
| 5 | `Errores` en producción | 0 | Avisar antes; el usuario envía el mensaje |

Total: 16–20 llamadas. Conviene repartirlas en **2 días**, empezando por T-01. Que el modelo techo quede para otra corrida final (D-33) lo decide el usuario.

T-20 no se repite antes de retirar `Fecha de prueba`: `calcularSla` no cambia y `pruebas_sla` sigue en verde.

## Migración y reversión
Antes: export crudo a `%USERPROFILE%\ariadna-respaldos\`, comparado con `wip-tramoC1.json`. Después: import por CLI (D-24/D-43). Reversión: reimportar ese crudo y quitar `errorWorkflow`.

## Preguntas abiertas (con valor por defecto)
| Pregunta | Por defecto |
|---|---|
| `politica_aplicada` | `capa1-regla-de-modo` |
| Columna que marca "expirado" | `estado='expirado'` (D-09) y `decision_aprobacion='expirado'` |
| `registrado_en` en rechazo o expiración | Hora de la decisión (es la "fecha" del rechazo, BR-11) |
| `id_mensaje` en `errores` | Vacío y `[ejecución N]`. Alternativa: `Normalizar` usa `$execution.id` (toca C1) |
| Conversación abierta durante las 24 h | Se acepta, porque la demo es secuencial. Cerrarla antes de `Aprobación` es la alternativa |
| Prompt del `Redactor` | Lo revisa el usuario antes de desplegar (regla del brief) |
| FR-23 (concurrencia) y `config.yaml` (v0.7 manda) | Se anotan en DECISIONES; T-22 queda fuera |
| `nota_sla` en el mensaje al usuario | No: va el texto de §2.3 literal; `nota_sla` va en el ticket y en el correo |
