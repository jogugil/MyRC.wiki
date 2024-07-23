<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">
 

## Tecnologías

El análisis en reservorios, ejemplificado por las Redes de Estado de Eco (ESN), emergió como uno de los campos de estudio más dinámicos durante los primeros años del 2000. Su capacidad para procesar series temporales de manera eficiente y sencilla lo posicionó como una herramienta esencial en el dominio del aprendizaje supervisado. A pesar de que estas metodologías son más antiguas que los enfoques de aprendizaje profundo, continúan siendo relevantes en la actualidad gracias a su facilidad de implementación y excelentes resultados obtenidos.

La técnica computacional del Reservoir Computing (RC), en particular, ha ganado prominencia nuevamente debido en parte a la necesidad de un procesamiento rápido y eficaz de sistemas temporales dinámicos, una demanda cada vez más evidente en diversos campos científicos. Y más concretamente por el avance de los estudios en el campo del procesamiento de señales neuronales y la neurociencia computacional, donde se está utilizando de manera efectiva, lo que subraya su relevancia continua en la vanguardia de la investigación científica.

El campo del procesamiento de señales neuronales y la neurociencia computacional ha sido objeto de diversas investigaciones y aplicaciones, especialmente en lo que respecta al uso de técnicas como el Reservoir Computing (RC). Si bien existen otros enfoques similares, como las Redes Neuronales Artificiales (ANNs), las Máquinas de Soporte Vectorial (SVM) y las Redes Neuronales Recurrentes (RNNs), cada uno con sus propias características y aplicaciones específicas, el RC se destaca por su capacidad para manejar eficientemente señales temporales y secuenciales.

Las ANNs, aunque versátiles en una variedad de aplicaciones, pueden ser difíciles de entrenar y sensibles a la inicialización de parámetros. Las SVM, por su parte, son sólidas en términos teóricos pero pueden no ser adecuadas para modelar datos temporales. Las RNNs, aunque útiles para modelar secuencias temporales, pueden sufrir de problemas de gradientes durante el entrenamiento.

En contraste, el Reservoir Computing (RC) se destaca por su capacidad para modelar la dinámica temporal de las señales cerebrales de manera robusta y eficiente. Esta capacidad es especialmente relevante en el procesamiento de señales EEG dentro de campos como la neurociencia computacional y la interfaz cerebro-máquina [@jaeger2001echo; @nakajima2020physical; @lukosevicius2009reservoir; @he2020brain].

Las señales EEG son inherentemente temporales y muestran patrones complejos de actividad neuronal que cambian con el tiempo. El RC, con su arquitectura recurrente simple y su fase de entrenamiento única, es capaz de capturar y modelar estas dinámicas temporales de manera precisa. Esto permite una representación más fiel de la actividad cerebral y una mejor comprensión de los procesos neuronales subyacentes [@jaeger2004harnessing].

Además, el RC ha demostrado ser efectivo en la construcción de interfaces cerebro-máquina, donde se utilizan señales EEG para controlar dispositivos externos o interactuar con entornos virtuales. La capacidad del RC para manejar señales temporales en tiempo real lo hace ideal para aplicaciones en las que se requiere una respuesta rápida y precisa basada en la actividad cerebral [@nakajima2020physical; @wan2024toward; @he2020brain].

Al igual que en el apartado anterior, se llevará a cabo un estudio bibliométrico de la tecnología del RC, basándose en las entradas presentes en las tres bases de datos utilizadas anteriormente: Web of Science, Scopus y Dialnet. Aunque existen artículos que realizan estudios más genéricos y completos que el que se realizará a continuación, como el artículo de Gouhei Tanaka [@tanaka2019recent], del cual se pueden extraer las tablas que se muestran a continuación. Estas tablas destacan la importancia de esta tecnología en diversas áreas de la física e ingeniería. Otro artículo que realiza un estudio bibliométrico de dicha tecnología es el realizado recientemente por Fabian Corrêa Cardoso [@cardoso2024echo].

<center>
\begin{table}[htbp]
\centering
\resizebox{\textwidth}{!}{%
\begin{tabular}{|p{5cm}|p{9cm}|}
\hline
\textbf{Category} & \textbf{Examples} \\
\hline
Biomedical & EEG, fMRI, ECG, EMG, heart rates, biomarkers, BMI, eye movement, mammogram, lung images. Images, videos. Speech, sounds, music, bird calls. \\
\hline
Vehicles & Robots, sensors, motors, compressors, controllers, actuators. \\
\hline
Power plants & Power lines, renewable energy, engines, fuel cells, batteries, gas flows, diesel oil, coal mines, hydraulic excavators, steam generators, roller mills, footbridges, air conditioners. \\
\hline
Pattern classification & Spoken digit recognition, waveform classification, human action recognition, handwritten digit image recognition. \\
\hline
Time series forecasting & Chaotic time series prediction, NARMA time series prediction. \\
\hline
Pattern generation & Sine-wave generation, limit cycle generation, channel equalization. \\
\hline
Environmental & Wind power and speed, ozone concentration, PM2.5, wastewater, rainfall, seismicity. \\
\hline
Security & Cryptography. \\
\hline
Financial & Stock price, stock index, exchange rate. \\
\hline
Social & Language, grammar, syntax, smart phone. \\
\hline
\end{tabular}%
}
\caption{Examples of subjects in RC applications. Gouhei Tanaka \cite{tanaka2019recent}}
\label{tab:rc_examples}
\end{table}
</center>

<center>
\begin{table}[htbp]
\centering
\resizebox{\textwidth}{!}{%
\begin{tabular}{|p{5cm}|p{9cm}|}
\hline
\textbf{Category} & \textbf{Benchmark tasks} \\
\hline
Pattern classification & Spoken digit recognition (Verstraeten, Schrauwen, Stroobandt and Van Campenhout, 2005), Waveform classification (Paquot et al., 2012), Human action recognition (Soh \& Demiris, 2012), Handwritten digit image recognition (Jalalvand, Van Wallendael, \& Van de Walle, 2015) \\
\hline
Time series forecasting & Chaotic time series prediction (Jaeger, 2001), NARMA time series prediction (Jaeger, 2003) \\
\hline
Pattern generation & Sine-wave generation (Jaeger, 2002b), Limit cycle generation (Hauser, Ijspeert, Füchslin, \& Maass, 2012) \\
\hline
Adaptive filtering and control & Channel equalization (Jaeger \& Haas, 2004) \\
\hline
System approximation & Temporal XOR task (Bertschinger \& Natschläger, 2004), Temporal parity task (Bertschinger \& Natschläger, 2004) \\
\hline
Short-term memory & Memory capacity (Jaeger, 2002a) \\
\hline
\end{tabular}%
}
\caption{Applications and related benchmark tasks of RC. Gouhei Tanaka \cite{tanaka2019recent}}
\label{tab:rc_applications}
\end{table}
</center>

**EEG + Reservoir Computing**

A continuación, realizamos un pequeño estudio bibliométrico utilizando Web of Science y Scopus, centrándonos en los conceptos de EEG y Reservoir Computing, los cuales son el foco de estudio del presente proyecto.

- **Web of Science**: Para la búsqueda añadimos las palabras clave EEG y Reservoir Computing. El estudio se realiza desde el año 2000 hasta la actualidad.

  - **Año de publicación**: La gráfica muestra el número de publicaciones por año, así como el porcentaje correspondiente respecto al total de publicaciones. En el año 2024, se registraron 5,137 publicaciones, lo que representa un 2.101% del total. En años anteriores, se observa una tendencia creciente en el número de publicaciones, con un pico en 2022, donde se registraron 15,200 publicaciones, equivalente al 6.218% del total. A partir de entonces, se observa una ligera disminución en el número de publicaciones por año.
  <center>
  ![Número de Investigaciones Uso RC para procesamiento de señales EEG, por Año. WoS](visualization.jpg)
  </center>

  - **Tipo de documento**: En cuanto a tipo de documento es el artículo el documento más utilizado para este tipo de investigación.
  <center>
  ![Tipo de Documento. WoS](visualization (1).jpg)
  </center>

  - **Área de Conocimiento**: En relación al área de conocimiento de este tipo de investigación es en el ámbito de la neurociencia donde más se produce.
  <center>
  ![Área de Conocimiento. WoS](visualization (2).jpg)
  </center>

- **Scopus**: Para la búsqueda añadimos las palabras clave EEG y Reservoir Computing. El estudio se realiza desde el año 2009 hasta la actualidad que es donde encuentra investigaciones.  

  - **Año de publicación**: Este conjunto de datos refleja una distribución variable en la cantidad de documentos por año, con algunos años con mayor actividad de investigación que otros. Siendo el año 2023 en el que más investigaciones se tiene.
  <center>
  ![Número de investigaciones por año](SCOPUS_By_Year.png)
  </center>

  - **Tipo de documento**: Esta desglose ilustra la variedad de tipos de documentos presentes en el conjunto de datos, que incluyen ponencias de conferencias, artículos, revisiones de conferencias y revisiones regulares. Siendo los de conferencia los más habituales junto con los artículos.
  <center>
  ![Tipo de documento](scopus_type_document.png)
  </center>

  - **Área de Conocimiento**: Esta distribución muestra que la mayoría de los documentos están relacionados con Ciencias de la Computación, seguidos por Matemáticas, lo que sugiere un enfoque predominantemente técnico y cuantitativo en los estudios analizados.
  <center>
  ![Área de investigación](scopus_area_invest.png)
  </center>

Vemos que como objetivo de investigación, el uso de la técnica de Reservoir Computing para el procesado de señales temporales de EEG para diferentes objetivos es un hecho actual, siendo el año 2023 donde se encuentra la mayoría de las investigaciones. Las cuales se centran en su mayoría en estudios de los estados neuronales y emocionales, como por ejemplo:

- Bouazizi, S., Benmohamed, E., & Ltifi, H. (2023). Enhancing EEG-based emotion recognition using PSD-Grouped Deep Echo State Network. Journal of Universal Computer Science, 29(10), 1116–1138 ([link](https://lib.jucs.org/article/98789/))

Y el estudio de enfermedades neuronales, como por ejemplo:

- Handa, P., Gupta, M., Gupta, E., & Goel, N. (2024). One-dimensional atrous conv-net based architecture for automatic diagnosis of epilepsy using electroencephalography signals and its brain–computer interface applications. Expert Systems, 41(4), e13514 ([link](https://onlinelibrary.wiley.com/doi/full/10.1111/exsy.13514))
