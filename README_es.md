# Arasaka Terminal: Versión para Windows (fondo de pantalla animado)

Un HUD corporativo de estilo plano en rojo y negro, inspirado en las terminales de las megacorporaciones de ciencia ficción, con datos reales y útiles. Proyecto de aficionados, sin relación alguna con ningún titular de derechos.

## Instalación
1. Descomprime el archivo en cualquier lugar.
2. Haz doble clic en `install.bat`. Copiará los archivos, configurará el asistente del reproductor para que se inicie con Windows (sin ventana) e instalará el fondo de pantalla en [Lively Wallpaper](https://github.com/rocksdanister/lively) (gratuito).
3. Si no se encuentra Lively, arrastra `ArasakaTerminal.zip` a la ventana de Lively.
4. En la configuración de Lively, habilita la entrada del ratón para los fondos de pantalla (necesaria para hacer clic en los paneles).

Desinstalación: `uninstall.bat`. Vista previa sin Lively: `start.bat` (modo quiosco de Edge; Alt+F4 para salir).

## Qué muestra
El tiempo (Open-Meteo, sin teclas), la carga de CPU/GPU/RAM con un gráfico, un reproductor multimedia (portada, barra de avance, anterior/pausa/siguiente, ecualizador: barras de graves, línea de medios, marcas de agudos), calendario con cuenta atrás diaria, estado de Internet/ping/prueba de velocidad, relojes mundiales, registro de eventos.
Los paneles se pliegan (haz clic en el encabezado) y se pueden arrastrar. Haz clic en el logotipo central para volver a reproducir la animación de inicio de sesión. F = pantalla completa.

## Idioma
Inglés o ruso, seleccionado automáticamente según el idioma de tu sistema. El botón `EN/RU` del pie de página permite cambiar el idioma, o bien configura `lang: "en"` en el bloque `CFG` situado en la parte superior de `script.js`.

## Notas
- Los datos de CPU/GPU/RAM, la carátula y el ecualizador proceden de Lively. La barra de desplazamiento y los botones necesitan el complemento (`media-helper.ps1`, que se instala automáticamente; Windows PowerShell 5.1).
- Si un reproductor no tiene botones de «siguiente»/«anterior» (por ejemplo, un único vídeo de YouTube), los botones desplazan la reproducción 10 s en su lugar.
- Configura tu ciudad y zona horaria en `CFG` (parte superior de `script.js`). Desplazamiento de la barra de tareas: `--taskbar` en `styles.css`. Tu propio logotipo: coloca `logo.png` junto a `index.html`.

## Menú de configuración (botón CONFIGURACIÓN en el pie de página)
- **Idioma:** Русский, English, Español, Deutsch.
- **Color:** 6 preajustes (rojo, ámbar, verde, cian, azul, violeta) más un control deslizante de tono.
- **Widgets:** muestra u oculta el tiempo, la carga del PC, el reproductor, el calendario, Internet, el registro de eventos, los relojes mundiales y el logotipo.
- **Unidades y formato:** °C / °F, viento en m/s, km/h o mph, formato de 24 h / 12 h, la semana empieza el lunes o el domingo.
- **Ciudad:** escribe cualquier ciudad (geocodificación de Open-Meteo) y se mostrará el tiempo correspondiente. Se pueden seleccionar tres relojes mundiales.
- **Efectos:** líneas de barrido, línea de desplazamiento, animación de inicio de sesión activada/desactivada. Botón de reinicio.

La configuración se guarda en el almacenamiento del navegador. Es posible que Lively no la conserve tras reiniciar; si es así, configura los valores predeterminados en la parte superior de `script.js` (`CFG`).
Para añadir un idioma: añade un objeto a `TR` y su código a `LANGS` en `script.js` (las claves son las cadenas en ruso). El español y el alemán han sido traducidos por una IA: se agradece la revisión por parte de hablantes nativos.
