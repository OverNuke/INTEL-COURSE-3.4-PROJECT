# Diseño: Ariadna Capa 1 · tramo C1

## Enfoque
Usa el patrón D-24: funciones puras en `codigo/nodo_prioridad_sla.js`, probadas en Node, y ese mismo archivo pegado en los nodos Code. Cada nodo distingue su papel por la forma de la entrada. `nodo_completitud.js` no se toca.

## Decisiones
| Tema | Elección | Descartado / por qué |
|---|---|---|
| Luxon | Las funciones reciben `DateTime` como parámetro. En n8n les llega el global; en Node, `pruebas_sla.js` hace `require('luxon')`. Se crea `codigo/package.json` con luxon fijado a la versión que trae n8n (**no verificada**: compruébala con `docker exec`) | Un `require` en el archivo falla en el nodo Code |
| Fecha legible | Con arreglos propios de días y meses | `setLocale('es')`: el ICU puede diferir entre tu Node y el contenedor |
| Festivos | **Siempre** se piden el año actual y el siguiente (2 ítems, un solo HTTP). El año se calcula en `America/Mexico_City` | Pedir el siguiente solo "si cruza": habría que calcular el plazo antes de tener los festivos. **Desviación del brief** |
| Falla de Nager | Si falla cualquier año: sin festivos y `nota_sla="SLA calculado sin festivos"`; si no, `""` | Usar festivos parciales; así T-18 se cumple al pie de la letra |
| Festivos válidos | Solo `global !== false` | Qué devuelve Nager para MX **no está verificado**: anota la lista real |
| Sin fila en la matriz | `throw` (como D-18) | Una prioridad por defecto viola BR-3 |
| `Crítica` | Se compara sin acentos | Las filas se insertaron a mano |
| Rama completo | IF auxiliar `¿Completo?`: `estado === 'completo'` (string, estricta). La rama falsa (pregunta y las 3 transferencias de `Completitud`) va directo a `Resultado` | Una salida en `Acción` correría `Actualizar medición` antes de conocer el modo |
| Falla del modelo | `main[1]` de los 3 agentes → Code auxiliar `Falla de modelo` → `Resultado` | Reusa G.3, D-17 y D-25 |

## Horas hábiles
El calendario sale de la tabla y se convierte de texto a números de forma explícita (`Number.isFinite` y mayor que 0). Reglas de borde:

1. El inicio avanza al siguiente momento hábil: fuera de L–V, festivo, antes de las 09:00, dentro de [14:00, 15:00) o a partir de las 18:00.
2. Las horas se suman por tramos que terminan a las 14:00 o a las 18:00. Si el vencimiento cae exacto en el final de un tramo, se queda ahí.
3. Tope de 400 días: si se supera, `throw`.

## Flujo
```
Entrada (Chat) → Fecha de prueba [disabled] → Normalizar → …
Completitud → ¿Completo? ─no→ Resultado
   └sí→ Leer matriz (ALFA) → Leer calendario (ALFA/TI, executeOnce, limit 1)
        → Años de festivos (Code, 2 ítems)
        → Festivos Nager.Date (HTTP, fullResponse, timeout 5 s, continueRegularOutput)
        → Prioridad y SLA (runOnceForAllItems, $('…').all()) → Regla de modo → Resultado
Orquestador/Validador/Clasificador main[1] → Falla de modelo → Resultado
Resultado → Actualizar medición → Acción   (sin cambios)
```
Los nodos de lectura llevan `alwaysOutputData`. Que `fullResponse` evite partir la respuesta **no está verificado**. Si la parte, usa `responseFormat: text` y haz `JSON.parse` en el Code.

## Contratos
- **`Prioridad y SLA`** devuelve `{prioridad, sla_horas:Number, fecha_limite:ISO -06:00, fecha_limite_texto, nota_sla}`.
- **`Regla de modo`** devuelve `{...Completitud, ...SLA, modo}`.
  - **Transferir:** `accion:'transferir'`, `ruta_medicion:'transferencia'`, `modo_registro:'transferido'`, `motivo:'prioridad_critica'`, `cerrar:true`, `mensaje`, `mensaje_sin_aviso`.
  - **Aprobar:** `accion:'responder'`, `ruta_medicion:'completo'`, `modo_registro:''`, `cerrar:true`. El `mensaje` lleva prioridad, horas, fecha y `nota_sla`, y aclara que el borrador y el registro aún no existen.
- **`Falla de modelo`** solo lee `$('Preparar contexto')`. Devuelve exactamente las llaves del `transferir` de `Completitud`:
  - `mesa:'TI'`, `categoria_sugerida:''`, `categoria_final:''`, `campos:{}`, `impacto:null`, `urgencia:null`, `id_mensaje`;
  - `campo:''`, `faltantes:[]`, `preguntas_seguimiento:String(ctx.preguntas_hechas)`;
  - `conversacion{texto_original, historial (cadena JSON), preguntas_hechas, categoria_candidata}`;
  - `estado:'transferir'`, `accion:'transferir'`, `ruta_medicion:'transferencia'`, `modo_registro:'transferido'`, `motivo:'falla_modelo'`, `cerrar:true`, `mensaje`, `mensaje_sin_aviso`.

  No incluye el texto del error.
- **`Fecha de prueba`** (Code, `runOnceForAllItems`, nota "TEMPORAL – retirar en V1"): `$input.all().map(i => ({json: {...i.json, recibido_en_prueba: '2026-12-24T16:00:00-06:00'}}))`. Conserva `chatInput` y `sessionId`.

## Archivos
| Archivo | Acción |
|---|---|
| `codigo/nodo_prioridad_sla.js` | Crear: `aniosFestivos`, `calcularPrioridad`, `sumarHorasHabiles`, `calcularSla`, `reglaDeModo`, `fallaDeModelo` |
| `codigo/pruebas_sla.js` | Crear, con festivos fijos (sin red) |
| `codigo/package.json` | Crear (luxon); `node_modules/` en `.gitignore` |
| `codigo/generar_flujo_c1.js` | Crear. Recibe la ruta del export crudo y el **ID del modelo como parámetro**. Escribe solo en `%USERPROFILE%\ariadna-respaldos\`, nunca en el repo (lleva ids de credencial) |
| `flujos/ariadna-capa1-wip-tramoC1.json` | Crear, saneado (D-19) |

## Pruebas
| Capa | Qué |
|---|---|
| Node | Las 9 combinaciones y la regla de modo (solo Alto×Alta transfiere) |
| Node | T-20 (→ 28-dic 16:00) |
| Node | G.4 (17-nov 09:12 → 18-nov 09:12) |
| Node | Vie 20-nov 16:00 → lun 23-nov 16:00 (no uses el 13-nov: el 16-nov es festivo) |
| Node | Sábado; hora de comida; 18:00 exactas; 4 h; 40 h cruzando de año |
| Node | Festivos vacíos; falla de Nager; sin fila → `throw` |
| Node | Las llaves de `fallaDeModelo` son las mismas que las de `evaluarCompletitud` con una categoría sensible |
| Node | Las 4 suites existentes |
| n8n | T-20 con una combinación de 8 h (Alto×Media o Medio×Alta); si el modelo da otra, se reporta y Node manda |
| n8n | T-07; T-18 (host `.invalid`); falla del modelo con un ID inexistente. ≥ 60 s entre corridas |

## Despliegue y reversión
1. Exporta en crudo (D-19) a `%USERPROFILE%\ariadna-respaldos\`, no al scratchpad.
2. Sanea el export, compáralo con `wip-tramoB` y avisa si hay diferencias.
3. El generador parcha el export crudo:
   - conserva el id `0dSZY5foxJ1mxWiv`, las credenciales y `availableInMCP`;
   - pone `onError: continueErrorOutput` en los 3 agentes;
   - cambia al modelo de prueba;
   - deja `Fecha de prueba` en `disabled:true`.
4. Corre `import:workflow` y verifica los parámetros; luego exporta la versión saneada.
5. **Reversión:** reimporta el export crudo del paso 1, no `wip-tramoB.json` (le faltan las credenciales).

## No verificado y riesgos
- Que en 2.47.7 el agente llegue a `main[1]` después de los reintentos y del respaldo. Si llega, los fallos del parser también transferirán.
- Que un nodo desactivado deje pasar los datos.
- Que un 404 no gaste cuota.
- Un `throw` en `Interpretar ruta` o la falta de una fila en la matriz dejan al usuario sin respuesta hasta C2 (`Errores`).
- Con `Fecha de prueba` activo, la medición y el paquete llevan el `recibido_en` falso. Decláralo en T-20.

## Filas para DECISIONES (sin editar)
- D-33 y D-27b quedan aplicadas.
- División del tramo C en C1 y C2.
- Nodos auxiliares nuevos: `¿Completo?`, `Leer matriz`, `Leer calendario`, `Años de festivos`, `Festivos Nager.Date`, `Falla de modelo`, `Fecha de prueba`.
- Festivos de los dos años siempre (desviación del brief).
- `throw` si no hay fila en la matriz.
- `modo_registro` vacío en la ruta provisional de aprobar.
- Luxon y `package.json`.
- Contradicción G.4 vs H.3.
- BR-5 simplificada.
