# Arasaka Terminal: Versión para Windows (fondo de pantalla animado)

Un HUD corporativo minimalista en rojo y negro, inspirado en las terminales de las megacorporaciones de ciencia ficción, con datos reales y útiles. Proyecto fan, sin afiliación con los titulares de los derechos.

## Instalación
1. Descomprime el archivo en cualquier carpeta.
2. Haz doble clic en `install.bat`. Copiará los archivos, configurará el asistente del reproductor para que se inicie con Windows (en segundo plano, sin ventana) e instalará el fondo de pantalla en [Lively Wallpaper](https://github.com/rocksdanister/lively) (gratuito).
3. Si no se detecta Lively automáticamente, arrastra `ArasakaTerminal.zip` a la ventana de Lively.
4. En los ajustes de Lively, activa la entrada del ratón para los fondos de pantalla (necesaria para poder hacer clic en los paneles).

Desinstalación: `uninstall.bat`. Vista previa sin Lively: `start.bat` (modo quiosco de Edge; Alt+F4 para salir).

## Qué muestra
El tiempo (Open-Meteo, sin clave API), carga de CPU/GPU/RAM con gráfico, reproductor multimedia (carátula, barra de progreso, anterior/pausa/siguiente, ecualizador: barras de graves, línea de medios e indicadores de agudos), calendario con cuenta atrás de días, estado de Internet/ping/test de velocidad, relojes mundiales y registro de eventos.
Los paneles se pueden contraer (haciendo clic en su cabecera) y arrastrar. Haz clic en el logotipo central para volver a reproducir la animación de inicio de sesión. F = pantalla completa.

## Idioma
Inglés o ruso, seleccionado automáticamente según el idioma de tu sistema. El botón `EN/RU` del pie de página permite cambiarlo, o bien puedes definir `lang: "en"` en el bloque `CFG` al principio de `script.js`.

## Notas
- Los datos de CPU/GPU/RAM, la carátula y el ecualizador los proporciona Lively. La barra de progreso y los botones necesitan el script auxiliar (`media-helper.ps1`, se instala automáticamente; requiere Windows PowerShell 5.1).
- Si un reproductor no tiene botones de «siguiente»/«anterior» (por ejemplo, en un vídeo suelto de YouTube), los botones avanzan o retroceden 10 s en su lugar.
- Configura tu ciudad y zonas horarias en `CFG` (al principio de `script.js`). Margen de la barra de tareas: `--taskbar` en `styles.css`. Tu propio logotipo: coloca un archivo `logo.png` junto a `index.html`.

## Menú de configuración (botón CONFIGURACIÓN en el pie de página)
- **Idioma:** Русский, English, Español, Deutsch.
- **Color:** 6 preajustes (rojo, ámbar, verde, cian, azul, violeta) más un deslizador de tono.
- **Widgets:** muestra u oculta el tiempo, la carga del PC, el reproductor, el calendario, Internet, el registro de eventos, los relojes mundiales y el logotipo.
- **Unidades y formato:** °C / °F, viento en m/s, km/h o mph, reloj de 24 h / 12 h, inicio de semana en lunes o domingo.
- **Ciudad:** escribe cualquier ciudad (geocodificación de Open-Meteo) y se cargará su información meteorológica. Se pueden elegir tres relojes mundiales.
- **Efectos:** líneas de escaneo (*scanlines*), línea de barrido y animación de inicio de sesión (activar/desactivar). Botón de restablecer.

La configuración se guarda en el almacenamiento del navegador. Es posible que Lively no la conserve entre reinicios; si ocurre esto, define tus valores por defecto al principio de `script.js` (`CFG`).
Para añadir un idioma: añade un objeto a `TR` y su código a `LANGS` en `script.js` (las claves son las cadenas en ruso). El español y el alemán fueron traducidos por IA: se agradece cualquier revisión por parte de hablantes nativos.
