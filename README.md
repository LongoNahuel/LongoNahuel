<img src="assets/header.webp" width="100%" alt="Nahuel Longo, desarrollador Python, visión por computadora e IA aplicada. Panel con conteo de personas, intrusión y permanencia sobre video real">

## Le enseño a las cámaras a entender lo que ven.

Soy desarrollador, fundé [AureaIA](https://longonahuel.github.io/AureaIA-website/) y vengo de la electrónica y la videovigilancia.

[Sitio](https://longonahuel.github.io/AureaIA-website/) &nbsp; [LinkedIn](https://www.linkedin.com/in/nahuel-longo) &nbsp; [Contacto](https://longonahuel.github.io/AureaIA-website/#contacto)

### Qué ve una máquina

<img src="assets/que-ve-una-maquina.webp" width="100%" alt="Un mismo video en tres estados: como lo ve una persona, como números de brillo y con las personas detectadas, numeradas y con su tiempo de permanencia">

Vos ves gente comprando. La computadora recibe solo números: cuánto brilla cada punto de la imagen. Mi trabajo es lo que pasa en el medio, para que de esos números salga que hay cinco personas, dónde está cada una y hace cuánto.

### Cómo aprende

<img src="assets/como-aprende.webp" width="100%" alt="Quinientos dígitos empiezan mezclados y se agrupan por número mientras la red aprende">

Nadie le explica cómo es un 7. Empieza adivinando y acierta 1 de cada 10. Solo sabe cuánto se equivocó: se corrige y vuelve a probar, 10.000 veces. Cada número que ves es un dibujo distinto: cuando la red los entiende, los iguales se juntan solos.

### Cómo piensa

<img src="assets/red-neuronal.webp" width="100%" alt="Red neuronal clasificando dígitos: la señal pasa de la imagen a la convolución, a dos capas densas y a la salida">

La misma red por dentro, mientras decide. La señal entra por la izquierda, cruza las conexiones y enciende una respuesta. La escribí en JavaScript, sin librerías, y corre en el navegador. [Ver el código](https://github.com/LongoNahuel/AureaIA-website/blob/main/fondo/red.js)

<img src="assets/perceptron.webp" width="100%" alt="Un perceptrón dibujado como neurona: cinco entradas llegan por sinapsis, se multiplican por su peso, se suman y producen la salida">

Y esto es una sola de sus neuronas, la que reconoce el 7. Cada sinapsis le da más o menos importancia a lo que recibe. En celeste, lo que la convence; en ámbar, lo que la hace dudar.

### La matemática detrás

| Qué hace | Cómo se escribe |
| :-- | :-- |
| Cada neurona suma lo que recibe y decide si responde | $a = \max(0,\ Wx + b)$ |
| La red convierte esas respuestas en probabilidades | $p_k = \dfrac{e^{z_k}}{\sum_j e^{z_j}}$ |
| Mide cuánto se equivocó | $L = -\ln p_y$ |
| Calcula hacia dónde corregir | $\dfrac{\partial L}{\partial z_k} = p_k - y_k$ |
| Ajusta sus 5.378 pesos y vuelve a empezar | $\theta \leftarrow \theta - \eta\,\dfrac{\hat m}{\sqrt{\hat v} + \varepsilon}$ |

### En uso

<p>
<img src="assets/deteccion-celulares.gif" width="32.8%" alt="Detección de un celular en un puesto de trabajo">
<img src="assets/deteccion-manos.gif" width="32.8%" alt="Seguimiento de los puntos de ambas manos">
<img src="assets/deteccion-mirada.gif" width="32.8%" alt="Estimación de la dirección de la mirada">
</p>

Detecta un celular en un puesto de trabajo, sigue las manos sin tocar nada y estima hacia dónde mira una persona.

<details>
<summary>Ficha técnica</summary>
<br>

| Analítica | Modelo | Qué entrega |
| :-- | :-- | :-- |
| Conteo de personas | YOLOX y tracking | Ingresos y egresos por línea virtual |
| Zona restringida | YOLOX y tracking | Alerta al pisar un polígono configurable |
| Aforo y permanencia | YOLOX y tracking | Ocupación y tiempo por persona |
| Uso de celular | YOLOv8 | Captura con fecha, hora y confianza |
| Manos | MediaPipe Hands | 21 puntos por mano y gestos |
| Mirada | MediaPipe Face Mesh | Dirección, sobre 478 puntos faciales |

La red de dígitos es convolucional: entrada de 14 × 14, 4 filtros de 3 × 3, max pooling, densas de 32 y 16, y softmax de 10. Entrena con 500 dígitos sintéticos durante 20 épocas, con Adam en lotes de 16, y acierta el 99,7 % de 1.000 dígitos que no vio. Las animaciones salen de sus pesos y activaciones reales; en la de las neuronas se dibujan las conexiones más fuertes.

</details>

### Proyectos

**[AureaIA-website](https://github.com/LongoNahuel/AureaIA-website)**<br>
Sitio con esta misma red entrenando de fondo y los videos redibujados en ASCII. JavaScript, Three.js, WebGL.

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

<sub>Buenos Aires, Argentina. Videos del encabezado y de la tienda: <a href="https://github.com/intel-iot-devkit/sample-videos">Intel IoT DevKit</a>, CC BY 4.0, con detección y seguimiento agregados.</sub>
