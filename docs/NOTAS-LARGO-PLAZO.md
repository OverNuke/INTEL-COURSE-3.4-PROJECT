# Notas a largo plazo

Cosas que **no** se hacen ahora para mantener el desarrollo sencillo (decisión E-6), pero que deben cerrarse antes de usar el sistema fuera del curso o de pasar a la Capa 2 con entrada por Gmail.

## Cuentas y llaves

| # | Pendiente | Por qué | Cuándo |
|---|---|---|---|
| 1 | **Cuenta de Gmail exclusiva de Ariadna** y migrar la credencial OAuth de n8n | El SRS la pide (A10, NFR-9) y reduce el riesgo de permisos excesivos (R-3). La credencial nativa de Gmail trae permisos amplios sobre toda la cuenta | **Antes de activar el Gmail Trigger (Capa 2)**, o filtrar por etiqueta y remitente de prueba |
| 2 | **Llave de Gemini exclusiva del proyecto**, en un proyecto de Google propio | Aísla la cuota y el costo, y permite rotarla sin afectar otros usos | Al cerrar el curso o si la llave aparece en una captura |
| 3 | **Revocar el acceso de n8n** a la cuenta personal (Google → Seguridad → Acceso de terceros) y borrar el cliente OAuth | La app queda con permiso sobre tu cuenta hasta que lo quites | Al terminar la entrega |
| 4 | **Buzón del agente de TI distinto** del correo del solicitante | La aprobación no debe hacerla quien solicita. Hoy es la misma persona usando alias | Si el sistema lo usa más de una persona |
| 5 | Cliente OAuth fuera del modo de prueba | Con la app en modo de prueba el token puede caducar (R-14) | Antes de la demo, reautenticar |

## Operación

- **Fijar la versión de la imagen de n8n** en `docker-compose.yml` una vez comprobada.
- **Proteger la instancia** (contraseña fuerte del propietario) y no exponer el puerto 5678 fuera del equipo.
- **Enlace de aprobación** que no dependa de `localhost` (túnel o dominio): hoy solo abre en el mismo equipo (R-10, F-6).
- **Respaldo del volumen** `n8n_data` antes de actualizar n8n.

## Para el reporte (sección 5)

Declara esto como **riesgo abierto aceptado**: "En desarrollo se usan cuentas personales; el flujo solo envía correo y solo procesa datos sintéticos. Se cierra al migrar a cuentas exclusivas (notas 1 a 3)". Es mejor decirlo que dejar que el docente lo descubra en una captura.

## Mejoras de producto (Fase 2–3 del SRS)

Telegram, cliente web y Flutter, memoria persistente, consulta de estado, y todo lo de las Capas 3 y 4 que no se construya en esta entrega.
