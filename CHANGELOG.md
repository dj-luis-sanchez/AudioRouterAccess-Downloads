# Historial de cambios

Cada versión se publica aquí en cuanto compila.

## 1.2.0
- Nuevo atajo global Ctrl+Alt+Mayús+N para activar y desactivar Capturar solo NVDA, desde cualquier ventana.
- Todos los atajos de teclado se pueden cambiar en Opciones, Atajos de teclado.
- NVDA dice lo que hizo cada atajo, por ejemplo "Captura de NVDA activada". Para esto se usa la biblioteca NVDA Controller Client, de NV Access (LGPL 2.1).
- Menús reorganizados en Captura, Programas, Dispositivos, Opciones y Ayuda.
- Antes de actualizar se muestran las novedades y tú decides si actualizas. El archivo `version.txt` agrega las novedades desde la línea 6.
- Mejoras y correcciones acumuladas de las versiones anteriores.

## 1.0.0
- Primera versión estable.
- Instalador (`AudioRouterAccess-Setup.exe`): instala en Archivos de programa, crea el acceso en el menú Inicio, se puede desinstalar desde "Agregar o quitar programas" y ofrece "Iniciar con Windows". La versión portátil (`AudioRouterAccess.exe`) sigue disponible.
- Iniciar con Windows, escondido en la bandeja, y opción de iniciar minimizado.
- Los programas marcados se recuerdan y se marcan solos al aparecer su ventana. Cada programa guarda su propio volumen.
- El actualizador distingue entre la versión instalada (descarga el instalador) y la portátil (se reemplaza a sí misma). El archivo `version.txt` pasa a tener cinco líneas.
- Textos, menús y documentación revisados: ortografía, tildes y puntuación.

## 0.4.17
- Atajo global Ctrl+Alt+H: oculta la ventana a la bandeja o la muestra, aunque otra ventana tenga el foco. La captura sigue.
- Actualizador: Herramientas, Buscar actualización. Revisa una sola vez al abrir y cuando lo pides, nunca en segundo plano. Verifica SHA-256 antes de reemplazar el ejecutable.

## 0.4.16
- Arreglo al volver a marcar un programa que se había desmarcado (error Initialize 0x8000FFFF): ahora se libera por completo el cliente de audio anterior y se espera 2 s antes de reactivar.

## 0.4.15
- Cada ventana marcada captura su propio proceso al instante; marcar y desmarcar se aplica de inmediato.
- Varias ventanas del mismo proceso comparten una sola captura (límite de Windows).
- Nuevo Herramientas, Programas excluidos, para el modo "todo excepto marcado". NVDA siempre queda fuera.

## 0.4.14
- Se quitó la lista de procesos. Solo queda la lista de ventanas; marcar una ventana captura el audio de su programa.
- Las ventanas marcadas se recuerdan por programa.

## 0.4.12
- NVDA ya no aparece en las listas ni se captura nunca.
- Latencia por omisión de 60 ms, con opciones desde 10 ms.

## 0.4.11
- Al desmarcar y volver a marcar un programa, su captura empieza limpia.
- El vigilante solo reinicia capturas que ya habían entregado audio y que llevan 15 s sin datos.

## 0.4.10
- Compensación de deriva de reloj en cada entrada.
- Vigilante y reinicio automático de captura sin pitidos.
- Ajuste de latencia de salida en Herramientas.

## 0.4.8
- Primera versión autónoma publicada como ejecutable único, sin instalar .NET.
