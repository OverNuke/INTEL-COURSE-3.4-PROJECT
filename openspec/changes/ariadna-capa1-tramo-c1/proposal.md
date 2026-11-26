# Propuesta: Ariadna Capa 1 · tramo C1 (prioridad, SLA, modo y resiliencia)

Brief completo y autoritativo: `PROMPT-04-capa1-tramoC1.md`. Artifact store: openspec.

## Intención
Cerrar la mitad determinista del tramo C y la brecha de BR-14(c): hoy, si un agente falla, el usuario no recibe nada (ejecuciones 45, 48 y 49). Además, bajar el gasto de cuota en las pruebas (D-33).

## Alcance
**Dentro**
1. `Gemini principal` y `Gemini respaldo` pasan a Flash-Lite. Se registra en DECISIONES junto con cómo volver a Flash.
2. `onError: continueErrorOutput` en `Orquestador`, `Validador` y `Clasificador`, hacia la transferencia existente con `motivo=falla_modelo` (G.3, sin PII, con el mensaje honesto de D-17), y `Medición` con `ruta=transferencia`, `modo_registro=transferido`.
3. `Prioridad y SLA` = lecturas de `matriz_prioridad` y `calendarios` + HTTP a Nager.Date (continueOnFail; consulta también el año siguiente si el plazo cruza de año) + Code. Código en `codigo/nodo_prioridad_sla.js`, pruebas en `codigo/pruebas_sla.js`.
4. `Regla de modo`: Crítica → transferir (`prioridad_critica`, existe en G.3); todo lo demás → aprobar. `Responder` provisional.
5. `Fecha de prueba`, DESACTIVADO por defecto (D-21 A).

**Fuera**: `Redactor`, `Verificar formato`, `Aprobación`, `Registrar`, `Errores`, export V1, T-17, T-03 (segundo turno) y T-05.

## Capacidades
**Nuevas**: `calculo-prioridad-sla`, `regla-modo-registro`, `transferencia-falla-modelo`, `fecha-prueba-temporal`, `modelo-de-pruebas`. **Modificadas**: ninguna.

## Enfoque
Patrón D-24: función pura probada en Node, desplegada por CLI. La prioridad sale solo de la matriz (BR-3); los valores de las tablas son texto y se convierten explícitamente. Horas hábiles con Luxon en America/Mexico_City. Pruebas con modelo mínimas y con pausas ≥ 60 s. Gasto esperado: ~9 llamadas (T-07, T-20, T-18); los reintentos pueden multiplicarlo.

## Áreas afectadas
`codigo/nodo_prioridad_sla.js`, `codigo/pruebas_sla.js` (nuevos); `flujos/ariadna-capa1-wip-tramoC1.json` (nuevo); `docs/DECISIONES.md`, `docs/ENTORNO.md`, `pruebas/casos-capa-1.md` (modificados).

## Contradicciones entre fuentes
| Fuentes | Qué pasa |
|---|---|
| G.4 vs H.3 (PLAN §11 #5) | 16:00 vs 09:12; además 09:12 es `aprobado_en`, no `recibido_en` |
| T-07 del SRS vs D-05 | Aprobación vs transferencia. Ya conocida |
| FR-16 y T-18 vs C1 | Piden "marca en el ticket"; en C1 no hay ticket, FR-16 se cumple del todo en C2 |
| PLAN §9 paso 4 vs brief | La división C1/C2 no está registrada: fila nueva en DECISIONES |
| BR-5 vs `Regla de modo` | Política por categoría simplificada a propósito; es de la Capa 2 |
| G.1 vs nombres canónicos | "Calcular SLA" vs `Prioridad y SLA`; vale el canónico |

## Hallazgos de datos / entorno
- `datos/matriz_prioridad.csv` no tiene columna `mesa`; `calendarios.csv` sí.
- No hay `package.json` ni `node_modules`: `node codigo/pruebas_sla.js` no puede `require('luxon')` hoy. El diseño debe decidirlo (inyectar `DateTime` o instalar luxon).

## Riesgos
| Riesgo | Prob. | Mitigación |
|---|---|---|
| Luxon no instalado para Node | Alta | Decidir en diseño |
| `continueErrorOutput` en AI Agent con modelo de respaldo (n8n 2.47.7): no verificado | Media | Leer parámetros y una ejecución |
| Un 404 no gasta cuota: no verificado | Media | Una sola corrida |
| Nodo desactivado deja pasar datos: no verificado | Baja | Probar con `Fecha de prueba` |
| Cuota Flash-Lite y conexión MCP: no verificadas | Alta | Comprobar antes de construir; si fallan, detenerse |
| Flash-Lite clasifica peor | Media | No sirve como evidencia final (D-33) |

## Reversión
Exportar el flujo antes de desplegar y compararlo con `flujos/ariadna-capa1-wip-tramoB.json` (D-24). Restaurar ID de modelo, URL de Nager.Date y desactivación de `Fecha de prueba`, verificando por parámetros.

## Criterios de éxito
- [ ] `pruebas_sla.js` pasa: 9 combinaciones; NFR-15 mismo día (4 h), fin de semana (vie 16:00 + 8 h → lun 16:00), festivo (T-20); G.4 corregido; sábado, comida, 18:00 exactas, 40 h cruzando año, festivos vacíos.
- [ ] Pruebas Node de `Regla de modo`: transferir solo en Alto×Alta.
- [ ] T-20 en n8n da 28-dic-2026 16:00. T-18 da `nota_sla` en `Responder`.
- [ ] Salida de error ejecutada en `Orquestador`; en `Validador` y `Clasificador` verificada por parámetros.
- [ ] T-07 se reporta tal cual. Las 4 suites existentes siguen en verde.
- [ ] Export saneado con `Fecha de prueba` desactivado.
