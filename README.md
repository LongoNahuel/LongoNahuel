<img src="assets/header.webp" width="100%" alt="Nahuel Longo, desarrollador Python, visión por computadora e IA aplicada. Panel con conteo de personas, intrusión y permanencia sobre video real">

Desarrollo analítica de video para cámaras IP: detección, seguimiento y reglas que avisan cuando pasa algo. Fundé [AureaIA](https://longonahuel.github.io/AureaIA-website/) y vengo de la electrónica y la videovigilancia, así que trabajo desde la cámara y la red hasta el modelo.

[Sitio](https://longonahuel.github.io/AureaIA-website/) &nbsp; [LinkedIn](https://www.linkedin.com/in/nahuel-longo) &nbsp; [Contacto](https://longonahuel.github.io/AureaIA-website/#contacto)

### Analítica de video

<p>
<img src="assets/deteccion-celulares.gif" width="32.8%" alt="Detección de un celular en un puesto de trabajo">
<img src="assets/deteccion-manos.gif" width="32.8%" alt="Seguimiento de los puntos de ambas manos">
<img src="assets/deteccion-mirada.gif" width="32.8%" alt="Estimación de la dirección de la mirada">
</p>

| Analítica | Modelo | Qué entrega |
| :-- | :-- | :-- |
| Conteo de personas | YOLOX y tracking | Ingresos y egresos por línea virtual |
| Zona restringida | YOLOX y tracking | Alerta al pisar un polígono configurable |
| Aforo y permanencia | YOLOX y tracking | Ocupación y tiempo por persona |
| Uso de celular | YOLOv8 | Captura con fecha, hora y confianza |
| Manos | MediaPipe Hands | 21 puntos por mano y gestos |
| Mirada | MediaPipe Face Mesh | Dirección, sobre 478 puntos faciales |

### Redes neuronales

<img src="assets/red-neuronal.webp" width="100%" alt="Red neuronal clasificando dígitos: la señal pasa de la imagen a la convolución, a dos capas densas y a la salida">

Red convolucional en JavaScript, sin librerías, que se entrena en el navegador. Tiene 5.378 parámetros y acierta el 99,7 % de 1.000 dígitos sintéticos que no vio al entrenar. La imagen sale de sus pesos reales: se ven las conexiones más fuertes y cada neurona se enciende según su activación. En celeste, lo que suma; en ámbar, lo que resta. [Ver el código](https://github.com/LongoNahuel/AureaIA-website/blob/main/fondo/red.js)

<img src="assets/perceptron.webp" width="100%" alt="Un perceptrón dibujado como neurona: cinco entradas llegan por sinapsis, se multiplican por su peso, se suman y producen la salida">

Un perceptrón de esa misma red, el que reconoce el 7. Cada sinapsis multiplica una entrada `x` por su peso `w`; la neurona suma todo y responde.

### Proyectos

**[AureaIA-website](https://github.com/LongoNahuel/AureaIA-website)**<br>
Sitio con la red de arriba entrenando de fondo y los videos redibujados en ASCII. JavaScript, Three.js, WebGL.

**[Chatbot de soporte técnico](https://longonahuel.github.io/AureaIA-website/#historias)**<br>
Responde consultas de videovigilancia por Telegram y tiene un panel web de seguimiento. Python, LLM, Flask.

**[Gestión de eCommerce](https://github.com/LongoNahuel/proyecto_UnaHur_Taller_de_programacion_I)**<br>
Catálogo, ventas y reportes por consola, en equipo para la UNAHUR. Python, JSON, CSV.

### Stack

Python, OpenCV, YOLO, MediaPipe, NumPy, Flask<br>
JavaScript, Three.js, HTML, CSS<br>
Linux, Bash, Git

### Experiencia y formación

**Gerente de Ingeniería Pre y Post-Venta**, actualidad<br>
Proyectos de videovigilancia IP en Argentina, con soporte a Chile, Uruguay y Paraguay.

**Fundador de AureaIA**, actualidad<br>
Analítica de video a medida.

**UNAHUR**, en curso<br>
Licenciatura en Informática, orientación en Ciberseguridad. Tecnicatura Universitaria en Inteligencia Artificial.

**Técnico en Electrónica**

<sub>Buenos Aires, Argentina. Videos del encabezado: <a href="https://github.com/intel-iot-devkit/sample-videos">Intel IoT DevKit</a>, CC BY 4.0, con detección y seguimiento agregados.</sub>
