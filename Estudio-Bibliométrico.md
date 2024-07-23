<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">
 

<h2>Tecnologías</h2>

<p>El análisis en reservorios, ejemplificado por las Redes de Estado de Eco (ESN), emergió como uno de los campos de estudio más dinámicos durante los primeros años del 2000. Su capacidad para procesar series temporales de manera eficiente y sencilla lo posicionó como una herramienta esencial en el dominio del aprendizaje supervisado. A pesar de que estas metodologías son más antiguas que los enfoques de aprendizaje profundo, continúan siendo relevantes en la actualidad gracias a su facilidad de implementación y excelentes resultados obtenidos.</p>

<p>La técnica computacional del Reservoir Computing (RC), en particular, ha ganado prominencia nuevamente debido en parte a la necesidad de un procesamiento rápido y eficaz de sistemas temporales dinámicos, una demanda cada vez más evidente en diversos campos científicos. Y más concretamente por el avance de los estudios en el campo del procesamiento de señales neuronales y la neurociencia computacional, donde se está utilizando de manera efectiva, lo que subraya su relevancia continua en la vanguardia de la investigación científica.</p>

<p>El campo del procesamiento de señales neuronales y la neurociencia computacional ha sido objeto de diversas investigaciones y aplicaciones, especialmente en lo que respecta al uso de técnicas como el Reservoir Computing (RC). Si bien existen otros enfoques similares, como las Redes Neuronales Artificiales (ANNs), las Máquinas de Soporte Vectorial (SVM) y las Redes Neuronales Recurrentes (RNNs), cada uno con sus propias características y aplicaciones específicas, el RC se destaca por su capacidad para manejar eficientemente señales temporales y secuenciales.</p>

<p>Las ANNs, aunque versátiles en una variedad de aplicaciones, pueden ser difíciles de entrenar y sensibles a la inicialización de parámetros. Las SVM, por su parte, son sólidas en términos teóricos pero pueden no ser adecuadas para modelar datos temporales. Las RNNs, aunque útiles para modelar secuencias temporales, pueden sufrir de problemas de gradientes durante el entrenamiento.</p>

<p>En contraste, el Reservoir Computing (RC) se destaca por su capacidad para modelar la dinámica temporal de las señales cerebrales de manera robusta y eficiente. Esta capacidad es especialmente relevante en el procesamiento de señales EEG dentro de campos como la neurociencia computacional y la interfaz cerebro-máquina [@jaeger2001echo; @nakajima2020physical; @lukosevicius2009reservoir; @he2020brain].</p>

<p>Las señales EEG son inherentemente temporales y muestran patrones complejos de actividad neuronal que cambian con el tiempo. El RC, con su arquitectura recurrente simple y su fase de entrenamiento única, es capaz de capturar y modelar estas dinámicas temporales de manera precisa. Esto permite una representación más fiel de la actividad cerebral y una mejor comprensión de los procesos neuronales subyacentes [@jaeger2004harnessing].</p>

<p>Además, el RC ha demostrado ser efectivo en la construcción de interfaces cerebro-máquina, donde se utilizan señales EEG para controlar dispositivos externos o interactuar con entornos virtuales. La capacidad del RC para manejar señales temporales en tiempo real lo hace ideal para aplicaciones en las que se requiere una respuesta rápida y precisa basada en la actividad cerebral [@nakajima2020physical; @wan2024toward; @he2020brain].</p>

<p>Al igual que en el apartado anterior, se llevará a cabo un estudio bibliométrico de la tecnología del RC, basándose en las entradas presentes en las tres bases de datos utilizadas anteriormente: Web of Science, Scopus y Dialnet. Aunque existen artículos que realizan estudios más genéricos y completos que el que se realizará a continuación, como el artículo de Gouhei Tanaka [@tanaka2019recent], del cual se pueden extraer las tablas que se muestran a continuación. Estas tablas destacan la importancia de esta tecnología en diversas áreas de la física e ingeniería. Otro artículo que realiza un estudio bibliométrico de dicha tecnología es el realizado recientemente por Fabian Corrêa Cardoso [@cardoso2024echo].</p>

<div class="center">
    <table>
        <caption>Examples of subjects in RC applications. Gouhei Tanaka [@tanaka2019recent]</caption>
        <thead>
            <tr>
                <th>Category</th>
                <th>Examples</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Biomedical</td>
                <td>EEG, fMRI, ECG, EMG, heart rates, biomarkers, BMI, eye movement, mammogram, lung images. Images, videos. Speech, sounds, music, bird calls.</td>
            </tr>
            <tr>
                <td>Vehicles</td>
                <td>Robots, sensors, motors, compressors, controllers, actuators.</td>
            </tr>
            <tr>
                <td>Power plants</td>
                <td>Power lines, renewable energy, engines, fuel cells, batteries, gas flows, diesel oil, coal mines, hydraulic excavators, steam generators, roller mills, footbridges, air conditioners.</td>
            </tr>
            <tr>
                <td>Pattern classification</td>
                <td>Spoken digit recognition, waveform classification, human action recognition, handwritten digit image recognition.</td>
            </tr>
            <tr>
                <td>Time series forecasting</td>
                <td>Chaotic time series prediction, NARMA time series prediction.</td>
            </tr>
            <tr>
                <td>Pattern generation</td>
                <td>Sine-wave generation, limit cycle generation, channel equalization.</td>
            </tr>
            <tr>
                <td>Environmental</td>
                <td>Wind power and speed, ozone concentration, PM2.5, wastewater, rainfall, seismicity.</td>
            </tr>
            <tr>
                <td>Security</td>
                <td>Cryptography.</td>
            </tr>
            <tr>
                <td>Financial</td>
                <td>Stock price, stock index, exchange rate.</td>
            </tr>
            <tr>
                <td>Social</td>
                <td>Language, grammar, syntax, smart phone.</td>
            </tr>
        </tbody>
    </table>
</div>

<div class="center">
    <table>
        <caption>Applications and related benchmark tasks of RC. Gouhei Tanaka [@tanaka2019recent]</caption>
        <thead>
            <tr>
                <th>Category</th>
                <th>Benchmark tasks</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Pattern classification</td>
                <td>Spoken digit recognition (Verstraeten, Schrauwen, Stroobandt and Van Campenhout, 2005), Waveform classification (Paquot et al., 2012), Human action recognition (Soh & Demiris, 2012), Handwritten digit image recognition (Jalalvand, Van Wallendael, & Van de Walle, 2015)</td>
            </tr>
            <tr>
                <td>Time series forecasting</td>
                <td>Chaotic time series prediction (Jaeger, 2001), NARMA time series prediction (Jaeger, 2003)</td>
            </tr>
            <tr>
                <td>Pattern generation</td>
                <td>Sine-wave generation (Jaeger, 2002b), Limit cycle generation (Hauser, Ijspeert, Füchslin, & Maass, 2012)</td>
            </tr>
            <tr>
                <td>Adaptive filtering and control</td>
                <td>Channel equalization (Jaeger & Haas, 2004)</td>
            </tr>
            <tr>
                <td>System approximation</td>
                <td>Temporal XOR task (Bertschinger & Natschläger, 2004), Temporal parity task (Bertschinger & Natschläger, 2004)</td>
            </tr>
            <tr>
                <td>Short-term memory</td>
                <td>Memory capacity (Jaeger, 2002a)</td>
            </tr>
        </tbody>
    </table>
</div>

<h3>EEG + Reservoir Computing</h3>

<p>A continuación, realizamos un pequeño estudio bibliométrico utilizando Web of Science y Scopus, centrándonos en los conceptos de EEG y Reservoir Computing, los cuales son el foco de estudio del presente proyecto.</p>

<ul>
    <li><strong>Web of Science</strong>: Para la búsqueda añadimos las palabras clave EEG y Reservoir Computing. El estudio se realiza desde el año 2000 hasta la actualidad.
        <ul>
            <li><strong>Año de publicación</strong>: La gráfica muestra el número de publicaciones por año, así como el porcentaje correspondiente respecto al total de publicaciones. En el año 2024, se registraron 5,137 publicaciones, lo que representa un 2.101% del total. En años anteriores, se observa una tendencia creciente en el número de publicaciones, con un pico en 2022, donde se registraron 15,200 publicaciones, equivalente al 6.218% del total. A partir de entonces, se observa una ligera disminución en el número de publicaciones por año.
                <div class="center">
                    <img src="visualization.jpg" alt="Número de Investigaciones Uso RC para procesamiento de señales EEG, por Año. WoS" style="width: 50%;">
                </div>
            </li>
            <li><strong>Tipo de documento</strong>: En cuanto a tipo de documento es el artículo el documento más utilizado para este tipo de investigación.
                <div class="center">
                    <img src="visualization (1).jpg" alt="Tipo de Documento. WoS" style="width: 50%;">
                </div>
            </li>
            <li><strong>Área de Conocimiento</strong>: En relación al área de conocimiento de este tipo de investigación es en el ámbito de la neurociencia donde más se produce.
                <div class="center">
                    <img src="visualization (2).jpg" alt="Área de Conocimiento. WoS" style="width: 50%;">
                </div>
            </li>
        </ul>
    </li>
    <li><strong>Scopus</strong>: Para la búsqueda añadimos las palabras clave EEG y Reservoir Computing. El estudio se realiza desde el año 2009 hasta la actualidad que es donde encuentra investigaciones.
        <ul>
            <li><strong>Año de publicación</strong>: Este conjunto de datos refleja una distribución variable en la cantidad de documentos por año, con algunos años con mayor actividad de investigación que otros. Siendo el año 2023 en el que más investigaciones se tiene.
                <div class="center">
                    <img src="SCOPUS_By_Year.png" alt="Número de investigaciones por año" style="width: 50%;">
                </div>
            </li>
            <li><strong>Tipo de documento</strong>: Esta desglose ilustra la variedad de tipos de documentos presentes en el conjunto de datos, que incluyen ponencias de conferencias, artículos, revisiones de conferencias y revisiones regulares. Siendo los de conferencia los más habituales junto con los artículos.
                <div class="center">
                    <img src="scopus_type_document.png" alt="Tipo de documento" style="width: 50%;">
                </div>
            </li>
            <li><strong>Área de Conocimiento</strong>: Esta distribución muestra que la mayoría de los documentos están relacionados con Ciencias de la Computación, seguidos por Matemáticas, lo que sugiere un enfoque predominantemente técnico y cuantitativo en los estudios analizados.
                <div class="center">
                    <img src="scopus_area_invest.png" alt="Área de investigación" style="width: 50%;">
                </div>
            </li>
        </ul>
    </li>
</ul>

<p>Vemos que como objetivo de investigación, el uso de la técnica de Reservoir Computing para el procesado de señales temporales de EEG para diferentes objetivos es un hecho actual, siendo el año 2023 donde se encuentra la mayoría de las investigaciones. Las cuales se centran en su mayoría en estudios de los estados neuronales y emocionales, como por ejemplo:</p>

<ul>
    <li>Bouazizi, S., Benmohamed, E., & Ltifi, H. (2023). Enhancing EEG-based emotion recognition using PSD-Grouped Deep Echo State Network. Journal of Universal Computer Science, 29(10), 1116–1138 (<a href="https://lib.jucs.org/article/98789/">link</a>)</li>
</ul>

<p>Y el estudio de enfermedades neuronales, como por ejemplo:</p>

<ul>
    <li>Handa, P., Gupta, M., Gupta, E., & Goel, N. (2024). One-dimensional atrous conv-net based architecture for automatic diagnosis of epilepsy using electroencephalography signals and its brain–computer interface applications. Expert Systems, 41(4), e13514 (<a href="https://onlinelibrary.wiley.com/doi/full/10.1111/exsy.13514">link</a>)</li>
</ul>
