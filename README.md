# Faro para Windows

Faro es una aplicación de finanzas personales para Windows x64. Tus cuentas, movimientos y documentos se guardan en tu equipo.

[**Descargar Faro completo en ZIP**](https://github.com/mmaiglerjr/faro-windows/releases/latest/download/Faro-Windows-x64.zip) · [Descargar solo el instalador](https://github.com/mmaiglerjr/faro-windows/releases/latest/download/Faro-Setup.exe) · [Novedades y versiones](https://github.com/mmaiglerjr/faro-windows/releases)

## Instalación

1. Si ya tienes Faro, guarda los cambios y cierra sus ventanas.
2. Extrae el ZIP y abre **Faro-Setup.exe**. El archivo **LEEME.txt** contiene la guía de uso y recuperación.
3. Abre Faro desde Inicio. Si ya lo usabas con el mismo usuario de Windows, conservarás tus datos.

Necesitas Windows 10 u 11 x64, .NET Framework 4.8 y Microsoft Edge WebView2. El instalador carece de certificado comercial de Windows. Comprueba el origen de la descarga y la huella SHA-256 que figura en la versión publicada.

## Usar tus cuentas en otro ordenador

Faro funciona sin conexión. Desde la versión 1.5.0 puedes activar OneDrive si quieres tener tus datos en más de un equipo.

1. En el primer PC abre **Ajustes → OneDrive → Conectar OneDrive**. Usa tu cuenta personal de Microsoft y crea una clave para cifrar tus datos. Guarda esa clave en un lugar seguro.
2. Espera a que aparezca **Sincronizado**. En el segundo PC elige **Abrir desde OneDrive** y utiliza la misma cuenta y clave.
3. Revisa las cuentas y los movimientos antes de confirmar. Si el ordenador ya tenía datos, Faro conserva una copia local antes de sustituirlos.

La conexión a través del navegador permite usar Faro sin instalar el cliente de OneDrive. Basta una cuenta personal gratuita con [espacio disponible](https://support.microsoft.com/es-es/onedrive/microsoft-storage-quotas). Cada usuario guarda la copia cifrada en su propia cuenta. La sincronización también comparte las eliminaciones, por lo que conviene conservar una copia portátil independiente.

## Cambiar el tema

En **Ajustes → General** puedes elegir Claro, Oscuro u **Original**. Original recupera el fondo azul marino, las tarjetas azul pizarra y la gráfica turquesa de MiAppFinanzas. Cada equipo recuerda su propia elección.

## Recuperar una copia de MiAppFinanzas

Desde Faro 1.4.3 puedes importar archivos `.mifinanzas` de las versiones 1 y 2 de MiAppFinanzas. Si una importación falló, vuelve a elegir el archivo original después de actualizar Faro.

1. Pulsa **Recuperar una copia** en la bienvenida o entra en **Ajustes → Copias y datos → Importar MiAppFinanzas**.
2. Deja en blanco la contraseña de la copia y elige **Elegir archivo y verificar**. Si usabas bloqueo de acceso, Faro conserva su propia contraseña o te pide crear una.
3. Revisa los recuentos antes de confirmar. **La importación sustituye los datos del perfil.** Si ya tienes cuentas, Faro guarda antes una copia local. Actualizar el programa por sí solo conserva tus datos.

Las deudas y los cobros liquidados aparecen en **Deudas y cobros → Historial**. Las series retiradas conservan sus movimientos sin generar nuevas cuotas. Guarda el original en privado y crea una copia portátil cifrada de Faro. El archivo antiguo contiene datos en texto legible.

## Actualizaciones

Si tienes Faro 1.4.0 o una versión anterior, instala la versión actual desde el ZIP una vez. La versión 1.4.1 corrige la conexión del actualizador con GitHub en Windows.

Faro muestra **Actualizar Faro** en la parte inferior izquierda cuando detecta una nueva versión. Puedes ver las novedades y decidir cuándo instalarla. Faro verifica la firma de la actualización, comprueba el instalador y guarda una copia cifrada en tu equipo antes de reiniciarse.

En **Ajustes → Actualizaciones** puedes buscar versiones y desactivar la comprobación automática. La consulta a GitHub no incluye información financiera.

Este repositorio solo distribuye las versiones compiladas. El código fuente es privado. Los archivos automáticos de código fuente que genera GitHub contienen únicamente esta página.
