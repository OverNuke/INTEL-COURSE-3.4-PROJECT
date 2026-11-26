# PROMPT 01 · Arranque (Capa 0: entorno)

---

```text
Vamos a construir "Ariadna", un sistema multiagente en n8n local para un proyecto de curso que se entrega el 26-nov-2026. Trabajarás por capas y yo te iré dando los siguientes prompts.

## Qué leer primero (en este orden)
1. CLAUDE.md
2. PLAN-ARIADNA.md
3. docs/rubrica-U3-T3.4.txt
4. docs/srs-ariadna-borrador-v0.7.md. Si no existe, detente y dímelo.
5. pruebas/casos-capa-1.md y docs/DECISIONES.md

Resúmeme en 8 líneas máximo lo que entendiste del objetivo, de la Capa 1 y de las decisiones pendientes (D-02 a D-06). Si algo se contradice entre archivos, dímelo antes de continuar.

## Tu tarea en esta sesión: SOLO la Capa 0 (entorno). No construyas ningún flujo todavía.

1. **Docker.** Comprueba que Docker funciona (`docker version`). Levanta n8n con el docker-compose.yml de la carpeta (`docker compose up -d`) y confirma que responde en http://localhost:5678. Si falla, diagnostica y arréglalo sin borrar volúmenes.
2. **Versión.** Dime la versión exacta de n8n instalada.
3. **Cuenta de n8n.** Yo creo el usuario propietario en el navegador. Pídeme que lo haga y espera.
4. **Servidor MCP.** Explícame en pasos cortos cómo activar *Settings → Instance-level MCP* y generar el token de acceso. Yo hago los clics y guardo el token como variable de entorno `N8N_MCP_TOKEN` en mi terminal (nunca en un archivo del proyecto). Después dame el comando exacto de `claude mcp add` que use esa variable, o ejecútalo tú si ya la ve. Verifica la conexión.
5. **Capacidades reales.** Lista las herramientas que expone el MCP de mi instancia y dime, sin suponer, si puede: (a) listar flujos, (b) CREAR flujos, (c) EDITAR flujos, (d) ejecutar flujos, (e) leer ejecuciones. Si no puede crear o editar, activamos el Plan B del plan (tú escribes el JSON en `flujos/` y yo lo importo).
6. **Data tables.** Comprueba si mi instalación Community tiene Data tables. Si las tiene, impórtalas desde `datos/` las de la Capa 1: empresas, mesas, catalogo_servicios, matriz_prioridad, calendarios, politica_escalamiento, folios, tickets_remedy, registro_solicitudes, errores. Antes de importar, revisa los CSV contra el plan: `mesas.csv` usa `mesa_codigo` y las demás tablas `mesa`, y `registro_solicitudes` no tiene `estado` (la necesitará la Capa 2). Propón cómo unificarlo y espera mi OK. Si no hay Data tables, dime las alternativas (hoja de Google) y no elijas por mí.
7. **Código semilla.** Ejecuta `node codigo/pruebas_escalamiento.js` y confirma que pasan.
8. **Credenciales.** NO las crees tú. Dame la lista de credenciales que necesito crear en el gestor de n8n para la Capa 1 (Gemini y Gmail OAuth2, con mis cuentas personales en desarrollo; ver E-6 en PLAN-ARIADNA.md) y los pasos para cada una. Para Gmail, dime la URI de redirección exacta que debo registrar en Google Cloud.

## Entregable de esta sesión
Crea `docs/ENTORNO.md` con: versión de n8n, resultado de cada paso (hecho / falló / no verificado), capacidades reales del MCP, estado de las Data tables y las credenciales que faltan. Crea también `docs/DECISIONES.md` si no existe, con lo que decidimos hoy.

## Reglas para esta sesión
- No inventes capacidades de n8n ni de su MCP: compruébalas en mi instancia.
- Nunca imprimas ni guardes tokens o llaves.
- Pregúntame antes de cualquier acción destructiva.
- Al terminar, **detente**: dime qué quedó listo, qué falta de mi parte y qué capturas debo tomar para el reporte (por ejemplo, el panel de n8n con las Data tables cargadas). No empieces la Capa 1.
```

---

