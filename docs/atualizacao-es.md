<p align="center">
  <a href="atualizacao.md"><strong>🇧🇷&nbsp;Português</strong></a> &nbsp;
  <a href="atualizacao-en.md"><strong>🇺🇸&nbsp;English</strong></a> &nbsp;
  <kbd>🇪🇸&nbsp;Español</kbd> &nbsp;
  <a href="atualizacao-ja.md"><strong>🇯🇵&nbsp;日本語</strong></a> &nbsp;
  <a href="atualizacao-zh.md"><strong>🇨🇳&nbsp;简体中文</strong></a>
</p>

[AI Universe](es.md) / Instalación y actualización &nbsp; · &nbsp; [Guía rápida](guia-es.md)

# Cómo instalar y actualizar AI Universe en Windows x64

| Situación | Opción |
| --- | --- |
| Primera instalación | [Instalador 2.0.3](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-Setup-2.0.3.exe) |
| Prefiero abrir el programa sin crear accesos directos | [Ejecutable 2.0.3](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-2.0.3.exe) |
| Ya uso AI Universe 1.x | [Conservar el perfil anterior](#ya-uso-la-versión-1x) |
| Ya uso la edición en Rust | [Consultar actualizaciones en la aplicación](#cómo-funciona-el-aviso) |

## Ya uso la versión 1.x

**La primera vez que abras la edición en Rust, verás un perfil independiente.** Al sustituir el ejecutable, la carpeta anterior se conserva en el disco. La versión 2.0.3 no migra automáticamente las conversaciones, los inicios de sesión, la configuración ni las copias de seguridad de GitHub de la edición 1.x.

1. Termina las tareas en curso, cierra la aplicación y comprueba que su icono haya desaparecido de la bandeja del sistema, junto al reloj.
2. Pulsa `Win+R`, pega `%LOCALAPPDATA%\AI-Universe-Dados` y pulsa Enter. Guarda una copia de esa carpeta en un lugar privado. Guarda los archivos de tus proyectos por separado.
3. Abre la versión oficial 1.4.1 y espera a que compruebe si hay actualizaciones. Si lo prefieres, ciérrala y ejecuta el instalador del enlace de arriba. Basta con elegir una de las dos formas de actualizar.
4. Configura tus cuentas en la nueva edición. Usa **Sincronizadas** para localizar las sesiones compatibles de Codex y Claude Code que ya están en el equipo.

Para consultar una conversación de la edición anterior, puedes abrir el [ejecutable oficial 1.4.1](https://github.com/Dounty67/AI-Universe/releases/download/v1.4.1/AI-Universe-1.4.1.exe) en otra carpeta y posponer el aviso. No sobrescribas el perfil de la edición en Rust con archivos internos de la versión 1.x.

## Primera instalación

Abre el instalador. **Install** (Instalar) usa la cuenta actual de Windows sin exigir una instalación para todos los usuarios. **Customize** (Personalizar) te permite elegir los accesos directos. Si el programa está abierto, termina las solicitudes pendientes y usa **Ctrl+Q** para salir antes de volver a intentarlo.

[![Instalador con las opciones Instalar y Personalizar](v2/instalador.png)](v2/instalador.png)

El ejecutable independiente también guarda datos en `%LOCALAPPDATA%\AI-Universe-Rust`. Si solo trasladas el EXE a otro equipo, las conversaciones y las credenciales se quedan en el equipo de origen. Para recibir actualizaciones, guarda el EXE en una carpeta en la que tengas permiso de escritura.

## Cómo funciona el aviso

Con la comprobación automática activada y acceso a GitHub, la aplicación busca actualizaciones unos 25 segundos después de abrirse y luego cada seis horas. En la edición en Rust, el aviso solo aparece si hay una versión más reciente y **como máximo una vez cada 24 horas**, incluso si reinicias la aplicación. También puedes posponer el recordatorio 24 horas.

- **En la versión oficial 1.4.1**, el aviso de actualización ofrece la nueva versión a través del canal estable. Antes de aceptar, haz la copia de seguridad indicada arriba. Las versiones de prueba sin ese canal requieren el instalador.
- **En la edición en Rust**, usa **Configuración → Actualizaciones** para buscar actualizaciones al instante o cambiar tu preferencia. Lee las notas y selecciona **Descargar actualización**. Después de guardar tu trabajo, elige **Reiniciar e instalar**.

[![Ejemplo del aviso de actualización de la edición en Rust](v2/atualizacao.png)](v2/atualizacao.png)

*Ejemplo de la ventana con una versión futura simulada. Consulta la versión disponible en la [página de lanzamientos](https://github.com/Dounty67/AI-Universe/releases/latest).*

## Cómo verificar la descarga

Compara el SHA-256 del archivo descargado con el valor de la línea que lleva el mismo nombre en [SHA256SUMS.txt](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/SHA256SUMS.txt). Abre PowerShell en la carpeta donde guardaste el archivo y ejecuta el comando correspondiente.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AI-Universe-Setup-2.0.3.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AI-Universe-2.0.3.exe"
```

Si los valores no coinciden, descarta el archivo descargado y vuelve a la [página oficial de la versión](https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.3). El actualizador de la edición en Rust verifica la firma Ed25519 del manifiesto, el origen del paquete, el tamaño y el SHA-256. Esta firma es específica del actualizador. Es posible que Windows muestre un aviso de editor desconocido al abrir el EXE.

## Solución de problemas

| Qué ha pasado | Qué comprobar |
| --- | --- |
| La ventana desapareció al cerrarla | Haz clic en el icono del zorro junto al reloj o abre el acceso directo. Para salir del todo, usa **Ctrl+Q**. |
| La ventana se ve negra al volver a abrirla | Comprueba que usas la versión 2.0.3. Si el problema persiste, anota cómo volviste a abrir la ventana y la escala de pantalla de Windows. |
| La lista de chats está vacía | Comprueba la edición y el perfil de Windows. Los archivos de la versión 1.x y los de la edición en Rust se guardan en carpetas distintas. |
| No apareció el aviso | Comprueba si hay una versión posterior a la instalada, si la comprobación automática está activada y si se pospuso el aviso. En la edición en Rust, busca actualizaciones manualmente. |
| La aplicación no se reinicia para instalar la actualización | Termina las llamadas y las tareas, completa los inicios de sesión u operaciones pendientes y comprueba que puedas escribir en la carpeta del EXE. |
| No encuentro una sesión sincronizada | Comprueba el perfil del cliente de origen y si el historial está en este equipo. Abre **Sincronizadas** y actualiza la lista. |

Para desinstalar el programa, ve a **Configuración de Windows → Aplicaciones → Aplicaciones instaladas → AI Universe → Desinstalar**. Los datos del perfil se conservan en el equipo.

[Informar de un problema](https://github.com/Dounty67/AI-Universe/issues) · Incluye la versión, los pasos para reproducir el problema y el resultado esperado. Oculta en las capturas las conversaciones, las direcciones de correo, las rutas personales, las claves y los códigos de acceso.
