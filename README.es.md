<p align="center">
  <img src="https://raw.githubusercontent.com/Rabbit-Developers/Nenu-releases/main/icon.png" width="96" alt="Nenu" />
</p>

<h1 align="center">Nenu</h1>

<p align="center">
  <a href="README.md">Português</a> · <a href="README.en.md">English</a> · <b>Español</b>
</p>

<p align="center">
  Una isla en la parte superior de la pantalla de Windows 10 y 11.<br/>
  <a href="https://nenu-app.vercel.app/?lang=es">Sitio web</a> ·
  <a href="https://github.com/Rabbit-Developers/Nenu-releases/releases/latest">Descargar la última versión</a>
</p>

---

Nenu es una barra negra en la parte superior de la pantalla que crece con animación de resorte para mostrar lo que importa ahora: la canción que suena, una grabación, el clima, tu próximo compromiso, un temporizador, Claude Code trabajando. El resto del tiempo se queda pequeña con el reloj y el clima, y puede apartarse cuando abres una app.

> Antes se llamaba **Bloom**. Si tenías Bloom, instala Nenu encima: tu configuración se mantiene.

## Descarga

En la [página de la última versión](https://github.com/Rabbit-Developers/Nenu-releases/releases/latest) hay dos archivos:

| Archivo | Para quién |
| --- | --- |
| `Nenu-Setup-X.Y.Z.exe` | **Instalador** (recomendado). Crea un acceso en el menú Inicio, puede abrirse con Windows y **se actualiza solo**. |
| `Nenu-X.Y.Z-portatil.exe` | **Portátil**. Se ejecuta sin instalar, bueno para probar. Avisa cuando sale una versión nueva. |

**Aviso de Windows (SmartScreen):** Nenu aún no tiene certificado de firma, así que Windows puede mostrar "Windows protegió su PC". Haz clic en **Más información → Ejecutar de todas formas**.

**Actualizaciones:** desde la versión 0.2.14, el instalador descarga las versiones nuevas solo y las instala cuando cierras Nenu (puedes desactivarlo en Configuración → Acerca de). La versión portátil avisa y abre la página para descargarla. Si tienes una versión anterior a la 0.2.14, instala la nueva encima una vez; tu configuración se mantiene.

## Qué incluye

- **Música**: portada, título y app de origen (Spotify, YouTube Music, navegadores…), letra sincronizada, visualizador con el audio del sistema, controles y barra de progreso que se puede arrastrar.
- **Grabación**: la pantalla o solo la voz, con audio del sistema y micrófono, y elección de resolución, FPS y calidad. Se guarda en `Vídeos\Nenu` o `Música\Nenu`.
- **Clima**: temperatura, pronóstico por hora, amanecer y atardecer y alerta de lluvia.
- **Agenda**: próximo compromiso con botón para entrar a la reunión, el mes completo y creación de tareas. Funciona con Google Calendar, Outlook, Notion y Todoist.
- **Productividad**: Pomodoro y temporizador con sonidos configurables (también los tuyos).
- **Calculadora y conversor**: básica, científica, monedas con cotización en vivo y unidades.
- **Apps rápidas**: tus apps favoritas a un clic.
- **Bandeja y portapapeles**: guarda archivos arrastrándolos a la isla y mira el historial de lo que copiaste.
- **Sistema**: volumen, brillo, batería y auriculares/ratones Bluetooth con nivel de batería.
- **Claude Code**: una mascota muestra cuándo Claude Code está trabajando, esperándote o en el límite de uso.
- **Comandos de voz** (opcional, desactivado por defecto): mantén una tecla y di "abrir Spotify". El reconocimiento se hace en tu computadora; ningún audio se envía a internet.
- **Personalización**: temas y paletas de color, estilo muesca o flotante, tamaño, posición, monitor, orden de los módulos y atajos globales. Interfaz en portugués, inglés y español.

### Atajos predeterminados

| Acción | Atajo |
| --- | --- |
| Expandir / contraer | `Ctrl+Alt+Espacio` |
| Reproducir / pausar | `Ctrl+Alt+P` |
| Siguiente / anterior | `Ctrl+Alt+→` / `Ctrl+Alt+←` |
| Iniciar / detener grabación | `Ctrl+Alt+R` |
| Iniciar / pausar Pomodoro | `Ctrl+Alt+T` |
| Historial del portapapeles | `Ctrl+Alt+V` |
| Mostrar / ocultar la isla | `Ctrl+Alt+H` |

Todos se pueden cambiar en la Configuración (icono de Nenu en la bandeja del sistema).

## Requisitos

- Windows 10 u 11, 64 bits.
- El brillo solo funciona en pantallas que Windows controla (portátiles).
- La batería de los auriculares Bluetooth aparece cuando el dispositivo informa ese dato a Windows.

## Problemas y sugerencias

Abre un [issue](https://github.com/Rabbit-Developers/Nenu-releases/issues) indicando la versión de Nenu, la versión de Windows y qué pasó.

## Licencia

Copyright © 2026 Rabbit Developers. Todos los derechos reservados.

Nenu es **gratis para uso personal**. El código fuente no es abierto y no puede copiarse, modificarse ni redistribuirse sin autorización.
