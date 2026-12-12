# Checkpoint 4 - Integraciones Avanzadas

**Alumno:** Matías Cena
**Archivo:** `checkpoint4_matias_cena.json`

Workflow de n8n que recibe un email, lo guarda como contacto en HubSpot, prepara una respuesta con IA como borrador en Gmail y avisa al equipo por Slack.

## Credenciales

![Credentials](./credentials.png)

- **Gmail** (casilla de correo): OAuth2.
- **HubSpot** (CRM): clave de servicio con permisos solo de contactos (`crm.objects.contacts.read` y `crm.objects.contacts.write`). Se usó clave de servicio porque las apps OAuth2 ya no están disponibles en cuentas nuevas de HubSpot.
- **Slack** (canal del equipo): OAuth2, solo permiso `chat:write`.

## Qué hace el workflow

1. **Gmail Trigger:** recibe el email.
2. **IF anti auto-reply:** si el asunto dice Auto-reply, Out of office o Undeliverable, o el remitente es `no-reply@`, corta el flujo. Evita el bucle infinito.
3. **Set de limpieza:** deja solo remitente, asunto y texto, y revisa que el email sea válido.
4. **Look up en HubSpot:** busca si el contacto ya existe. Si existe lo actualiza y si no lo crea (evita duplicados y el error 409).
5. **IA:** redacta la respuesta.
6. **Create Draft en Gmail:** guarda la respuesta como **borrador**. Nunca se envía sola; una persona la revisa.
7. **Set + Slack:** arma un mensaje corto y avisa al equipo.

## Prueba realizada

- Email normal: se crea el contacto, queda el borrador y llega el aviso a Slack.
- Mismo remitente de nuevo: actualiza el contacto, sin error.
- Email "Out of office" o de `no-reply@`: se corta en el IF.

## Cómo importarlo

En n8n: nuevo workflow vacío → menú **⋯** → **Import from file** → elegir el `.json`. Después elegir las credenciales de Gmail, HubSpot y Slack en sus nodos.
