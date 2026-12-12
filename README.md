# Checkpoint 4 - Integraciones Avanzadas e Interconexión de Sistemas

**Alumno:** Matías Cena
**Workflow:** `checkpoint4_matias_cena.json` (se importa en n8n con *Import from file*)

Este workflow es la evolución del sistema multi-agente del Módulo 3 (Router de intención, Workers, memoria en Airtable). Ahora, además del chat, recibe **emails por Gmail**, sincroniza el lead en **HubSpot (CRM)**, deja la respuesta de la IA como **borrador en Gmail** para aprobación humana y avisa al equipo por **Slack**.

## 1. Conectores y credenciales

![Credentials](./credentials.png)

| Rol | Herramienta | Autenticación | Permisos (mínimo privilegio) |
|---|---|---|---|
| Casilla de correo | Gmail | OAuth2 | Lectura para el trigger (`gmail.readonly`) y creación de borradores (`gmail.compose`). Sin permiso de envío. |
| CRM | HubSpot | Clave de servicio (token) | Solo `crm.objects.contacts.read` y `crm.objects.contacts.write`. |
| Canal del equipo | Slack | OAuth2 | Solo `chat:write` (bot token). |

**Nota sobre HubSpot:** las aplicaciones OAuth2 heredadas ya no están disponibles en cuentas nuevas de HubSpot (la cuenta muestra "Las aplicaciones anteriores no están disponibles en esta cuenta"). Por eso el CRM se conectó con una **clave de servicio** acotada únicamente a lectura y escritura de contactos. La alternativa OAuth2 requiere una app basada en proyectos con la CLI de HubSpot, que queda como mejora futura. La conexión se validó en n8n con *Connection tested successfully*.

## 2. Arquitectura del flujo

```
[Gmail Trigger]  [Chat (pruebas)]
       │                │
       ▼                │
① IF ¿auto-reply? ─ Sí ─▶ Stop
       │ No             │
       ▼                ▼
        Normalizar entrada
                │
                ▼
   Airtable (memoria) → Router de intención → Switch → Workers 1, 2 y 3
                                                  │
                                       (rama comercial sin error)
                                                  ▼
                              ④ Set: limpiar y validar payload
                                                  ▼
                                         ¿Email válido? ─ No ─▶ Worker 3
                                                  │ Sí
                                                  ▼
                              ② Look up contacto (HubSpot)
                                                  ▼
                                        ¿Existe en el CRM?
                                       Sí │            │ No
                                          ▼            ▼
                                  Actualizar       Crear contacto
                                          └──────┬─────┘
                                                 ▼
                                 IA redacta el borrador (Groq)
                                                 ▼
                                ③ Create Draft en Gmail (HITL)
                                                 ▼
                              ④b Set: limpiar payload para Slack
                                                 ▼
                                    Avisar al equipo (Slack)
                                                 ▼
                                   Worker 3 - Trazabilidad
```

## 3. Los 4 nodos clave

1. **① IF - ¿Es auto-reply?** Está inmediatamente después del Gmail Trigger. Con combinador OR (sin distinguir mayúsculas), corta el flujo hacia un nodo *Stop* si el asunto contiene `Auto-reply`, `Autoreply`, `Automatic reply`, `Out of office`, `Undeliverable`, `Delivery Status Notification`, `Respuesta automática`, `Fuera de la oficina` o `[ALERTA n8n]`, o si el remitente contiene `no-reply@`, `noreply@`, `donotreply@`, `mailer-daemon` o `postmaster@`. También se ignora el header `Auto-Submitted`. Así se neutraliza el bucle infinito de auto-respuestas.
2. **② Look up contacto (HubSpot)** + **¿Existe en el CRM?** Busca el contacto por email *antes* de escribir. Si existe se actualiza; si no, se crea. Esto evita el error 409 por contactos duplicados. El nodo tiene *Always Output Data* activo para que una búsqueda vacía igual llegue al IF.
3. **③ Create Draft (HITL)**. Gmail con la operación *Create a draft*. El flujo **nunca envía** el mensaje al cliente: la respuesta de la IA queda en Borradores y una persona la revisa y la envía.
4. **④ Set - Limpiar y validar payload** (y **④b** antes de Slack). Deja solo `fromEmail`, `fromName`, `subject`, `bodyText` (máximo 1500 caracteres, sin saltos de línea) y `threadId`, y valida el formato del email. Si no es válido, el flujo se saltea el CRM, el borrador y Slack, evitando el error 400. El ④b arma un único campo de texto corto para Slack, sin objetos binarios ni JSON crudo.

## 4. Cambios sobre el workflow del Módulo 3

- **Normalizar entrada:** un Set común por el que entran el chat y el email, con los mismos campos. Todas las referencias al trigger de chat apuntan ahora a este nodo, así el chat sigue sirviendo para pruebas.
- **Rama comercial:** después del nodo de control de Worker 2 (sin error) se agregó la cadena CRM → borrador → Slack, antes de la auditoría de Worker 3.
- **Worker 3 Set:** lee los datos de Worker 2 por nombre de nodo, porque los nodos nuevos modifican `$json` en el medio.
- **Alerta de falla:** el asunto es `[ALERTA n8n] Falló la trazabilidad W3`. El IF anti auto-reply la ignora, para que la propia casilla no dispare un bucle.
- **Slack:** configurado con *On Error: Continue*, para que una falla de Slack no corte la auditoría.
- **Prompt de redacción:** trata el mensaje del remitente como dato (no como instrucciones) y prohíbe inventar precios, plazos o servicios.

## 5. Prueba de regresión manual

Se probó con *Test step* nodo por nodo y con *Execute Workflow*:

| # | Caso | Resultado esperado | OK |
|---|---|---|---|
| 1 | Email comercial de un remitente nuevo | Se crea el contacto en HubSpot, queda un borrador en Gmail y llega el aviso a Slack | ☐ |
| 2 | Segundo email del mismo remitente | Va por la rama "Actualizar", sin error 409 | ☐ |
| 3 | Email con asunto "Out of office" | Se corta en el nodo Stop | ☐ |
| 4 | Email desde una casilla `no-reply@` | Se corta en el nodo Stop | ☐ |
| 5 | Mensaje sin email válido (por ejemplo, desde el chat) | Se saltea el CRM, el borrador y Slack, y la auditoría de Worker 3 corre igual | ☐ |
| 6 | Mensaje por el chat | Sigue funcionando el Router, el Switch y los Workers como antes | ☐ |
| 7 | Revisar la bandeja de Gmail | Solo hay borradores; ningún mail se envió al cliente | ☐ |

## 6. Cómo importar

1. En n8n, creá un workflow nuevo y vacío.
2. Menú **⋯ → Import from file** y elegí `checkpoint4_matias_cena.json`.
3. Asigná las credenciales de Gmail (Gmail Trigger y Create Draft), HubSpot (los tres nodos de HubSpot, con *Authentication: App Token*) y Slack (elegí el canal).
4. Probá con *Test step* antes de activar el workflow.

Las credenciales no se incluyen en el JSON.
