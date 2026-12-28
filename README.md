<p align="center">
  <a href="https://github.com/ScorpioNMsX"><img src="assets/scorpion-msx.webp" alt="ScorpioN-MsX" width="310"></a>
  &nbsp;&nbsp;
  <a href="https://gp2040-ce.info/"><img src="assets/gp2040-ce.png" alt="GP2040-CE" width="230"></a>
</p>

<h1 align="center">OLED GP2040-CE Editor by ScorpioN-MsX</h1>

<p align="center">Diseña, personaliza y prueba tus layouts OLED para GP2040-CE directamente desde el navegador.</p>

<!-- Sustituye NOMBRE-DEL-REPOSITORIO por el nombre real de tu repositorio, o pega la URL que aparece en Settings > Pages > Visit site. -->
<p align="center">
  <a href="https://scorpionmsx.github.io/NOMBRE-DEL-REPOSITORIO/"><strong>🎮 ABRIR EL EDITOR ONLINE</strong></a>
  &nbsp;·&nbsp;
  <a href="https://gp2040-ce.info/web-configurator/"><strong>Documentación oficial</strong></a>
</p>

---

## ¿Qué es?

Editor visual independiente de layouts personalizados para pantallas OLED de **128 × 64 píxeles**, orientado al firmware **GP2040-CE 0.8.0**. Permite generar el JSON de las secciones izquierda y derecha sin escribir el código manualmente.

## Características

- Editor visual con arrastre, redimensionamiento y posición por coordenadas.
- Previsualización del OLED y simulador de entradas mediante teclado, ratón o mando compatible con la API Gamepad del navegador.
- Botones, crucetas completas, direcciones individuales y diagonales, palancas, figuras, GPIO y sensores Hall.
- Once variantes de formas: círculo, cuadrado, rectángulo, cápsula, triángulo, rombo, pentágono, hexágono, octágono, arco y línea.
- Generación de JSON independiente para **Left Layout** y **Right Layout**.
- Importación y exportación de JSON, guardado de proyectos y deshacer/rehacer.
- Acceso directo al Web Configurator local de GP2040-CE.
- Funciona sin servidor de aplicaciones, sin instalación y con almacenamiento local en el navegador.

## Layouts base

| Layout | Descripción |
| --- | --- |
| Arcade · 8 botones | Palanca y ocho botones (plantilla inicial). |
| Arcade · 6 botones | Palanca y seis botones. |
| Arcade + sistema | Ocho botones con Select y Start. |
| Leverless | Cuatro direcciones y ocho botones. |
| Gamepad · 8 botones | Cruceta y ocho botones. |
| **ScorpioN-MsX GamePad** | Diseño personalizado de ScorpioN-MsX. |
| Lienzo vacío | Crea tu propio layout desde cero. |

## Cómo utilizarlo

1. Abre el editor y selecciona un layout base o empieza con el que aparece al iniciar.
2. Añade o modifica los elementos de la pantalla OLED y sus propiedades.
3. Prueba las entradas con el simulador para comprobar la disposición visual.
4. Copia el JSON de **Left Layout** o **Right Layout**, según corresponda.
5. Conecta el mando en modo Web Config (por ejemplo, manteniendo pulsado Start/S2 al conectarlo) y abre [http://192.168.7.1/](http://192.168.7.1/).
6. En el configurador oficial accede a **Display Configuration → Layout Options**, selecciona **Custom** para el lado correspondiente y pega el JSON en su editor.
7. Guarda los cambios en el configurador oficial y comprueba el resultado en el OLED físico.

> El editor simula el comportamiento del firmware y genera los datos del layout. No modifica ni flashea el mando directamente. Se recomienda comprobar los diseños en el dispositivo y la versión de firmware que se utilice.

## Publicación en GitHub Pages

El proyecto es una web estática. Coloca los archivos en la raíz del repositorio y mantén la carpeta `assets`:

```text
├── index.html
├── app.js
├── style.css
├── README.md
└── assets/
    ├── gp2040-ce.png
    └── scorpion-msx.webp
```

En **Settings → Pages**, elige **Deploy from a branch**, selecciona la rama `main` y la carpeta `/ (root)`. Guarda y espera a que GitHub muestre el enlace del sitio publicado. Actualiza el enlace «ABRIR EL EDITOR ONLINE» de este documento con esa URL.

## Créditos

Creado por **[ScorpioN-MsX](https://github.com/ScorpioNMsX)**.

Gracias a [OpenStickCommunity](https://github.com/OpenStickCommunity) y a la comunidad de [GP2040-CE](https://gp2040-ce.info/). Este es un editor independiente, no un configurador oficial ni un proyecto afiliado a GP2040-CE. El logotipo GP2040-CE identifica al firmware con el que se utiliza.

- [Código fuente de GP2040-CE](https://github.com/OpenStickCommunity/GP2040-CE)
- [Documentación de layouts OLED personalizados](https://gp2040-ce.info/web-configurator/custom-display-layouts/)
- [Perfil de ScorpioN-MsX](https://github.com/ScorpioNMsX)
