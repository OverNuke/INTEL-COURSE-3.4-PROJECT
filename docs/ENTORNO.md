# Entorno · Capa 0 (Ariadna)

Fecha de verificación: 2026-11-19. Estados: **hecho**, **falló**, **no verificado**, **pendiente (usuario)**.

## Resumen

| Dato | Valor |
|---|---|
| n8n | **2.47.7** (`docker exec n8n n8n --version`) |
| Docker (servidor) | 29.8.2 |
| URL | http://localhost:5678 (`/healthz` = 200) |
| Contenedor | `n8n`, imagen `docker.n8n.io/n8nio/n8n`, volumen `n8n_data`, TZ y `GENERIC_TIMEZONE` = `America/Mexico_City` |
| Node (pruebas) | disponible; `pruebas_escalamiento.js` pasa |

## Resultado por paso

| # | Paso | Estado | Nota |
|---|---|---|---|
| 1 | Docker y n8n responden | **hecho** | El contenedor ya corría (no lo gestiona este `docker-compose.yml`; ver D-22). **No** se ejecutó `docker compose up -d` para no chocar con el contenedor ni tocar el volumen |
| 2 | Versión de n8n | **hecho** | 2.47.7. Falta fijarla en `docker-compose.yml` (pendiente de OK) |
| 3 | Cuenta propietaria | **hecho (inferido)** | Las credenciales existentes pertenecen al proyecto personal del usuario. Confirma que eres propietario |
| 4 | Servidor MCP | **hecho** | `/mcp` en Claude Code: "Signed in and connected to n8n". Ver "Capacidades" |
| 5 | Capacidades del MCP | **hecho (listadas) / no verificado (ejecutadas)** | Ver sección siguiente |
| 6 | Data tables | **hecho** | Las 10 tablas de Ariadna se importaron el 2026-11-19 con la unificación aprobada (D-08, D-09, D-11). Todas las columnas son `string`. Ver "Estado de las Data tables" |
| 7 | Código semilla | **hecho** | `node codigo/pruebas_escalamiento.js` → "Todas las pruebas pasan" |
| 8 | Credenciales | **hecho** (Gemini principal, Gemini respaldo y Gmail) | Ver lista abajo |
| 9 | Tabla `conversaciones` (D-02) | **hecho** (2026-11-21) | Id `bQNLZ5n6pVckWvNN`; columnas `id_hilo`, `empresa_id`, `estado`, `texto_original`, `historial`, `preguntas_hechas`, `categoria_candidata`, `actualizado_en`. Guarda solo texto enmascarado. Las pruebas por MCP dejaron filas `abierta` sintéticas que nunca se continúan |

## Capacidades reales del MCP (de la lista de herramientas de tu instancia)

| Capacidad | ¿Herramienta expuesta? | ¿Probada? |
|---|---|---|
| (a) Listar flujos | Sí: `search_workflows`, `get_workflow_details` | **Sí** (`get_instance_context` y `search_data_tables` respondieron; ya existen 2 flujos ajenos al proyecto) |
| (b) Crear flujos | Sí: `create_workflow_from_code` | **Sí** (2026-11-19, flujo "Ariadna · Capa 1", tramo A) |
| (c) Editar flujos | Sí: `update_workflow`, `validate_workflow`, `publish_workflow` | **Sí** (`update_workflow`: conexiones, parámetros y posiciones). `publish_workflow` no se ha usado |
| (d) Ejecutar flujos | Sí: `execute_workflow`, `test_workflow` | **Sí** con `execute_workflow` (disparador de chat, modo manual). Las ejecuciones quedan en `waiting` en el nodo Chat porque no hay cliente de chat que consuma el mensaje |
| (e) Leer ejecuciones | Sí: `search_workflow_executions`, `get_workflow_execution` | **Sí** (`includeData` con `nodeNames` y `truncateData`) |

Exportar: el MCP no exporta JSON; se usó `docker exec n8n n8n export:workflow` (en Git Bash hay que poner `MSYS_NO_PATHCONV=1` para que `/tmp` no se convierta en una ruta de Windows). El export trae el correo del usuario en el bloque `shared`: se sanea antes de guardar (D-19).
| Data tables | Sí: `create_data_table`, `add_data_table_rows`, `add_data_table_column`, `get_data_table_rows`, `search_data_tables` | Solo lectura probada. **No hay herramienta de "importar CSV"** en la lista: se crea la tabla y se insertan filas |
| Credenciales | Solo `list_credentials` y `update_credential_description`: **no crea credenciales** (correcto) | Sí |

**Conclusión:** el Plan B (JSON en `flujos/`) no hace falta por ahora. Se reevalúa al crear el primer flujo de la Capa 1.

## Estado de las Data tables

Existentes (de otro ejercicio, **no se tocan**): `Ticket`, `Empleados`, `Info`, `Tickets`. Ninguna choca con los nombres de Ariadna.

Importadas (2026-11-19). "Filas insertadas" es lo que confirmó n8n en cada inserción; coincide con las filas del CSV:

| Tabla | ID n8n | Filas insertadas | Observación |
|---|---|---|---|
| `empresas` | `3KPoiLNkK7lCLZTL` | 2 | ALFA y BETA |
| `mesas` | `1GENwrzGGfMgYHJE` | 20 | `mesa_codigo` → `mesa` (D-08) |
| `catalogo_servicios` | `xHgw79gdmokVRD9X` | 56 | |
| `matriz_prioridad` | `Hq3d888hOsfu85Nm` | 18 | |
| `calendarios` | `XWZccS4md9NKMhED` | 2 | |
| `politica_escalamiento` | `lzTFsOJQACmFrmis` | 30 | Capa 1 solo usa `EM-1` |
| `folios` | `wUwmT8gB8lXjJXdJ` | 0 | Solo columnas |
| `tickets_remedy` | `6z9P8dc2EK4ZQF3H` | 0 | Solo columnas; mismo orden que SRS G.1 |
| `registro_solicitudes` | `cUtHwvDvgP6Tqx0t` | 0 | Con `estado` al final (D-09); lectura confirma 0 filas |
| `errores` | `DXkAArEyjiWSIjur` | 0 | Sin `empresa_id` (D-11) |

Proyecto n8n: personal del usuario. La instancia ahora lista 14 tablas (4 previas + 10 de Ariadna).

**Verificación hecha:** columnas de las 10 tablas leídas con `search_data_tables`; conteos de inserción iguales a los del CSV; la fila `ALFA/EM-1` de `politica_escalamiento` se leyó de vuelta y su `patron` y `exclusion` coinciden con el CSV (a ojo, no por hash).

**No verificado:**
- Que las otras 29 filas de `politica_escalamiento` y las de `catalogo_servicios` estén idénticas carácter por carácter: los datos pasaron por mí al insertarlos y no hay herramienta que compare. Las regex de la Capa 1 (`EM-1`) sí están revisadas. Antes de usar otra fila, compárala o vuelve a importarla.
- Tipos: todo es `string`; `Completitud` y `Prioridad y SLA` deben convertir números.
- Contador atómico para folios (la demo es secuencial).

## Credenciales (las creas tú en n8n; nunca en archivos)

| Credencial | Estado | Pasos |
|---|---|---|
| Gemini principal | Existe: "Google Gemini(PaLM) Api account" | Confirma que es la llave que quieres usar |
| Gemini respaldo | **hecha** (2026-11-21): credencial "Ariadna Gemini Backup API" (`googlePalmApi`), usada por `Gemini respaldo` en los 3 agentes; funcionó como respaldo en la ejecución 46. Nivel gratuito: 5 solicitudes por minuto **y 20 por día** por modelo y proyecto (ejecuciones 45, 48 y 49; ver D-27). El 2026-11-21 se agotó la cuota diaria con ~20 llamadas de prueba | (pasos que se siguieron) Crea otra llave en Google AI Studio (idealmente otro proyecto, por la cuota) → n8n: *Credentials → Create → Google Gemini(PaLM) Api* → pega la llave → nómbrala "Gemini respaldo" |
| Gmail OAuth2 | **hecha** (2026-11-20): credencial "Gmail account" (`gmailOAuth2`), asignada a `Enviar paquete a TI`; envío verificado en las ejecuciones 23 a 33. Solo envía: el flujo no tiene Gmail Trigger (E-6). Reautoriza antes de la demo (ver "Límite conocido") | (pasos que se siguieron) 1) Google Cloud Console → proyecto nuevo → habilitar *Gmail API*. 2) *OAuth consent screen*: tipo External, estado Testing, agrega tu cuenta de Ariadna como usuario de prueba. 3) *Credentials → Create OAuth client ID → Web application*. 4) URI de redirección autorizada: `http://localhost:5678/rest/oauth2-credential/callback`. 5) Copia Client ID y Secret a n8n (*Gmail OAuth2 API*) → *Sign in with Google*. Usa una cuenta dedicada a Ariadna y un buzón distinto para el agente de TI |
| Nager.Date | No necesita | API pública |
| Token MCP | Ya conectado | Vive en `N8N_MCP_TOKEN` (entorno) o en la config de Claude Code; no se imprime |

Telegram existe en la instancia pero no se usa en Ariadna.

**Límite conocido:** el modo *Testing* de OAuth caduca el token de actualización a los 7 días. La Gmail se autorizó el 2026-11-20, así que caduca hacia el 2026-11-27; la entrega es el 26-nov, con un margen de un día. Si falla con `Unable to sign without access token`, vuelve a pulsar *Sign in with Google* en la credencial. Reautoriza justo antes de la demo.

## Capa 1 · tramo C1 (2026-11-22)

| Dato | Valor |
|---|---|
| Lienzo del flujo "Ariadna · Capa 1" | **51 nodos**. Posiciones de los nodos (esquina superior izquierda): x de 0 a 7840 y y de 0 a 1360. Calculado desde las posiciones del export `flujos/ariadna-capa1-wip-tramoC1.json`; **no** incluye el tamaño de cada nodo ni se midió en pantalla |
| Luxon | **3.7.2**, la que trae n8n (única copia en `.pnpm/luxon@3.7.2`; se lee con `cd /usr/local/lib/node_modules/n8n && node -p "require('luxon/package.json').version"`; desde otro directorio `require` falla). `codigo/package.json` la fija igual (D-47) |
| n8n | **2.47.7** (sin cambio) |
| Modelo de prueba | `models/gemini-3.1-flash-lite` en `Gemini principal` y `Gemini respaldo` (D-35). Para la corrida final y la demo: `models/gemini-3-flash-preview` |
| Respaldos | Carpeta `%USERPROFILE%\ariadna-respaldos\` (**fuera del repo**). Contiene exports crudos **con ids de credencial**: no subir a git ni pegar su contenido. **No borrar hasta cerrar C1** (el crudo `ariadna-capa1-crudo-20261122-184042.json` es la copia de reversión, D-43) |

**Nager.Date (verificado en la ejecución 51):** el nodo HTTP con `fullResponse` y respuesta JSON devuelve **un ítem por año** con `statusCode` y `body` (arreglo de festivos); con 2 años salen 2 ítems. No necesita llave. Si falla, `continueRegularOutput` deja pasar `{error}` y el flujo sigue sin festivos (T-18, simulación en la ejecución 52).

**Cuota de modelo (medido):** 12 llamadas a Gemini en C1 (4 mensajes con modelo × 3 llamadas) con `gemini-3.1-flash-lite`: **ningún 429**. El límite real de este modelo **no está determinado** (12 llamadas no alcanzan para verlo). Si el 404 de la falla de modelo gastó cuota: no verificado.

## Otras observaciones

- El SRS se movió a `docs/` el 2026-11-20 (D-10).
- Existe un `.env` en la raíz: no se leyó ni se tocó. Confirma que no contiene llaves que debas rotar y que sigue en `.gitignore` (lo está).
- El proyecto no es un repositorio git.

## Capturas pendientes (fig-NN en `capturas/`)

- `fig-01-datatables-ariadna.png`: panel de Data tables con las 10 tablas cargadas (tras importar).
- `fig-02-mcp-instancia.png`: *Settings → Instance-level MCP* **sin el token visible**.
- `fig-03-credenciales.png`: lista de credenciales sin llaves.
- `fig-04-version-n8n.png`: salida de `docker ps` y versión.
