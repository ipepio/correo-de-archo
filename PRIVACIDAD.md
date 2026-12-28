# Política de privacidad de Correo de Archo

Vigente desde el 29 de diciembre de 2026.

Correo de Archo funciona en tu ordenador. No tiene servidores propios: quien la desarrolla no recibe tus mensajes, tus contactos ni tus claves.

## Qué datos usa

- **Tu dirección de correo**, para identificar la cuenta.
- **Tus mensajes y archivos adjuntos**, para mostrarlos, buscarlos, marcarlos como leídos o destacados, responderlos y reenviarlos.
- **Lo que escribes**, para enviarlo a los destinatarios que indiques.

No hay publicidad, estadísticas de uso ni seguimiento. Tus datos no se venden ni se ceden. Esta versión tampoco envía tu correo a ningún servicio de inteligencia artificial, y tus datos no se usan para crear, mejorar ni entrenar modelos.

## Acceso a tu cuenta de Google

La aplicación pide un solo permiso, `https://mail.google.com/`. Lo usa para saber la dirección de la cuenta y para leer y enviar correo con IMAP y SMTP. Google lo describe de forma amplia e incluye borrar mensajes; esta versión no tiene esa función.

El acceso se concede en tu navegador, en la página de Google. Con ese acceso, la aplicación nunca ve tu contraseña de Google.

El uso y la transferencia de la información recibida de las API de Google cumplen la [Política de Datos del Usuario de los Servicios de las API de Google](https://developers.google.com/terms/api-services-user-data-policy), incluidos los requisitos de uso limitado.

## Qué se guarda, dónde y hasta cuándo

Todo se queda en tu ordenador.

- **En la configuración de la aplicación:** tu nombre, tu dirección, el proveedor y sus servidores, hasta que quites la cuenta. También si prefieres ver siempre las imágenes externas.
- **En el almacén de claves del sistema:** la clave que mantiene la sesión, hasta que quites la cuenta. Si el sistema no tiene almacén, no se guarda y habrá que volver a entrar.
- **En memoria, hasta cerrar la aplicación:** los mensajes cargados y los borradores.
- **En la caché de la aplicación:** pueden quedar copias de las imágenes externas que hayas pedido ver. No se borran al quitar la cuenta.
- **En la carpeta que elijas:** los archivos adjuntos que decidas guardar.

## Cómo se protegen

La conexión con tu proveedor de correo va siempre cifrada. La clave de la sesión solo se guarda en el almacén de claves del sistema, nunca en un archivo de la aplicación. Los mensajes con formato se muestran aislados, sin ejecutar código.

## Con quién se conecta

- Con tu proveedor de correo, para entrar, leer y enviar.
- Con la base pública de configuración de Thunderbird, si no reconoce tu proveedor. Solo envía el dominio, es decir, lo que va detrás de la arroba.
- Con los servidores de las imágenes externas de un mensaje, solo si pides verlas. Esos servidores verán tu dirección IP, y quien envió el mensaje puede saber que lo has abierto.

Los enlaces que pulses se abren en tu navegador.

## Cómo borrar los datos y retirar el acceso

- Al quitar una cuenta en la aplicación se borran su configuración y su clave de ese ordenador. Tu correo sigue en tu proveedor.
- Para borrar también la caché y tus preferencias, cierra la aplicación y elimina su carpeta de datos. En Linux es `~/.local/share/org.archo.mail`.
- Para retirar el permiso de Google, abre [las conexiones de tu cuenta](https://myaccount.google.com/connections) y elimina Correo de Archo.

## Cambios y contacto

Si cambia el uso de los datos, esta página se actualizará antes de publicar la versión que lo incluya.

Para cualquier consulta, abre una [incidencia en GitHub](https://github.com/ipepio/correo-de-archo/issues). Es pública: no incluyas datos personales ni el contenido de tus mensajes.
