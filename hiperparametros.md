# Hiperparámetros
 
### 1. Cantidad de Neuronas en el Reservorio $(\(N\))$

La cantidad de neuronas en el reservorio afecta la dimensionalidad del estado del reservorio \(x(t)\) en las ecuaciones diferenciales del RC. Matemáticamente, podemos representarlo como:

$$
x(t) \in \mathbb{R}^N
$$

Donde \(N\) es el número de neuronas en el reservorio. Un mayor número de neuronas puede aumentar la capacidad del reservorio para capturar características complejas, pero también puede incrementar la complejidad computacional.

### 2. Conectividad del Reservorio $(\(W_{res}\) y \(W_{fb}\))$

La conectividad del reservorio influye en las matrices de peso $\(W_{res}\)$ y $\(W_{fb}\)$ en las ecuaciones diferenciales del RC. Estas matrices definen cómo las neuronas están conectadas entre sí. Podemos expresarlo como:

$$
W_{res} \text{ y } W_{fb} \text{ dependen de la conectividad del reservorio}
$$

Donde $\(W_{res}\)$ es la matriz de pesos que representa las conexiones entre las neuronas dentro del reservorio, y $\(W_{fb}\)$ es la matriz de pesos que representa las conexiones de retroalimentación. La densidad de estas conexiones puede afectar la capacidad del reservorio para almacenar y procesar información temporal.

### 3. Función de Activación $(\(f(\cdot)\))$

La función de activación $\(f(\cdot)\)$ controla la no linealidad de las dinámicas del reservorio en las ecuaciones diferenciales del RC. Podemos relacionarlo como:

$$
\text{La elección de } f(\cdot) \text{ afecta la transformación de la entrada en la salida del reservorio}
$$

Funciones de activación comunes incluyen la tangente hiperbólica $(\(\tanh\))$ y la Unidad Lineal Rectificada $(ReLU)$. La elección de la función de activación puede influir significativamente en el comportamiento dinámico del reservorio.

### 4. Parámetros de Regularización

Los parámetros de regularización ayudan a controlar la complejidad del modelo y pueden influir en las matrices de peso del reservorio y de salida en las ecuaciones de entrenamiento del RC. Podemos expresarlo como:

$$
\text{Los parámetros de regularización influyen en } W_{res} \text{ y } W_{out}
$$

Donde $\(W_{out}\)$ es la matriz de pesos que transforma las actividades del reservorio en la salida del sistema. La regularización puede incluir términos como la norma $\(L2\)$ para prevenir el sobreajuste y mejorar la generalización del modelo.

### 5. Parámetro de Fuga $(\(\alpha\))$

El parámetro de fuga controla la tasa a la que la actividad de las neuronas en el reservorio decae con el tiempo. Matemáticamente, este parámetro se incluye en las ecuaciones de estado de las neuronas recurrentes como un término de fuga. Se puede expresar como:

$$
\frac{dx_i(t)}{dt} = -\alpha x_i(t) + \sum_j W_{ij} f(x_j(t)) + I_i(t)
$$

Donde $\(\alpha\)$ representa el parámetro de fuga. Este parámetro determina cuánto de la información pasada se retiene en cada actualización, afectando la capacidad del reservorio para manejar dependencias temporales largas.

### 6. Parámetro de Ruido $(\(\sigma\))$

El parámetro de ruido introduce una componente estocástica en las ecuaciones de estado de las neuronas, lo que puede ayudar a mejorar la capacidad del modelo para generalizar a nuevos datos y prevenir el sobreajuste. Matemáticamente, este parámetro se agrega como una fuente de ruido en las ecuaciones de estado de las neuronas, y puede tener la forma de una señal de ruido blanco gaussiano. La ecuación de estado modificada con el parámetro de ruido se ve así:

$$
\frac{dx_i(t)}{dt} = -x_i(t) + \sum_j W_{ij} f(x_j(t)) + I_i(t) + \sigma \xi(t)
$$

Donde $\(\sigma\)$ representa el parámetro de ruido y $\(\xi(t)\)$ es una variable aleatoria que sigue una distribución gaussiana con media cero y varianza unitaria.

---

Los parámetros de fuga y el parámetro de ruido son importantes para ajustar la dinámica del reservorio y la capacidad del modelo para manejar la incertidumbre en los datos de entrada. Su inclusión en las ecuaciones diferenciales del Reservoir Computing amplía la capacidad del modelo para capturar la complejidad de los datos y mejorar el rendimiento general del sistema.

### Consideraciones Adicionales [Volver al Inicio](#Hiperparámetros)

#### Escalado de Entradas

Es crucial escalar las entradas al reservorio para asegurar que las señales sean adecuadamente procesadas por las funciones de activación. Un escalado inapropiado puede llevar a saturación en las funciones de activación o a una dinámica ineficiente en el reservorio.

#### Estabilidad del Reservorio

Para garantizar que el reservorio no se vuelva caótico y mantenga una dinámica estable, es importante ajustar los hiperparámetros como la matriz de pesos $\(W_{res}\)$ y los parámetros de regularización. Mantener el espectro de la matriz $\(W_{res}\)$ dentro de ciertos límites (como un radio espectral menor que uno) puede ayudar a mantener la estabilidad.

#### Optimización de Hiperparámetros

La selección óptima de hiperparámetros requiere una validación cuidadosa y posiblemente el uso de técnicas de optimización, como la búsqueda en rejilla o la optimización bayesiana, para encontrar el conjunto de parámetros que maximicen el rendimiento del modelo en la tarea específica.

---

Al comprender y ajustar estos hiperparámetros, se puede optimizar el rendimiento del Reservoir Computing en diversas aplicaciones, como el análisis de señales EEG, mejorando tanto la precisión como la eficiencia del modelo.
