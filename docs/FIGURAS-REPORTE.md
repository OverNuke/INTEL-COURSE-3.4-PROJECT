# Figuras del reporte final · Ariadna (U3 · T3.4)

Fecha: 2026-11-24. Nombre de archivo `capturas/fig-NN-descripcion.png`. El número es el id del archivo; en el reporte se renumera en el orden en que aparecen (Figura 1, 2…).
Estado: **existe** (archivo en `capturas/`), **hecho** (generado aquí), **pendiente** (la toma el usuario desde su pantalla). Antes de insertar cualquiera: ocultar llaves, tokens, correos reales y datos personales.
Los prompts de sistema van como apéndice de texto, sin captura (decisión del usuario, 2026-11-24).

| Fig | Archivo | Pie (qué demuestra) | Sección | Estado |
|---|---|---|---|---|
| 14 | `fig-14-proceso-actual.png` | Cómo se piden hoy las solicitudes de TI (hoja o correo, datos sintéticos) | 1 | pendiente |
| 15 | `fig-15-fuentes-cargadas.png` | Data tables de n8n cargadas con la semilla sintética | 1 | pendiente |
| 13 | `fig-13-arquitectura.png` | Arquitectura de la Capa 1: nodos con nombres canónicos, agentes, compuertas, aprobación humana | 2 | hecho |
| 01 | `fig-01-lienzo-completo-v1.png` | Lienzo completo de V1 con nodos legibles (por zonas si no cabe) | 2 | pendiente |
| 02 | `fig-02-executions-t09-envio-verde.png` | Ejecución exitosa en Executions con nodos en verde | 3 | existe |
| 10 | `fig-10-nodo-http-nager.png` | Configuración del nodo HTTP (festivos), sin llaves | 3 | existe |
| 03 | `fig-03-credenciales.png` | Credenciales guardadas solo en el gestor de n8n | 3 | existe |
| 04 | `fig-04-correo-aprobacion.png` | Solicitud de aprobación humana recibida por correo (dirección tapada) | 3 | pendiente |
| 05 | `fig-05-config-aprobacion.png` | Configuración del nodo `Aprobación` (Send and wait, botones, 24 h) | 3 | pendiente |
| 16 | `fig-16-ejecucion-56-aprobada.png` | Ejecución 56: aprobar lleva a `Registrar` y responde con folio | 3 | pendiente |
| 17 | `fig-17-tickets-remedy-fila.png` | Resultado en el sistema destino: fila nueva en `tickets_remedy` | 3 | pendiente |
| 07 | `fig-07-prioridad-sla-regla_modo.png` | Prioridad y SLA salen de la matriz, no del modelo (BR-3) | 3 | existe |
| 08 | `fig-08-fecha-limite.png` | Fecha límite calculada (T-20) | 3 | existe |
| 09 | `fig-09-nota-sla-sin-festivos.png` | Nota de SLA cuando falla la API de festivos (T-18) | 3 / 4 | existe |
| 11 | `fig-11-transferencia.png` | Transferencia a una persona (T-07) | 3 | existe |
| 22 | `fig-22-ejecucion-fallida-nodo-rojo.png` | Falla provocada: nodo `Normalizar` en rojo con el mensaje (ejecución 61 o 63) | 4 | pendiente |
| 24 | `fig-24-config-manejo-errores.png` | Config del manejo de errores: "Error workflow" y `Ariadna · Errores` | 4 | pendiente |
| 23 | `fig-23-tabla-errores.png` | Fila en `errores` sin datos personales ni credenciales | 4 | pendiente |
| 12 | `fig-12-on-error-agente.png` | `onError` del agente hacia la ruta de falla de modelo (D-34) | 4 | existe |
| 25 | `fig-25-ejecucion-recuperada.png` | La misma ejecución ya recuperada (ver nota 1) | 4 | pendiente |
| 20 | `fig-20-ejecucion-65-reintento-plantilla.png` | Formato inválido: reintento y plantilla (`Verificar formato` dos corridas, `Borrador`) | 4 | pendiente |
| 21 | `fig-21-entrada-redactor-br9.png` | Entrada del `Redactor` con `[NOMBRE]` y `[CORREO]`: ningún dato personal llega al modelo (BR-9) | 5 | pendiente |
| 06 | `fig-06-correo-emergencia-recibido.png` | Control funcionando: emergencia sin modelo ni aprobación (BR-13) | 5 | existe |
| 18 | `fig-18-ejecucion-57-rechazada.png` | Control funcionando: rechazo, `Registrar` sin ejecutar, 0 filas nuevas | 5 | pendiente |
| 19 | `fig-19-ejecucion-58-expirada.png` | Sin respuesta: no se registra, estado `expirado` (plazo reducido a 2 min, D-55) | 5 | pendiente |
| 26 | `fig-26-registro-solicitudes.png` | Evidencia de medición: filas de `registro_solicitudes` | 5 | pendiente |
| 27a | `fig-27a-correo-aprobacion-encabezado.png` | Correo de aprobación recibido en Gmail (D-78): referencia hilo+mesa, prioridad, botón al chat y descripción (parte superior) | 5 | hecho |
| 27b | `fig-27b-correo-aprobacion-tabla.png` | Mismo correo: tabla con Vence, Recibido, Resumen, Categoría, Impacto·Urgencia, SLA y Descripción (una línea por <div>) | 5 | hecho |
| 27c | `fig-27c-correo-aprobacion-botones-n8n.png` | Mismo correo: pie y botones Rechazar/Aprobar que añade n8n (estilo fijo); ejecución 111 | 5 | hecho |
| 28a | `fig-28a-correo-transferencia-encabezado.png` | Correo de transferencia a TI recibido en Gmail, sin contacto ni transcripción (parte superior); ejecución 112 | 5 | hecho |
| 28b | `fig-28b-correo-transferencia-tabla.png` | Mismo correo: motivo legible, fecha, resumen, categoría probable y datos extraídos | 5 | hecho |
| 29 | `fig-29-correo-error-html.png` | Correo de aviso de error (HTML generado por el nodo `Preparar error` desplegado, evento simulado; no recibido en Gmail) | 5 | hecho |

## No son capturas, pero la rúbrica los pide
- Lista de evaluación de riesgos llena (sección 5).
- Tabla V1 → V2 con ≥5 casos, uno de engaño (sección 4). Revisar la tarea 13.4 de `openspec/changes/capa1-tramo-c2/tasks.md`.
- KPI con valor antes y después (sección 5).
- Enlace al JSON del flujo en GitHub o Drive en la portada (sección 3).
- Prompts de sistema de los agentes, como apéndice.

## Notas
1. **Fig. 25 (recuperada):** `pruebas/casos-capa-2.md` no documenta ninguna ejecución recuperada de C2-ERR. Opciones: repetir el mismo mensaje con `Normalizar` ya restaurado, o usar fig-12 si muestra la recuperación por el modelo de respaldo. No verificado que fig-12 lo muestre.
2. Los números 14 a 26 son nuevos; 01, 04 y 05 ocupan huecos de la Capa 1. Si prefieres otra numeración, hay que actualizar también la columna Figura de `pruebas/casos-capa-1.md` y `casos-capa-2.md`.
3. Contenido de los PNG existentes (02, 03, 06 a 12): no abiertos. Hay que revisar que no muestren correos reales ni llaves.
4. Fig. 13 se genera desde `docs/diagrama-arquitectura-ariadna.svg`. Si cambia el flujo, se edita el SVG y se vuelve a exportar.
