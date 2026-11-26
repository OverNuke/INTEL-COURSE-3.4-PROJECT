# PROMPT 02b · Cerrar el correo del tramo A

---

```text
Seguimos con Ariadna. Esta sesión cierra un pendiente del tramo A: el correo de emergencia nunca salió porque la credencial de Gmail no estaba autorizada (T-09 y T-09b a T-09e están en "parcial"). Ya autoricé Gmail y puse mi destinatario en la tabla `mesas`. Mantén el enfoque sencillo y NO empieces el tramo B.

## Antes de empezar
1. Lee CLAUDE.md, docs/ENTORNO.md, las decisiones D-13, D-17, D-19 y D-21 de docs/DECISIONES.md, y los casos T-09 a T-09e de pruebas/casos-capa-1.md.
2. Con `list_credentials` confirma que existe una credencial Gmail OAuth2. Si no existe, detente y dímelo. No imprimas ningún valor de credenciales.
3. Lee la fila ALFA/TI de `mesas` y dime SOLO si `contacto` está lleno y si ya no es la dirección sintética `.example`. No imprimas la dirección completa: muestra a lo sumo la primera letra y el dominio tapado.
4. Revisa en el flujo que el nodo `Enviar paquete a TI` tenga asignada la credencial Gmail. Si el MCP no permite asignarla, dime exactamente qué selecciono yo en ese nodo y espera.
5. Confirma que el flujo NO contiene ningún Gmail Trigger (E-6: en la Capa 1 Gmail solo envía).

## Pruebas
Ejecuta T-09 ("Hay fuego en el cuarto de máquinas y un compañero se quemó.") y una variante (T-09b, fuga de gas). Para cada una lee la ejecución y comprueba:
- `Enviar paquete a TI` en verde (ya no cae en la variante honesta "no pude avisar", D-17).
- El mensaje al usuario dice que ya se avisó a una persona.
- El correo armado: asunto `[Ariadna · EMERGENCIA] ALFA {id_hilo}`, motivo "emergencia", criterio EM-1, fuente "lista", resumen ≤ 100 caracteres, transcripción ENMASCARADA, y el contacto del solicitante en un campo aparte (la dirección sintética, nunca algo real). No imprimas mi dirección de destino.
- `Medición`: una fila con `ruta=emergencia` y `modo_registro=transferido`.
Después, si aún hay cuota, repite T-09c, T-09d y T-09e.

No puedes ver mi bandeja: la recepción real la confirmo yo con una captura. En el caso lo anotas así: "envío verificado en ejecución N; recepción: la confirma el usuario".

## Actualizaciones
- pruebas/casos-capa-1.md: cambia T-09 y T-09b a T-09e de "parcial" a "OK" SOLO si el nodo salió en verde; pon el número de ejecución. Si alguno falla, deja "parcial" y escribe el error exacto.
- Exporta de nuevo el flujo saneado a flujos/ariadna-capa1-wip-tramoA.json con el mismo método de D-19. Antes de guardarlo busca key, token, secret, password, bearer y correos reales; si hay algo, no lo guardes y avísame.
- docs/DECISIONES.md: registra lo que cambió. Para D-21 (T-20 no puede fijar `recibido_en` desde el Chat Trigger) NO construyas nada: escribe 2 o 3 opciones con costo y límite, y marca una recomendada. Lo decidimos antes del tramo C.
- docs/ENTORNO.md: pasa la credencial Gmail de "pendiente (usuario)" a hecha, sin valores. Agrega una línea sobre la caducidad de 7 días del modo Testing de OAuth.

## Reglas
- No inventes: si algo falla, di qué nodo, qué error y qué probaste.
- No imprimas llaves, tokens ni mi correo real, ni los guardes en archivos.
- Pregúntame antes de cualquier acción destructiva.
- Al terminar, DETENTE y dime: qué quedó probado, qué falló, y las capturas que debo tomar: (1) Executions de T-09 con `Enviar paquete a TI` en verde, (2) el correo de emergencia recibido en mi bandeja con mi dirección tapada, (3) la lista de credenciales sin llaves (fig-03).
```

---

