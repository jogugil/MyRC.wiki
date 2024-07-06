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

## Reservorio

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

## Funciones de Activación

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

## Capa de Salida (Readout)

La capa de salida está formada por neuronas entrenables que reciben la información del reservorio y generan las predicciones o clasificaciones finales.

$$
y(t) = W_{out} r(t) + b_{out}
$$

donde:
- \( y(t) \) es el vector de salida en el tiempo \( t \).
- \( W_{out} \) es la matriz de pesos de la capa de salida.
- \( b_{out} \) es el vector de sesgo de la capa de salida.

A diferencia del reservorio, los pesos \( W_{out} \) en la capa de salida son entrenables. Este entrenamiento se realiza típicamente usando métodos de regresión lineal, lo cual es computacionalmente eficiente. La capa de salida convierte la representación interna de las señales EEG, mantenida en el reservorio, en una predicción o clasificación interpretable. En los siguientes apartados desarrollaremos esta capa de salida más en profundidad.

## Justificación de la Arquitectura

![imagen](https://github.com/jogugil/MyRC/assets/15160072/d1687db7-6f64-40a6-aad9-8aff465bbe56)


La arquitectura del RC ofrece varias ventajas específicas:

- **Simplicidad y Eficiencia:** La capa de entrada y el reservorio no requieren entrenamiento, lo que reduce significativamente la complejidad computacional. Solo la capa de salida es entrenable, lo que simplifica el proceso de ajuste del modelo.
- **Captura de Dinámica Temporal:** Gracias a las conexiones recurrentes y de retroalimentación en el reservorio, el RC puede capturar y modelar eficazmente la dinámica temporal de las señales EEG, que es crucial para comprender los patrones de actividad cerebral.
- **Proyección a Espacios de Mayor Dimensión:** La proyección de las señales de entrada a un espacio de mayor dimensión en el reservorio facilita la separación de características complejas y no lineales, mejorando la capacidad del modelo para distinguir entre diferentes patrones de señal.
- **Eficiencia en la Extracción de Características:** La capacidad del RC para trabajar con las señales en bruto, sin necesidad de una extracción de características previa, permite una modelización más directa y potencialmente más precisa de las señales EEG.
  
# Hiperparámetros
 
### 1. Cantidad de Neuronas en el Reservorio (\(N\))

La cantidad de neuronas en el reservorio afecta la dimensionalidad del estado del reservorio \(x(t)\) en las ecuaciones diferenciales del RC. Matemáticamente, podemos representarlo como:

$$
x(t) \in \mathbb{R}^N
$$

Donde \(N\) es el número de neuronas en el reservorio. Un mayor número de neuronas puede aumentar la capacidad del reservorio para capturar características complejas, pero también puede incrementar la complejidad computacional.

### 2. Conectividad del Reservorio (\(W_{res}\) y \(W_{fb}\))

La conectividad del reservorio influye en las matrices de peso \(W_{res}\) y \(W_{fb}\) en las ecuaciones diferenciales del RC. Estas matrices definen cómo las neuronas están conectadas entre sí. Podemos expresarlo como:

$$
W_{res} \text{ y } W_{fb} \text{ dependen de la conectividad del reservorio}
$$

Donde \(W_{res}\) es la matriz de pesos que representa las conexiones entre las neuronas dentro del reservorio, y \(W_{fb}\) es la matriz de pesos que representa las conexiones de retroalimentación. La densidad de estas conexiones puede afectar la capacidad del reservorio para almacenar y procesar información temporal.

### 3. Función de Activación (\(f(\cdot)\))

La función de activación \(f(\cdot)\) controla la no linealidad de las dinámicas del reservorio en las ecuaciones diferenciales del RC. Podemos relacionarlo como:

$$
\text{La elección de } f(\cdot) \text{ afecta la transformación de la entrada en la salida del reservorio}
$$

Funciones de activación comunes incluyen la tangente hiperbólica (\(\tanh\)) y la Unidad Lineal Rectificada (ReLU). La elección de la función de activación puede influir significativamente en el comportamiento dinámico del reservorio.

### 4. Parámetros de Regularización

Los parámetros de regularización ayudan a controlar la complejidad del modelo y pueden influir en las matrices de peso del reservorio y de salida en las ecuaciones de entrenamiento del RC. Podemos expresarlo como:

$$
\text{Los parámetros de regularización influyen en } W_{res} \text{ y } W_{out}
$$

Donde \(W_{out}\) es la matriz de pesos que transforma las actividades del reservorio en la salida del sistema. La regularización puede incluir términos como la norma \(L2\) para prevenir el sobreajuste y mejorar la generalización del modelo.

### 5. Parámetro de Fuga (\(\alpha\))

El parámetro de fuga controla la tasa a la que la actividad de las neuronas en el reservorio decae con el tiempo. Matemáticamente, este parámetro se incluye en las ecuaciones de estado de las neuronas recurrentes como un término de fuga. Se puede expresar como:

$$
\frac{dx_i(t)}{dt} = -\alpha x_i(t) + \sum_j W_{ij} f(x_j(t)) + I_i(t)
$$

Donde \(\alpha\) representa el parámetro de fuga. Este parámetro determina cuánto de la información pasada se retiene en cada actualización, afectando la capacidad del reservorio para manejar dependencias temporales largas.

### 6. Parámetro de Ruido (\(\sigma\))

El parámetro de ruido introduce una componente estocástica en las ecuaciones de estado de las neuronas, lo que puede ayudar a mejorar la capacidad del modelo para generalizar a nuevos datos y prevenir el sobreajuste. Matemáticamente, este parámetro se agrega como una fuente de ruido en las ecuaciones de estado de las neuronas, y puede tener la forma de una señal de ruido blanco gaussiano. La ecuación de estado modificada con el parámetro de ruido se ve así:

$$
\frac{dx_i(t)}{dt} = -x_i(t) + \sum_j W_{ij} f(x_j(t)) + I_i(t) + \sigma \xi(t)
$$

Donde \(\sigma\) representa el parámetro de ruido y \(\xi(t)\) es una variable aleatoria que sigue una distribución gaussiana con media cero y varianza unitaria.

---

Los parámetros de fuga y el parámetro de ruido son importantes para ajustar la dinámica del reservorio y la capacidad del modelo para manejar la incertidumbre en los datos de entrada. Su inclusión en las ecuaciones diferenciales del Reservoir Computing amplía la capacidad del modelo para capturar la complejidad de los datos y mejorar el rendimiento general del sistema.

### Consideraciones Adicionales

#### Escalado de Entradas

Es crucial escalar las entradas al reservorio para asegurar que las señales sean adecuadamente procesadas por las funciones de activación. Un escalado inapropiado puede llevar a saturación en las funciones de activación o a una dinámica ineficiente en el reservorio.

#### Estabilidad del Reservorio

Para garantizar que el reservorio no se vuelva caótico y mantenga una dinámica estable, es importante ajustar los hiperparámetros como la matriz de pesos \(W_{res}\) y los parámetros de regularización. Mantener el espectro de la matriz \(W_{res}\) dentro de ciertos límites (como un radio espectral menor que uno) puede ayudar a mantener la estabilidad.

#### Optimización de Hiperparámetros

La selección óptima de hiperparámetros requiere una validación cuidadosa y posiblemente el uso de técnicas de optimización, como la búsqueda en rejilla o la optimización bayesiana, para encontrar el conjunto de parámetros que maximicen el rendimiento del modelo en la tarea específica.

---

Al comprender y ajustar estos hiperparámetros, se puede optimizar el rendimiento del Reservoir Computing en diversas aplicaciones, como el análisis de señales EEG, mejorando tanto la precisión como la eficiencia del modelo.
