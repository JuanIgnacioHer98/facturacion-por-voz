# Decisiones de diseño y lecciones aprendidas

## La IA entiende, el sistema ejecuta

Un agente de IA decide qué herramientas llamar y cuándo, y eso es justo lo que no se quiere cerca de una factura real. Por eso:

- Gemini solo transcribe y extrae datos (nodo *Information Extractor*).
- Todo lo que crea o envía algo lo hacen nodos fijos, detrás de una confirmación con botones.

## Dos vías de entrada, un único camino de extracción

Audio y texto convergen en un mismo campo `texto` y pasan por el mismo extractor. Así no se duplica la lógica y no hace falta ningún nodo de código para parsear respuestas.

## Datos que faltan

El extractor devuelve una lista `faltan`. Además, el flujo aplica una validación dura (cliente vacío, sin líneas o línea sin precio) para no depender de que el modelo avise. El bucle de preguntas reenvía al extractor los datos actuales más la respuesta del usuario, de modo que no se pierde información en la segunda pregunta.

## Doble confirmación

1. **Resumen** antes de crear nada ("¿Creo el borrador?"), con opción de corregir.
2. **PDF** del borrador antes de aprobar, porque aprobar asigna número de factura y no es fácil de deshacer.

## Cliente nuevo

La búsqueda de contactos de Holded es **por prefijo del nombre**, no por NIF. Para reducir duplicados, el extractor devuelve también `cliente_busqueda` (el nombre sin SL/SA) y, si no existe, el bot pide confirmación y NIF antes de crear el contacto.

## Lo que falló y lo que se aprendió

- **Permisos del token de Holded:** los tokens de la API v2 no heredan los permisos del usuario; cada módulo se elige al crearlo.
- **Documentación contradictoria:** la referencia de "crear contacto" y la de "buscar contacto" no coincidían sobre en qué campo va el NIF. Se validó contra los datos reales de la cuenta.
- **Referencias entre nodos:** tras las esperas de Telegram, `.item` deja de emparejar; se usa `.first()` / `.last()`.
- **Nombres de nodo duplicados** al copiar flujos (`Telegram Trigger1`) rompían referencias; conviene renombrar tras importar.

## Verifactu

El bot **no emite facturas por sí mismo**: las crea en Holded, y es el programa de facturación quien debe cumplir la normativa. Por eso el flujo nunca genera PDFs propios fuera de Holded. Los plazos de Verifactu han cambiado varias veces; consulta la fuente oficial y a un gestor.
