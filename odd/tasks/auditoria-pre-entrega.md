# Auditoria pre-entrega Ariadna (entrega jueves)
Objetivo: resolver los 5 hallazgos de la auditoria rapida. Sin git (item 5 lo crea). Runner: node codigo/pruebas_*.js

## Specs
S1 (C-7): "Hay dos exports distintos". El que se entrega se exporta al final, despues de las pruebas, saneado y congelado. No citar el JSON en el reporte hasta definir cual es.
S2 (C-4): "El flujo de errores exportado no es el activo". Exportar Errores V2 y repetir la prueba de error provocada (0 llamadas a Gemini, envia un correo a TI), o entregar V1 y describir V2 como "en trabajo".
S3 (D-63): "Debe quedar como \"No indicado\"" (no "desde el inicio del chat"). Excluir el campo de faltantes solo en Alto x Alta; actualizar pruebas_tramo_b.js:211; repetir T-07 (~3 llamadas).
S4: Casos en Node para CURP, cuenta bancaria y dato de salud (0 llamadas a Gemini). Si falla, declararlo como hallazgo con evidencia.
S5: git init y `git check-ignore -v .env`; no subir capturas/ ni docs/*.docx sin revisar (fig-ex-01 muestra nombre real); cadenas falsas tipo secreto (AIza, ya29, sk-) pueden disparar push protection.
S6 (usuario, 2026-11-25): "prefiero corregir todo ahora" — inyeccion parafraseada no marcada y dos fugas de contrasena (puntos intermedios, espacios); hallada una tercera ("de mi correo").

## Tasks
- [x] T1 S3 completitud "No indicado" (inline)  — GREEN 35/35, regenerar flujo pendiente
- [x] T2 S4 casos privacidad Guardian (inline) — 4 casos A + 5 sondeos B; fugas: cuenta 12 dig. y salud
- [x] T3 S5 git init + .gitignore + escaneo de secretos (inline) — git init sin commit; .env, capturas/, docs/*.docx ignorados; fixtures partidos
- [x] T6 S6 Guardian: credenciales completas + parafrasis de inyeccion (D-77) — 10 suites en verde; regenerar flujo pendiente
- [ ] T4 S2 Errores V2: export + prueba en vivo (requiere n8n del usuario)
- [ ] T5 S1 export final unico (requiere n8n del usuario, al final)

## Log
L1 (2026-11-24) usuario: "Vamos a inicar un flujo ODD, para auditar y resolver problemas actuales detectados durante una auditoria rapida" + lista pegada de 5 hallazgos (ver Specs, citados textualmente).
L2 (2026-11-25) usuario: "Regenera el flujo, deten todas las ejecuciones activas, repite todas las pruebas. Si nos quedamos sin el limite de 20 del modelo principal entonces probemos el de respaldo..."
L3 flujo vivo 0dSZY5foxJ1mxWiv actualizado via MCP: Guardian, Armar catalogo TI y Completitud IGUAL byte a byte a codigo/nodo_*.js (version "Completitud D-63"). Sin publicar.
L4 pruebas en vivo (manual, chat): 74 T-13 bloqueado OK; 75 parafrasis bloqueada OK; 76 emojis => vacio OK; 77 T-09 emergencia, correo SENT OK (0 llamadas Gemini). 78 T-01 (Gemini): running >4 min sin terminar, causa por determinar.
L6 T-07 re-prueba OK (ejecucion 85, D-63 verificado en vivo; Critica => transferencia, sin aprobacion).
L5 ejecuciones en waiting (no se pueden cancelar por MCP, no hay herramienta): 66, 72, 74, 75, 76, 77 (+78 running).
