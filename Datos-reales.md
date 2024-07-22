<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

Los datos empleados en este estudio consisten en señales EEG (Electroencefalografía) temporales obtenidas de diferentes sujetos. Los sujetos se dividen en dos grupos principales: jóvenes adultos y adultos mayores (young/old). Las señales EEG fueron recopiladas utilizando sistemas de registro EEG estándar que incluyen múltiples canales para capturar la actividad eléctrica del cerebro en distintas regiones.

En nuestro problema, disponemos de 47 archivos (23 archivos de sujetos Young y 24 de sujetos Old). Cada uno conteniendo datos EEG de un sujeto. Cada registro EEG consiste en 73 canales, con un mínimo de 164,352 muestras por canal. Cada archivo tiene un número específico de muestras, adquiridas a una frecuencia de 512 kHz. Durante el preprocesamiento de los datos, se reducirá la frecuencia de muestreo a un factor de 4 y se limitará la señal al tamaño mínimo de 39,680 muestras.

Para aplicar Reservoir Computing ESN, procesaremos las señales mediante la creación de datasets con señales procesadas y su división en conjuntos de canales. Esta división puede realizarse utilizando diferentes cortes anatómicos, como el sagital, que divide en hemisferio derecho e izquierdo, o el coronal, que proporciona ejemplos de listados de canales.

- **Canales frontales ('Fp1', 'Fp2', 'F3', 'F4', 'F7', 'F8'):**
  La corteza prefrontal (Fp1, Fp2) es crucial para funciones ejecutivas como la autorregulación y la planificación, incluso en reposo. Los canales frontales (F3, F4, F7, F8) pueden revelar diferencias en la actividad relacionada con el control ejecutivo y la atención sostenida.

- **Canales centrales ('Fz', 'AFz', 'C3', 'C4', 'Cz'):**
  'Fz', 'Cz' y 'AFz' son puntos de referencia estándar que permiten la comparación consistente de actividad cortical entre sujetos y grupos de edad. Los canales centrales (C3, C4) son importantes para estudios de actividad motora y sensoriomotora en reposo.

- **Canales parieto-occipitales ('P3', 'P4', 'Pz', 'O1', 'O2', 'Oz'):**
  'Pz', 'O1', 'O2', y 'Oz' son cruciales para medir la actividad global del cerebro en reposo y la sincronización de redes cerebrales predeterminadas. Los canales parietales (P3, P4) pueden proporcionar información sobre la atención espacial y el procesamiento visual en reposo.

- **Corte sagital (hemisferio derecho vs izquierdo):**
  Al seleccionar electrodos del hemisferio derecho o izquierdo en estudios de EEG en reposo, es crucial considerar cómo la lateralización puede afectar los patrones de actividad cerebral. El hemisferio izquierdo está típicamente asociado con el lenguaje y las funciones analíticas, mientras que el hemisferio derecho se relaciona con el procesamiento emocional y espacial. Por lo tanto, según la hipótesis específica del estudio, la elección de electrodos de uno u otro hemisferio puede revelar diferencias en la organización funcional del cerebro entre grupos de edad, ofreciendo una comprensión más completa de los patrones distintivos observados en sujetos jóvenes y mayores durante el estado de reposo.
