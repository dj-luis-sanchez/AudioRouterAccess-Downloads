# AudioRouterAccess

Programa accesible para Windows que captura el audio de las ventanas o programas que tú elijas y lo manda a otro dispositivo de salida, por ejemplo un cable de audio virtual para transmitir con VirtualDJ, OBS, Restream u otro programa. Está pensado para usarse por completo con el teclado y con lector de pantalla (NVDA), sin números en las listas ni pasos visuales.

> Versión 1.2.0. Cada versión se compila automáticamente en GitHub Actions. Los ejecutables no están firmados, así que Windows SmartScreen puede avisar. El comportamiento del audio no se ha probado en todos los equipos. Si algo falla, el programa escribe un archivo `error.log` que ayuda a corregirlo.

## Descarga

Ve a la sección **Releases** de este repositorio y baja la versión más reciente:
https://github.com/dj-luis-sanchez/AudioRouterAccess-Downloads/releases/latest

Hay dos formas de usar el programa:

- **Instalador** (`AudioRouterAccess-Setup.exe`): se instala en Archivos de programa, crea su acceso en el menú Inicio, aparece en "Agregar o quitar programas" para desinstalarlo y ofrece la casilla "Iniciar con Windows". Windows pide permiso de administrador una vez.
- **Portátil** (`AudioRouterAccess.exe`): es un solo archivo autónomo. No necesitas instalar .NET ni nada más. Solo ejecútalo.

Si SmartScreen dice "Windows protegió su PC": elige **Más información** y luego **Ejecutar de todos modos**. Pasa porque los programas no tienen firma digital de pago.

## Requisitos

- Windows 10 versión 2004 (build 19041) o posterior, 64 bits. Windows 11 también sirve.
- Un dispositivo de salida de destino distinto del dispositivo que se captura. Lo más común es un cable de audio virtual (por ejemplo VB-Cable) o una segunda tarjeta de sonido.
- Un lector de pantalla es opcional. El programa está diseñado pensando en NVDA.

## Qué hace

- **Captura por ventana.** Marcas con la barra espaciadora las ventanas cuyo audio quieres capturar. Cada ventana captura el audio de su propio programa (por proceso, incluidos sus procesos hijos).
- **Tres modos** (combo Modo, F11):
  - *Solo lo marcado*: captura únicamente lo que marcaste.
  - *Todo Windows excepto lo marcado*: captura todo programa que esté sonando menos lo que marcaste. NVDA siempre queda fuera.
  - *Todo el dispositivo predeterminado*: captura todo lo que sale por el dispositivo predeterminado de Windows. Es un respaldo.
- **Marcar y desmarcar en tiempo real.** El cambio se aplica al instante mientras captura.
- **Programas excluidos.** En el modo "todo excepto", en el menú Programas, Programas excluidos, eliges programas que nunca se capturan.
- **Volumen.** Volumen general de 0 a 200 % y volumen por programa. Se guardan entre sesiones.
- **Micrófono opcional** que se mezcla con la salida.
- **Latencia de salida ajustable** de 10 a 300 ms (por omisión 60 ms), en el menú Captura. Menos milisegundos es menos retraso pero más riesgo de cortes.
- **Recuperación automática.** Compensa la deriva del reloj de cada entrada y reinicia una captura que deja de entregar datos.
- **Recuerda tus marcas.** Los programas marcados se guardan al cerrar y se marcan solos cuando su ventana vuelve a aparecer.
- **Iniciar con Windows**, escondido en la bandeja (Opciones, Iniciar con Windows, o la casilla del instalador). También hay una opción para iniciar minimizado en la bandeja.
- **Capturar solo NVDA.** Captura únicamente la voz de NVDA (nvda.exe y sus procesos hijos) y nada más. Se activa y desactiva desde el menú Captura o con el atajo global Ctrl+Alt+Mayús+N, desde cualquier ventana. Solo vale en los modos por programa.
- **Atajos configurables.** En Opciones, Atajos de teclado puedes cambiar la tecla de cada acción.
- **NVDA dice lo que hizo cada atajo**, por ejemplo "Captura de NVDA activada". Solo cuando usas un atajo, no cuando usas el menú o los botones.
- **Bandeja del sistema y atajo global Ctrl+Alt+H** para ocultar o mostrar la ventana al instante, aunque otra ventana tenga el foco. La captura sigue funcionando.
- **Actualizador.** Revisa una sola vez al abrir el programa, y de nuevo solo cuando eliges Ayuda, Buscar actualización. No revisa en segundo plano ni con temporizadores. Si hay versión nueva, antes de actualizar se muestra una ventana de Novedades, de solo lectura, con dos botones: Actualizar ahora y Ahora no. Tú decides. La versión instalada descarga el instalador y Windows pide permiso de administrador una vez. La versión portátil se reemplaza a sí misma y se reinicia.

## Uso rápido

1. Abre `AudioRouterAccess.exe`.
2. Elige el modo con Alt+M (o F11).
3. Elige el destino con Alt+D (F3): el dispositivo donde quieres que salga el audio capturado.
4. Ve a la lista de ventanas con Alt+V (F9), y con la barra espaciadora marca o desmarca las ventanas. F8 actualiza la lista.
5. Inicia con F5 o Alt+I. Detén con F6, Alt+T o Esc. Suena un pitido corto del sistema al iniciar y al detener.

## Atajos

Estos son los atajos de fábrica. Todos se pueden cambiar en Opciones, Atajos de teclado, y cada elemento del menú muestra su atajo actual.

| Acción | Atajo |
| --- | --- |
| Iniciar captura | F5, Alt+I |
| Detener captura | F6, Alt+T, Esc |
| Modo | F11, Alt+M |
| Destino | F3, Alt+D |
| Lista de ventanas | F9 |
| Actualizar ventanas | F8 |
| Actualizar dispositivos | F4 |
| Dispositivo de audio (solo modo dispositivo) | F2, Alt+U |
| Micrófono | F12, Alt+R |
| Volumen general | Alt+G, o Ctrl+Flecha arriba/abajo (5 puntos) |
| Volumen del elemento | Alt+E, o Ctrl+Mayús+Flecha arriba/abajo |
| Menús | Alt |
| Ocultar o mostrar en la bandeja (global) | Ctrl+Alt+H |
| Activar o desactivar Capturar solo NVDA (global) | Ctrl+Alt+Mayús+N |

Un atajo nuevo debe llevar Ctrl o Alt, o ser una tecla de función. Si otro programa ya usa la misma combinación global, el programa avisa y hay que elegir otra.

## Menús

Pulsa Alt para abrirlos:

- **Captura:** Iniciar captura, Detener captura, Capturar solo NVDA y Latencia de salida.
- **Programas:** Actualizar ventanas y Programas excluidos.
- **Dispositivos:** Actualizar dispositivos.
- **Opciones:** Iniciar con Windows, Iniciar minimizado en la bandeja y Atajos de teclado.
- **Ayuda:** Buscar actualización y Acerca de.

## Accesibilidad

- Todas las funciones se alcanzan con el teclado.
- Las listas no llevan números, solo nombres.
- Los controles tienen nombre accesible, por ejemplo "Volumen de <programa>".
- Los errores salen en un cuadro de diálogo que el lector de pantalla lee.
- NVDA nunca se captura y no aparece en las listas, para que su voz no se mezcle con la transmisión.

## Límites conocidos

- Windows captura por proceso (WASAPI Process Loopback). Dos ventanas del mismo proceso no se pueden separar: marcar una captura todo el proceso.
- Los pitidos y sonidos del sistema sin programa asociado no entran en los modos por programa.
- Un programa excluido que sea hijo de otro programa capturado puede entrar junto con su padre.
- Los programas ejecutados como administrador pueden no dejarse capturar.
- NVDA nunca se lista ni se captura en los modos por programa, salvo con Capturar solo NVDA. En el modo "Todo el dispositivo" sí puede entrar.
- El comportamiento del audio no se ha probado en todos los equipos.

## Configuración y registros

- La configuración se guarda en `%AppData%\AudioRouterAccess\settings.txt`.
- El registro de errores es `error.log`, en `Documentos\AudioRouterAccess`, junto al programa y en `%AppData%\AudioRouterAccess`. Si pides ayuda por un fallo, adjunta ese archivo.

## Cómo funciona el actualizador

El programa lee el archivo `version.txt` de este repositorio:
https://raw.githubusercontent.com/dj-luis-sanchez/AudioRouterAccess-Downloads/main/version.txt

Las primeras cinco líneas son: la versión nueva, la dirección de descarga del ejecutable portátil, su huella SHA-256, la dirección de descarga del instalador y su huella SHA-256. Desde la línea 6, una novedad por línea, que se muestran antes de actualizar. Si la versión es mayor que la tuya y aceptas, el programa descarga el archivo que corresponde a cómo lo tienes (instalador o portátil), verifica la huella y lo aplica. Si algo falla en la descarga o la verificación, no cambia nada.

## Verificar la descarga

Cada release trae las huellas SHA-256 de los dos archivos en sus notas y en `version.txt`. Para comprobarlas en PowerShell:

    Get-FileHash .\AudioRouterAccess.exe -Algorithm SHA256
    Get-FileHash .\AudioRouterAccess-Setup.exe -Algorithm SHA256

## Historial de cambios

Ver [CHANGELOG.md](CHANGELOG.md).

## Reportar problemas o sugerencias

Abre un issue en la pestaña **Issues** de este repositorio. Cuenta qué hacías, qué esperabas y qué pasó, y adjunta `error.log` si existe. Con texto basta, no hacen falta imágenes.

## Licencia

MIT. Ver [LICENSE](LICENSE).

Para los avisos de NVDA el programa usa la biblioteca NVDA Controller Client, de NV Access, con licencia LGPL 2.1.
