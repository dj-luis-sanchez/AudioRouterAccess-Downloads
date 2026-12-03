# AudioRouterAccess

Programa accesible para Windows que captura el audio de las ventanas o programas que tú elijas y lo manda a otro dispositivo de salida, por ejemplo un cable de audio virtual para transmitir con VirtualDJ, OBS, Restream u otro programa. Está pensado para usarse por completo con el teclado y con lector de pantalla (NVDA), sin números en las listas ni pasos visuales.

> Estado: versión en desarrollo (0.4.x). Cada versión se compila automáticamente en GitHub Actions. El ejecutable no está firmado, así que Windows SmartScreen puede avisar. Algunas funciones todavía no se han probado en todos los equipos. Si algo falla, el programa escribe un archivo `error.log` que ayuda a corregirlo.

## Descarga

Ve a la sección **Releases** de este repositorio y baja `AudioRouterAccess.exe` de la versión más reciente:
https://github.com/dj-luis-sanchez/AudioRouterAccess-Downloads/releases/latest

Es un solo archivo, autónomo: no necesitas instalar .NET ni nada más. Solo ejecútalo.

Si SmartScreen dice "Windows protegió su PC": elige **Más información** y luego **Ejecutar de todos modos**. Pasa porque el programa no tiene firma digital de pago.

## Requisitos

- Windows 10 versión 2004 (build 19041) o posterior, 64 bits. Windows 11 también sirve.
- Un dispositivo de salida de destino distinto del dispositivo que se captura. Lo más común es un cable de audio virtual (por ejemplo VB-Cable) o una segunda tarjeta de sonido.
- Un lector de pantalla es opcional. El programa está probado en diseño pensando en NVDA.

## Qué hace

- **Captura por ventana.** Marcas con la barra espaciadora las ventanas cuyo audio quieres capturar. Cada ventana captura el audio de su propio programa (por proceso, incluidos sus procesos hijos).
- **Tres modos** (combo Modo, F11):
  - *Solo lo marcado*: captura únicamente lo que marcaste.
  - *Todo Windows excepto lo marcado*: captura todo programa que esté sonando menos lo que marcaste. NVDA siempre queda fuera.
  - *Todo el dispositivo predeterminado*: captura todo lo que sale por el dispositivo predeterminado de Windows. Es un respaldo.
- **Marcar y desmarcar en tiempo real.** El cambio se aplica al instante mientras captura.
- **Programas excluidos.** En el modo "todo excepto", Herramientas, Programas excluidos, eliges programas que nunca se capturan.
- **Volumen.** Volumen general de 0 a 200 % y volumen por programa. Se guardan entre sesiones.
- **Micrófono opcional** que se mezcla con la salida.
- **Latencia de salida ajustable** de 10 a 300 ms (por omisión 60 ms). Menos milisegundos es menos retraso pero más riesgo de cortes.
- **Recuperación automática.** Compensa la deriva del reloj de cada entrada y reinicia una captura que deja de entregar datos.
- **Bandeja del sistema y atajo global Ctrl+Alt+H** para ocultar o mostrar la ventana al instante, aunque otra ventana tenga el foco. La captura sigue funcionando.
- **Actualizador.** Revisa una sola vez al abrir el programa, y de nuevo solo cuando pulsas Herramientas, Buscar actualización. No revisa en segundo plano ni con temporizadores. Si hay versión nueva, un cuadro de diálogo te pregunta si quieres descargarla e instalarla.

## Uso rápido

1. Abre `AudioRouterAccess.exe`.
2. Elige el modo con Alt+M (o F11).
3. Elige el destino con Alt+D (F3): el dispositivo donde quieres que salga el audio capturado.
4. Ve a la lista de ventanas con Alt+V (F9), y con la barra espaciadora marca o desmarca las ventanas. F8 actualiza la lista.
5. Inicia con F5 o Alt+I. Detén con F6, Alt+T o Esc. Suena un pitido corto del sistema al iniciar y al detener.

## Atajos

| Acción | Atajo |
| --- | --- |
| Iniciar | F5, Alt+I |
| Detener | F6, Alt+T, Esc |
| Modo | F11, Alt+M |
| Destino | F3, Alt+D |
| Lista de ventanas | F9, Alt+V |
| Actualizar ventanas | F8 |
| Actualizar dispositivos | F4 |
| Dispositivo de audio (solo modo dispositivo) | F2, Alt+U |
| Micrófono | F12, Alt+R |
| Volumen general | Alt+G, o Ctrl+Flecha arriba/abajo (5 puntos) |
| Volumen del elemento | Alt+E, o Ctrl+Mayús+Flecha arriba/abajo |
| Menú Herramientas | Alt |
| Ocultar o mostrar en la bandeja (global) | Ctrl+Alt+H |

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
- Si un programa falla al capturarse, se avisa en el estado y no se captura nada más (ya no hay respaldo automático a todo el dispositivo).

## Configuración y registros

- La configuración se guarda en `%AppData%\AudioRouterAccess\settings.txt`.
- El registro de errores es `error.log`, en `Documentos\AudioRouterAccess` y junto al ejecutable. Si pides ayuda por un fallo, adjunta ese archivo.

## Cómo funciona el actualizador

El programa lee el archivo `version.txt` de este repositorio:
https://raw.githubusercontent.com/dj-luis-sanchez/AudioRouterAccess-Downloads/main/version.txt

Tiene tres líneas: la versión nueva, la dirección de descarga del `.exe` y, opcionalmente, su huella SHA-256. Si la versión es mayor que la tuya y aceptas, el programa descarga el `.exe`, verifica la huella, detiene la captura, reemplaza el archivo y se reinicia solo.

## Verificar la descarga

Cada release trae la huella SHA-256 del `.exe` en sus notas y en `version.txt`. Para comprobarla en PowerShell:

    Get-FileHash .\AudioRouterAccess.exe -Algorithm SHA256

## Historial de cambios

Ver [CHANGELOG.md](CHANGELOG.md).

## Reportar problemas o sugerencias

Abre un issue en la pestaña **Issues** de este repositorio. Cuenta qué hacías, qué esperabas y qué pasó, y adjunta `error.log` si existe. Escribe sin imágenes si usas lector de pantalla: con texto basta.

## Licencia

MIT. Ver [LICENSE](LICENSE).
