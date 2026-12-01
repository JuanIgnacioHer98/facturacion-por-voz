# Configuración paso a paso

## 1. Requisitos

- n8n 2.x accesible desde internet con **HTTPS** (Telegram y los nodos de espera necesitan un webhook público). En local, un túnel y la variable `WEBHOOK_URL`.
- Un bot de Telegram (créalo con [@BotFather](https://t.me/BotFather)).
- Una clave de API de Google Gemini.
- Una cuenta de Holded con API v2.

## 2. Credenciales

| Credencial en n8n | Dónde se usa |
|---|---|
| Telegram API | Todos los nodos de Telegram, en los dos workflows |
| Google Gemini (PaLM) API | *Analyze audio* y *Google Gemini Chat Model* |
| Header/Bearer Auth (Holded) | Todos los nodos HTTP Request hacia `api.holded.com` |
| n8n API | Solo para `/cancelar` (*Buscar esperas pendientes* y *Cerrar espera*) |

### Token de Holded

Crea el token en Holded → Configuración → Desarrolladores → Credenciales. Se muestra **una sola vez**: cópialo entero. Permisos mínimos:

- Contactos: lectura y escritura (`contacts:contacts.read`, `contacts:contacts.write` o `.full`)
- Facturas: `sales:invoices.read` y `sales:invoices.write`
- Impuestos: `accounting:taxes.read`

Un 403 con el mensaje *Insufficient permissions* indica el permiso que falta.

## 3. Tu ID de Telegram

El nodo **¿Usuario autorizado?** compara el remitente con una lista. Sustituye `TU_ID_DE_TELEGRAM` por tu ID numérico (lo verás en la salida del *Telegram Trigger* al escribirle al bot). Para varios usuarios: `['111','222']`.

Haz lo mismo en el workflow `avisos-de-error.json` (campo *Chat ID*).

## 4. IDs de IVA

El flujo envía impuestos como `s_iva_21`, `s_iva_10`, etc. Solo `s_iva_21` aparece en la documentación de Holded; el resto está deducido. Comprueba los reales de tu cuenta con:

```
GET https://api.holded.com/api/v2/taxes
```

y corrige la expresión del nodo **Crear factura en Holded** si difieren.

## 5. Workflow de errores

1. Importa y activa `avisos-de-error.json`.
2. En el workflow principal: Ajustes → *Error workflow* → elige "Avisos de error (Telegram)".

## 6. Activar

Activa el workflow principal (modo producción: los webhooks de test usan otra URL). Si tienes una versión de prueba anterior con el mismo bot, **desactívala**: un bot no puede tener dos triggers activos.

## 7. Pruebas recomendadas

1. Texto completo con un cliente que ya existe, hasta aprobar.
2. Cliente nuevo sin NIF (debe pedirlo).
3. Texto incompleto, sin precio (debe preguntar).
4. Botón **Corregir** y cambio de un precio.
5. Audio largo con varias líneas.
6. `/cancelar` con una confirmación pendiente.
7. Mensaje desde otra cuenta de Telegram (debe ignorarse).

Usa siempre un cliente ficticio y borra los datos de prueba en Holded al terminar.

## Problemas frecuentes

| Síntoma | Causa probable |
|---|---|
| 403 en Holded | Falta un permiso en el token |
| 422 al crear la factura | ID de impuesto distinto al de tu cuenta |
| El bot no responde | ID de Telegram incorrecto o workflow sin activar |
| Los botones no responden | n8n sin URL pública HTTPS (`WEBHOOK_URL`) |
| Error en *Analyze audio* | Modelo no disponible o campo binario distinto de `data` |
