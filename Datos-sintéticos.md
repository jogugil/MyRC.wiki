<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

Los datos sintéticos son generados artificialmente para simular situaciones específicas o para llenar lagunas en conjuntos de datos reales. En esta sección, explicamos cómo se generaron los datos sintéticos para simular señales temporales de los diferentes electrodos en cada EEG de cada sujeto. Describimos los métodos y algoritmos utilizados para generar estos datos sintéticos y cómo se ajustan a las características de los datos reales. También es importante mencionar cómo se añadió ruido a los datos sintéticos para simular condiciones más realistas.

Para generar datos sintéticos de EEG que simulen las señales de jóvenes adultos y adultos mayores, se utilizaron diversos métodos basados en modelos generativos y técnicas de simulación. Los pasos clave en la generación de datos sintéticos incluyen:

1. **Modelo generativo de señales EEG**: Se utilizó un modelo generativo basado en procesos estocásticos para simular la actividad cerebral. Este modelo imita la dinámica temporal y espacial observada en las señales EEG reales. Se emplearon modelos de autoregresión (AR) y procesos de Gauss para generar las señales básicas.

2. **Simulación de diferentes electrodos**: Para simular las señales de diferentes electrodos, se generaron múltiples canales de datos sintéticos con características específicas para cada región del cerebro. Esto incluye variaciones en la frecuencia y amplitud de las señales para reflejar la diversidad de la actividad cerebral en diferentes áreas.

3. **Incorporación de patrones específicos de edad**: Para diferenciar entre jóvenes adultos y adultos mayores, se incorporaron patrones específicos en las señales sintéticas. Los jóvenes adultos suelen presentar ondas alfa (8-12 Hz) y beta (13-30 Hz) más prominentes, mientras que los adultos mayores pueden mostrar una disminución en la actividad de estas bandas de frecuencia y un incremento en las ondas delta (0.5-4 Hz) y theta (4-7 Hz). Se añadieron variaciones en la frecuencia y amplitud para reflejar estos cambios en la actividad cerebral asociados con el envejecimiento. Los patrones de sincronización y coherencia entre diferentes canales también se ajustaron para simular diferencias de edad.

4. **Adición de ruido realista**: Se añadió ruido a las señales sintéticas para simular condiciones más realistas. Este ruido incluye artefactos comunes en las señales EEG, como interferencias electromagnéticas, movimientos oculares y actividad muscular. La adición de ruido se realizó utilizando distribuciones aleatorias y modelos de ruido específicos.

5. **Validación de datos sintéticos**: Los datos sintéticos generados fueron validados comparándolos con datos reales para asegurar que las características principales de las señales EEG se mantuvieran. Se emplearon técnicas de análisis estadístico y visualización para verificar la similitud entre los datos sintéticos y reales.

A continuación, se describe en detalle el proceso de generación de estos datos sintéticos:

- **Definición de bandas de frecuencia**: Se define un diccionario bandas de frecuencia que contiene las bandas de frecuencia asociadas con diferentes tipos de ondas cerebrales, como Delta, Theta, Alpha, Beta y Gamma.

- **Generación de señales sinusoidales con ruido para EEG**: Se inicializa un arreglo data para almacenar los datos sintéticos generados. Cada sujeto tiene un conjunto de señales EEG representadas como matrices de tamaño (número de sujetos, número de muestras de cada señal temporal para cada canal del EEG, número de canales de EEG).

- **Generación de señales EEG para cada sujeto y grupo**: Se itera sobre cada grupo de sujetos (jóvenes adultos y adultos mayores) y para cada sujeto en el grupo. Dentro de este bucle, se genera una señal de EEG para cada canal utilizando las bandas de
