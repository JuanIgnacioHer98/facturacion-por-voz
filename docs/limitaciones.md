# Limitaciones conocidas

- **Un solo usuario y una sola cuenta de Holded.** El token de Holded y el ID de Telegram autorizado están fijos en el flujo. Para varios clientes haría falta una tabla con las credenciales de cada uno.
- **`/cancelar` cancela todo.** Cierra *todas* las ejecuciones en espera del workflow, no solo las de un usuario. No deshace lo ya creado en Holded (cliente o borrador).
- **Solo clientes con Holded.** No sirve para quien factura con la aplicación gratuita de la Agencia Tributaria (no tiene API).
- **Búsqueda de clientes por prefijo de nombre.** "Cliente Prueba" encuentra "Cliente Prueba SL", pero "Prueba SL" no. Puede crear duplicados si el nombre se dice distinto.
- **IDs de IVA** distintos de `s_iva_21` sin verificar en la documentación; comprueba los de tu cuenta.
- **El PDF de un borrador** puede no estar disponible según cómo trate Holded los borradores; si falla, el aviso de errores lo mostrará.
- **Las esperas no caducan** salvo que configures un límite de tiempo en los nodos de Telegram.
- **No hay seguimiento de cobros.** Saber si el cliente ha pagado requiere conectar el banco a Holded o usar los webhooks de pagos.
- **Datos personales.** Si lo ofreces a terceros, guardarás tokens y datos de facturas de otras personas: hay implicaciones de RGPD que conviene consultar.
