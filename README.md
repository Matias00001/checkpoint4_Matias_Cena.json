# Checkpoint 4 - Integraciones Avanzadas e Interconexión de Sistemas

**Alumno:** Matías Cena
**Archivo del workflow:** `checkpoint4_matias_cena.json` (importar en n8n con *Import from file*)

Evolución del workflow de Triage & Delegate (Módulo 3). Ahora, además del chat, el sistema recibe **emails**, sincroniza el lead en **HubSpot (CRM)**, deja un **borrador en Gmail** para aprobación humana y avisa al equipo por **Slack**.

## Credenciales (captura)

> Reemplazar esta línea por la captura de *Credentials* en n8n con las 3 conexiones activas.

![Credentials](./credentials.png)

| Servicio | Tipo | Scopes (mínimo privilegio) |
|---|---|---|
| Gmail | OAuth2 | En la credencial se activa *Custom Scopes* y se dejan solo `gmail.readonly` (leer el trigger) y `gmail.compose` (crear borradores). Se quitan `https://mail.google.com/` y `gmail.modify`, que n8n pide por defecto. |
| HubSpot | OAuth2 | `crm.objects.contacts.read` y `crm.objects.contacts.write`. Nada de deals, empresas ni administración. |
| Slack | OAuth2 | `chat:write` únicamente (más `chat:write.public` si el canal es público y el bot no fue invitado). |

## Los 4 nodos clave

1. **① IF - ¿Es auto-reply?** Va justo después del *Email entrante (Gmail Trigger)*. Si el asunto contiene Auto-reply, Autoreply, Automatic reply, Out of office, Undeliverable, Delivery Status Notification, Respuesta automática, Fuera de la oficina, o el remitente es `no-reply@`, `noreply@`, `donotreply@`, `mailer-daemon`, `postmaster@`, o el header `Auto-Submitted` es distinto de `no`, el flujo termina en *Stop*. Evita el bucle infinito.
2. **② Look up contacto (HubSpot)** + **¿Existe en el CRM?**: busca por email *antes* de crear. Si existe se actualiza; si no, se crea. Así no hay error 409 por duplicado.
3. **③ Create Draft (HITL)**: Gmail con la operación *Create Draft*. Nunca se usa *Send*. La IA redacta y una persona revisa y envía.
4. **④ Set - Limpiar y validar payload** (y **④b** antes de Slack): deja solo `fromEmail`, `fromName`, `subject`, `bodyText` (máx. 1500 caracteres, sin saltos de línea) y valida el formato del email (evita error 400). El ④b arma el mensaje corto que se envía a Slack, sin binarios ni JSON crudo.

## Cambios sobre el workflow original

- **Normalizar entrada**: un Set común que unifica chat y email (`sessionId`, `chatInput`, `fromEmail`, `subject`, `bodyText`...). Todas las referencias a `When chat message received` se apuntaron a este nodo, así el chat sigue funcionando para pruebas.
- **Rama comercial (If1, salida sin error)**: ahora pasa por ④ → ¿Email válido? → ② → ¿Existe? → Update/Create → IA redacta borrador → ③ → ④b → Slack → *Worker 3 Set* (la auditoría sigue funcionando).
- **Worker 3 Set**: lee `status` y `recordId` por nombre de nodo (`$('Execute Worker 2 - Notion')`), porque entre medio ahora hay nodos que cambian `$json`.
- **Alerta de falla**: el asunto pasó a `[ALERTA n8n] Falló la trazabilidad W3` y el IF anti auto-reply lo ignora, para que la casilla propia no dispare un bucle.
- **Slack** con `onError: continueRegularOutput`: si Slack falla, el pipeline de auditoría no se rompe.
- El prompt de redacción trata el mensaje del remitente como dato (no como instrucciones) y prohíbe inventar precios o compromisos.

## Prueba de regresión manual

1. Importar el JSON, asignar las 3 credenciales y elegir el canal de Slack.
2. Enviar un email normal con una consulta comercial → debe crearse/actualizarse el contacto, aparecer el borrador en Gmail y llegar el aviso a Slack.
3. Enviar de nuevo desde el mismo remitente → debe tomar la rama *Update* (sin 409).
4. Enviar un mail con asunto "Out of office" (o desde `no-reply@`) → debe cortarse en *Stop*.
5. Probar con el chat (*Test chat*) → debe seguir clasificando y registrando como antes.
6. Verificar que **no salió ningún email**: solo hay borradores.
