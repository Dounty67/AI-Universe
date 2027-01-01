<p align="center">
  <a href="guia.md"><strong>🇧🇷&nbsp;Português</strong></a> &nbsp;
  <a href="guia-en.md"><strong>🇺🇸&nbsp;English</strong></a> &nbsp;
  <kbd>🇪🇸&nbsp;Español</kbd> &nbsp;
  <a href="guia-ja.md"><strong>🇯🇵&nbsp;日本語</strong></a> &nbsp;
  <a href="guia-zh.md"><strong>🇨🇳&nbsp;简体中文</strong></a>
</p>

[AI Universe](es.md) / Guía rápida &nbsp; · &nbsp; [Instalación y actualización](atualizacao-es.md)

# Guía de AI Universe para Windows

## Elige el idioma

Pulsa `Ctrl+,` y abre **General → Idioma**. En **Automático**, AI Universe usa el idioma de pantalla de Windows al iniciarse. Si ese idioma no está en la lista, la interfaz se abre en inglés.

Elige **Português (Brasil)** (portugués de Brasil), **English** (inglés), **Español**, **日本語** (japonés) o **简体中文** (chino simplificado). El cambio se aplica al instante y se guarda en el perfil. Los mensajes anteriores y los nombres de los archivos se mantienen como están.

[![Configuración → General → Idioma](v2/idioma-es.png)](v2/idioma-es.png)

## Elige cómo trabajar

| Opción | Qué preparar | Cuándo usarla |
| --- | --- | --- |
| **IA local** | Descarga un modelo en **Configuración → IA local**. Espera a que termine la verificación y selecciónalo con `Ctrl+M`. | Para hacer pruebas con texto en la CPU, incluso sin conexión después de la descarga. |
| **Codex o Claude Code** | Instala el cliente correspondiente e inicia sesión. Abre **Sincronizadas** para buscar conversaciones de este PC. | Para continuar una sesión de la herramienta original. |
| **OpenCode** | Configura el cliente, el proveedor y el modelo. Comprueba el acceso a la carpeta del proyecto. | Para analizar archivos e implementar cambios con herramientas compatibles. |
| **Conexiones** | Configura el servidor y las credenciales que requiera. | Para usar un servicio compatible o un servidor local que ya esté en ejecución. |

El programa no incluye suscripciones, créditos ni claves. Las funciones disponibles dependen de la opción que elijas. En **Perfil y uso**, comprueba la cuenta y el espacio seleccionados. La aplicación muestra las cuotas y las fechas de renovación cuando el proveedor facilita esos datos. Que no aparezca el saldo no significa que el uso sea ilimitado.

## Haz una primera prueba

Para explorar archivos, abre una carpeta que conozcas con `Ctrl+O`, elige un agente con acceso de lectura, como OpenCode, y crea un chat. Si usas el modelo local integrado, pega el texto que quieras analizar directamente en el chat.

> Explica cómo se inicia este proyecto. Indica los archivos de entrada y propón una prueba sencilla. No modifiques nada.

Revisa las fuentes en el **Resumen**. Para hacer un cambio pequeño, elige **Construir** si está disponible. Pide que se modifique un archivo y abre **Cambios** para comparar las líneas antes de aceptar el resultado.

[![Chat con la lista de fuentes y agentes en el Resumen](v2/conversa.png)](v2/conversa.png)

La revisión puede incluir cambios que otra herramienta haya hecho mientras el agente trabajaba. La comparación puede omitir algunos archivos ocultos, carpetas generadas o partes de proyectos grandes. Revisa el estado de Git antes de restaurar cualquier archivo.

## Retoma una conversación

1. Pulsa `Ctrl+U`. Filtra por **Codex** o **Claude Code** y busca el nombre del proyecto. La aplicación lee los historiales locales compatibles de ese perfil.
2. Abre el chat. Los mensajes más recientes aparecen primero. Si la sincronización está activada, los bloques anteriores se cargan en segundo plano. Usa **Cargar mensajes anteriores** si todavía faltan partes de la conversación.
3. Haz clic en el botón de destino situado encima del campo de mensaje. Puedes volver a pulsarlo para cambiar tu elección.

| Destino | Dónde se guarda la respuesta |
| --- | --- |
| **Sesión original** | En el historial del cliente de origen, con su cuenta y su cuota. Evita enviar mensajes a la misma sesión desde dos ventanas al mismo tiempo. |
| **Copia en AI Universe** | En un chat independiente, con la IA que elijas. Revisa el contexto que vas a compartir antes de enviar el mensaje. |
| **Preguntar siempre** | Tú decides en cada envío. |

Si aparece **Ver envío**, usa **Actualizar historial** antes de repetir la solicitud. Es posible que la respuesta se haya guardado en el cliente de origen aunque haya fallado la conexión. La sincronización local no recupera automáticamente los chats que solo están en el sitio web de un proveedor.

## Razonamiento y archivos adjuntos

Abre **Razonamiento** junto al selector de IA. En los modelos compatibles, **Fast** aparece arriba y puede consumir más cuota. Si usas el mismo modelo de Codex, cambiar el nivel o activar y desactivar Fast conserva los permisos del chat.

Usa **+** o arrastra archivos de texto UTF-8 al chat. Con lectura local, Codex y OpenCode admiten hasta **32 MiB por archivo** y **64 MiB por solicitud**. Las copias temporales de archivos grandes están disponibles durante la solicitud. Las demás conexiones admiten hasta **4 MiB** de texto adjunto, según el límite de contexto del modelo.

Haz clic en una miniatura para abrir la foto o el vídeo que analizó la IA. La vista previa requiere que la herramienta confirme la lectura y que el archivo local siga disponible.

## Skills y subagentes

- **Skills** reúne instrucciones reutilizables. Revisa el origen y los requisitos de cada skill antes de instalarla. Las skills activas están disponibles en los chats compatibles. Para desactivar una, usa la lista **Activas**. Escribe `/` y parte del nombre para solicitar una skill concreta.
- **Skills → Actualizaciones** permite gestionar la biblioteca. Puedes activar las actualizaciones automáticas, limitarte a comprobar si hay novedades o desactivar la consulta. Si modificaste una instalación local, debes revisarla antes de sustituirla.
- Los **subagentes** se reparten las tareas compatibles. En modo automático, la IA puede decidir trabajar sola. Abre la lista en el Resumen de cada chat y elige un agente para consultar los detalles registrados en el cliente de origen. Cuanto más grande sea el equipo, más cuota de la cuenta podría consumir.

## Gestiona el contexto y la cola

En **chats locales y copias**, espera a que termine la respuesta y se vacíe la cola. Escribe `/contexto` para consultar el uso del historial y ajustar el límite de compactación automática. El valor predeterminado es **80 %**. El porcentaje indica cuánto espacio ocupa el historial en el envío que prepara la aplicación. El recuento de tokens varía según el modelo.

Cuando la aplicación acorta el historial que envía al modelo, aparece **Conversación optimizada**. Pasa el puntero por el aviso para comparar el tamaño del texto en bytes antes y después de la compactación.

Usa `/compactar` para acortar el contexto anterior en el próximo envío. Los dos últimos turnos se conservan completos y los mensajes permanecen en el historial. Usa `/expandir` para restaurar el contexto y `/contexto` para volver a activar la compactación automática si lo deseas. En la **sesión original** de una conversación sincronizada, Codex o Claude Code gestiona el contexto.

En **Configuración → General → Mientras la IA responde**, la opción **Esperar** mantiene la siguiente solicitud en la cola. Puedes editar o descartar el mensaje antes de que se envíe. **Redirigir** solicita que se interrumpa la tarea en curso y envía el mensaje cuando esta termina. El modo Persistent redirige la tarea sin mostrar la cola. Al interrumpir una tarea, se conserva lo que ya se haya guardado.

## Datos y permisos

- **Solo lectura** es el punto de partida de las sesiones originales. En OpenCode, **Analizar** respeta los permisos configurados en el cliente. El modo de planificación por sí solo no aísla los procesos.
- **Acceso total** permite ejecutar comandos, usar la red y modificar o eliminar archivos incluso fuera del proyecto. Confírmalo solo en un chat de confianza. El permiso se conserva al reiniciar en el mismo contexto. OpenCode puede conceder acceso total a los chats nuevos si marcaste **Recordar para todos los chats de OpenCode**. Para revocarla, interrumpe la tarea y selecciona un modo más restrictivo junto al botón **+**.
- El **perfil local** se guarda en `%LOCALAPPDATA%\AI-Universe-Rust`. Los chats y borradores pueden contener datos privados. Cuando usas un servicio externo, este puede recibir tu solicitud, el contexto que elijas, los archivos adjuntos y los resultados de las herramientas. Revisa también las instrucciones de las skills antes de enviar el mensaje.
- **Exportar** guarda el texto en Markdown para leerlo o en JSON para usarlo en **Proyectos → Importar chat**. Guarda por separado los archivos adjuntos, los archivos del proyecto y los historiales externos. El JSON del chat no sustituye una copia de seguridad completa del perfil.

## Novedades de la versión

Haz clic en el **icono de destellos junto a Cuentas y acceso**. Se abrirá el resumen de la versión instalada incluso sin conexión a internet. Para comprobar si hay una versión nueva, haz clic en **Actualizaciones** en esa ventana.

[![Novedades de AI Universe](v2/novidades.png)](v2/novidades.png)

## Atajos de teclado

| Acción | Teclas |
| --- | --- |
| Nuevo chat · buscar conversaciones | `Ctrl+N` · `Ctrl+K` |
| Abrir carpeta · elegir IA | `Ctrl+O` · `Ctrl+M` |
| Sincronizadas · Resumen | `Ctrl+U` · `Ctrl+L` |
| Aceptar sugerencia · mostrar comandos | `Tab` · `/` |
| Enviar · insertar una línea nueva | `Enter` · `Shift+Enter` |
| Interrumpir · salir de la aplicación | `Esc` · `Ctrl+Q` |

De forma predeterminada, al pulsar la **X**, la aplicación se minimiza en la bandeja del sistema y sigue trabajando. Para volver, haz clic en el icono junto al reloj o abre el acceso directo de nuevo. Para cambiar esta preferencia, abre **Configuración → General → Seguir en segundo plano**.

[Instalación y solución de problemas](atualizacao-es.md) · [Página de inicio](es.md)
