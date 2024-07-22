<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

Este proyecto implementa un modelo de Reservoir Computing Echo State Network (ESN) para su estudio e implementación. Se ha creado una API para evaluar el uso de este modelo en el procesamiento de señales temporales presentes en los canales de un EEG. El objetivo es la reconstrucción y predicción de señales, la obtención no supervisada de estados neuronales, y la clasificación de tipos de sujetos según los patrones de la dinámica temporal que conserva el estado final del RC para cada sujeto. En concreto, procesamos diferentes sujetos que se clasifican en jóvenes adultos y mayores.
<p align="center">
  <img src="https://github.com/jogugil/MyRC/assets/15160072/26da01fe-6d7f-4ac5-a498-d1ca99be794e" alt="imagen">
</p>

El Reservoir Computing (RC) es una técnica avanzada para el análisis de señales EEG que puede identificar patrones dinámicos directamente de las series temporales en bruto, sin necesidad de extracción previa de características. A diferencia de las redes recurrentes tradicionales, el RC puede distinguir entre jóvenes adultos y adultos mayores y clasificar sus EEG según su grupo. Combinando su capacidad de análisis y predicción de patrones con la información de las señales EEG, se espera identificar diferencias significativas en la actividad cerebral entre estos dos grupos en reposo. Evaluar estas capacidades permitirá determinar la eficacia del RC en discernir y clasificar diferencias cerebrales relacionadas con la edad, profundizando en la relación entre actividad cerebral y envejecimiento.


El RC utiliza redes neuronales recurrentes con una arquitectura única que incluye una capa de reservorio de neuronas recurrentes con conexiones aleatorias y una capa de salida entrenable. Esta configuración permite al reservorio capturar y procesar información de manera eficiente, siendo especialmente útil para aplicaciones con datos altamente dinámicos y no lineales, como el procesamiento de señales neuronales. Para lograr sus objetivos, se emplearán tanto enfoques no supervisados como supervisados y técnicas de imagen, como las gráficas de recurrencia, para identificar los patrones dinámicos procesados por el RC.


#  Arquitectura del RC

<p align="center">
  <img src="https://github.com/jogugil/MyRC/assets/15160072/d9630b14-0aa8-4726-932e-9732f91881ec" alt="imagen">
</p>

## Capa de Entrada

Esta capa recibe las señales de entrada y las presenta al reservorio. Puede incluir la codificación de la información temporal y espacial de las señales, como en el caso del procesamiento de señales EEG.

$$
x(t) = W_{in} u(t) + b_{in}
$$

donde:
- \( x(t) \) es el estado de las neuronas de entrada en el tiempo \( t \).
- \( W_{in} \) es la matriz de pesos de la capa de entrada.
- \( u(t) \) es el vector de entrada en el tiempo \( t \).
- \( b_{in} \) es el vector de sesgo de la capa de entrada.

## Reservorio [Volver al Inicio](#Arquitectura-del-RC)

Esta capa está formada por un conjunto de neuronas recurrentes interconectadas con conexiones aleatorias. El reservorio actúa como una memoria dinámica que captura la información temporal de las entradas.

La ecuación que describe la evolución temporal del estado del reservorio es la siguiente:

$$
r(t + 1) = \sigma(W_{res} r(t) + W_{in} u(t) + b_{res})
$$

donde:
- \( r(t) \) es el estado del reservorio en el tiempo \( t \).
- \( W_{res} \) es la matriz de pesos recurrentes del reservorio.
- \( \sigma \) es la función de activación no lineal (generalmente se suele usar tangente hiperbólica).
- \( b_{res} \) es el vector de sesgo del reservorio.

Las conexiones recurrentes permiten que el reservorio mantenga una memoria a corto plazo de las entradas pasadas, lo cual es crucial para capturar la dinámica temporal de las señales EEG. Las conexiones de retroalimentación en esta capa permiten que las salidas anteriores del modelo se retroalimenten como entradas adicionales al reservorio, mejorando la modelización de la dinámica temporal.

## Funciones de Activación [Volver al Inicio](#Arquitectura-del-RC)

En Reservoir Computing, la elección de la función de activación en la capa de reservorio juega un papel crucial en el rendimiento y la capacidad de generalización del modelo. Aquí se analizan las características específicas de las funciones de activación tanh y ReLU en el contexto de Reservoir Computing:

### Tanh (Tangente Hiperbólica)

**Ventajas:**
- Proporciona una no linealidad suave que ayuda a capturar relaciones complejas en los datos temporales.
- La salida de tanh está acotada en el rango \([-1, 1]\), lo que puede ayudar a mantener la estabilidad dinámica del reservorio.
- La tangente hiperbólica facilita la generación de dinámicas no lineales, lo que es esencial para la memoria a corto plazo y la representación de patrones temporales en Reservoir Computing.

**Desventajas:**
- La función tanh puede sufrir de saturación en los extremos, lo que puede afectar la capacidad del reservorio para capturar la variabilidad en los datos.
- La tangente hiperbólica no permite la activación dispersa, lo que podría limitar la capacidad del modelo para manejar datos con patrones dispersos.

### ReLU (Unidad Lineal Rectificada)

**Ventajas:**
- La ReLU proporciona una activación no lineal en la región positiva, lo que puede mejorar la capacidad del reservorio para capturar señales con variabilidad dinámica.
- La función ReLU permite la activación dispersa, lo que podría ser beneficioso para reducir la redundancia en los datos de entrada y mejorar la eficiencia computacional del modelo.
- Al no sufrir de saturación en los extremos, la ReLU podría ser más efectiva en la representación de señales con amplitudes variables.

**Desventajas:**
- La ReLU puede causar el fenómeno de "neuronas muertas" (dead neurons) donde las unidades de activación permanecen inactivas para entradas negativas, lo que podría afectar la dinámica del reservorio.
- Algunos estudios han sugerido que la ReLU puede ser más sensible al ruido en comparación con la tangente hiperbólica, lo que podría impactar la robustez del modelo en entornos con alta variabilidad.

La elección entre tanh y ReLU en Reservoir Computing depende del contexto específico del problema, la naturaleza de los datos y las características del reservorio. Es crucial realizar experimentos y ajustar los parámetros del modelo para optimizar el rendimiento en la tarea deseada.

## Capa de Salida (Readout) [Volver al Inicio](#Arquitectura-del-RC)

La capa de salida está formada por neuronas entrenables que reciben la información del reservorio y generan las predicciones o clasificaciones finales.

$$
y(t) = W_{out} r(t) + b_{out}
$$

donde:
- \( y(t) \) es el vector de salida en el tiempo \( t \).
- \( W_{out} \) es la matriz de pesos de la capa de salida.
- \( b_{out} \) es el vector de sesgo de la capa de salida.

A diferencia del reservorio, los pesos \( W_{out} \) en la capa de salida son entrenables. Este entrenamiento se realiza típicamente usando métodos de regresión lineal, lo cual es computacionalmente eficiente. La capa de salida convierte la representación interna de las señales EEG, mantenida en el reservorio, en una predicción o clasificación interpretable. En los siguientes apartados desarrollaremos esta capa de salida más en profundidad.

## Justificación de la Arquitectura [Volver al Inicio](#Arquitectura-del-RC)

![imagen](https://github.com/jogugil/MyRC/assets/15160072/d1687db7-6f64-40a6-aad9-8aff465bbe56)


La arquitectura del RC ofrece varias ventajas específicas:

- **Simplicidad y Eficiencia:** La capa de entrada y el reservorio no requieren entrenamiento, lo que reduce significativamente la complejidad computacional. Solo la capa de salida es entrenable, lo que simplifica el proceso de ajuste del modelo.
- **Captura de Dinámica Temporal:** Gracias a las conexiones recurrentes y de retroalimentación en el reservorio, el RC puede capturar y modelar eficazmente la dinámica temporal de las señales EEG, que es crucial para comprender los patrones de actividad cerebral.
- **Proyección a Espacios de Mayor Dimensión:** La proyección de las señales de entrada a un espacio de mayor dimensión en el reservorio facilita la separación de características complejas y no lineales, mejorando la capacidad del modelo para distinguir entre diferentes patrones de señal.

- **Eficiencia en la Extracción de Características:** La capacidad del RC para trabajar con las señales en bruto, sin necesidad de una extracción de características previa, permite una modelización más directa y potencialmente más precisa de las señales EEG.
  
