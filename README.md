<p align="center">
  <img src="assets/banner.png" alt="Facturación por voz" width="100%">
</p>

# Facturación por voz

Un bot de Telegram que crea facturas en [Holded](https://www.holded.com) a partir de **un audio o un mensaje de texto**.

Dices el cliente, las líneas, los importes y el IVA. La IA extrae los datos, tú los confirmas y el flujo crea la factura en borrador, te manda el PDF para revisarlo, la aprueba cuando tú lo decides y la envía por email al cliente.

> **Principio de diseño:** la IA solo *entiende y propone*. Todas las acciones que crean o envían algo (cliente, factura, email) las ejecutan nodos fijos y **solo tras un clic de confirmación** del usuario.

> ⚠️ Es un proyecto personal / prueba de concepto. No es asesoramiento fiscal. Pruébalo siempre con un cliente ficticio antes de usarlo con facturas reales.

---

## Cómo funciona

```mermaid
flowchart TD
    A[Telegram: audio o texto] --> U{¿Usuario autorizado?}
    U -- no --> X[Se ignora]
    U -- sí --> S{Tipo de mensaje}
    S -- audio --> T[Gemini transcribe]
    S -- texto --> E
    S -- /cancelar --> C[Cierra operaciones pendientes]
    T --> E[Information Extractor<br/>Gemini]
    E --> F{¿Faltan datos?}
    F -- sí --> Q[Pregunta por Telegram] --> E
    F -- no --> R[Resumen con botones]
    R -- Corregir --> K[Corrección en texto] --> E
    R -- Crear borrador --> B{¿Existe el cliente en Holded?}
    B -- no --> N[Pide NIF y confirma<br/>crear cliente] --> I
    B -- sí --> I[Crea factura en borrador]
    I --> P[Envía el PDF por Telegram]
    P --> AP{¿Apruebo?}
    AP -- sí --> AA[Aprueba en Holded] --> NU[Avisa con el número]
    NU --> M{¿Enviar por email?}
    M -- sí --> EM[Holded envía el email]
```

### Qué puedes decirle

| Dato | Obligatorio | Ejemplo |
|---|---|---|
| Cliente (y NIF si es nuevo) | Sí | "Talleres García, NIF B12345678" |
| Líneas: concepto, unidades, precio sin IVA | Sí | "diseño de logotipo, 1 unidad, 450 euros" |
| IVA y descuento de cada línea | No | "IVA 21, con un 10 % de descuento" |
| Fecha, vencimiento, notas, email | No | "vencimiento a 30 días" |

Ejemplo completo:

> *"Factura para Talleres García, NIF B12345678. Primera línea: diseño de logotipo, 1 unidad, 450 euros, IVA 21. Segunda línea: mantenimiento web, 3 meses, 80 euros al mes, IVA 21, con un 10 % de descuento. Vencimiento a 30 días."*

## Funciones

- 🎙️ Audio o texto, con el mismo flujo.
- 🧠 Extracción estructurada con Gemini y detección de datos que faltan.
- ✋ Doble confirmación: resumen antes de crear y PDF antes de aprobar.
- ✏️ Corrección en lenguaje natural ("cambia el precio de la primera línea a 500").
- 👤 Alta de cliente nuevo con NIF obligatorio.
- 📄 Borrador → PDF → aprobación → email, todo desde Telegram.
- 🛑 `/cancelar` cierra las operaciones pendientes.
- 🔒 Solo responde a los usuarios de Telegram autorizados.
- 🚨 Workflow aparte que te avisa por Telegram si algo falla.

## Stack

| Pieza | Para qué |
|---|---|
| [n8n](https://n8n.io) | Orquestación del flujo (probado en 2.x, autoalojado) |
| Telegram Bot API | Interfaz con el usuario |
| Google Gemini | Transcripción y extracción de datos |
| Holded API v2 | Clientes, facturas, PDF, aprobación y email |

## Instalación rápida

1. Importa `workflows/facturas-telegram-holded.json` en n8n (menú ⋯ → *Import from file*).
2. Importa `workflows/avisos-de-error.json` y actívalo.
3. Crea tus credenciales (Telegram, Gemini, Holded, n8n API) y asígnalas a los nodos.
4. Sustituye `TU_ID_DE_TELEGRAM` en el nodo **¿Usuario autorizado?** (y en el workflow de errores).
5. Verifica los IDs de IVA de tu cuenta y activa el workflow.

Guía detallada en [`docs/configuracion.md`](docs/configuracion.md).

## Estructura del repositorio

```
├── workflows/
│   ├── facturas-telegram-holded.json   # flujo principal (54 nodos)
│   └── avisos-de-error.json            # avisos por Telegram si algo falla
├── docs/
│   ├── configuracion.md                # puesta en marcha paso a paso
│   ├── decisiones.md                   # decisiones de diseño y lecciones
│   └── limitaciones.md                 # lo que NO hace (todavía)
└── assets/                             # banner
```

## Limitaciones

Es un proyecto para **un solo usuario y una sola cuenta de Holded**. No está preparado para varios clientes ni para producción. Detalle en [`docs/limitaciones.md`](docs/limitaciones.md).

## Hoja de ruta

- [ ] Aviso en Telegram cuando el cliente paga
- [ ] Registro de facturas en una hoja de cálculo
- [ ] Soporte multicliente (credenciales por usuario)
- [ ] Botones con clientes parecidos cuando la búsqueda da varios

## Licencia

[MIT](LICENSE)
