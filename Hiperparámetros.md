<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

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

### 3. Radio Espectral $(\rho(W_{res})$

El radio espectral es un hiperparámetro crucial en el Reservoir Computing (RC), ya que determina la estabilidad y dinámica del reservorio. El radio espectral se define como el valor absoluto del mayor autovalor de la matriz de pesos recurrentes $ W_{res} $. Matemáticamente, el radio espectral $\rho(W_{res})$ se expresa como:

$$
\rho(W_{res}) = \max |\lambda_i|
$$

donde $\lambda_i$ son los autovalores de la matriz $W_{res}$.

El radio espectral influye directamente en la dinámica interna del reservorio. Si el radio espectral es menor que 1, las actividades de las neuronas tienden a decaer con el tiempo, lo que contribuye a la estabilidad del sistema. Si el radio espectral es mayor que 1, las actividades neuronales pueden crecer exponencialmente, llevando a inestabilidades y comportamientos caóticos. En el contexto del RC, un radio espectral adecuadamente ajustado permite que el reservorio retenga información temporal sin que las dinámicas se vuelvan inestables.

Sabemos que la dinámica del estado del reservorio $x(t)$ se describe mediante la siguiente ecuación diferencial, que incorpora el término de la matriz de pesos recurrentes $W_{res}$:

$$
\frac{dx(t)}{dt} = -\alpha x(t) + W_{res} f(x(t)) + I(t)
$$

En esta ecuación, el radio espectral $\rho(W_{res})$ afecta el comportamiento de $W_{res} f(x(t))$, influyendo en cómo las neuronas del reservorio se activan y evolucionan temporalmente.


### 4. Función de Activación $(\(f(\cdot)\))$

La función de activación $\(f(\cdot)\)$ controla la no linealidad de las dinámicas del reservorio en las ecuaciones diferenciales del RC. Podemos relacionarlo como:

$$
\text{La elección de } f(\cdot) \text{ afecta la transformación de la entrada en la salida del reservorio}
$$

Funciones de activación comunes incluyen la tangente hiperbólica $(\(\tanh\))$ y la Unidad Lineal Rectificada $(ReLU)$. La elección de la función de activación puede influir significativamente en el comportamiento dinámico del reservorio.
 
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


## Ejemplo de Diccionario de Configuración para los hiperparámetros: [Volver al Inicio](#Hiperparámetros)

      config = {
            'seed': 0,
            'init_type':'orthogonal',
            'init_std':0.06,
            'init_mean':0,
            'input_size': num_input,
            'n_internal_units': num_input*10,
            'spectral_radius': 0.98,
            'leak': 0.43,
            'input_scaling': 0.1,
            'nonlinearity':'tanh', # 'relu','tanh'
            'connectivity': 0.48,
            'noise_level': 0.13,
            'n_drop': None,
            'washout':'init',
            'w_ridge_embedding':12.8,
            'mts_rep':'reservoir',
            'bidir': True,
            'circle': False,
            'dimred_method': 'tenpca',
            'n_dim': 32,
            'use_input_bias':True,
            'use_input_layer':True,
            'use_output_bias':True,
            'use_bias':True,
            'readout_type': None,
            'threshold':0.3,
            'svm_kernel': 'linear',
            'svm_gamma': 0.005,
            'svm_C': 5.0,
            'w_ridge': 5.0,
            'mlp_w_l2': 0.001,
            'mlp_num_epochs': 2000,
            'mlp_layout': (10, 10),
            'mlp_batch_size': 32,
            'mlp_learning_rate': 0.01,
            'mlp_learning_rate_type': 'constant',
            'plasticity_synaptic': None,              # 'hebb'.'oja', 'covariance', 'bcm'
            'theta_m':0.01,                           # para: 'covariance' 
            'learning_rate':0.1,                      # para: 'hebb'.'oja',   'bcm'
            'plasticity_intrinsic':None,              # 'excitability', 'activation_function'
            'new_activation_function':'tanh',         # para: 'activation_function'
            'excitability_factor':0.01,               # para: 'excitability'
            'device': 'cpu'
      }
 
## Valores de los Parámetros de Configuración [Volver al Inicio](#Hiperparámetros)

  Algunos valoes de los parametros mñas importantes son:

  ### 1. `seed`
  - **Descripción**: Semilla para la inicialización de números aleatorios.
  - **Posibles Valores**: Entero (e.g., `1`, `42`).
  - **Comentario**: Útil para asegurar la reproducibilidad de los experimentos.
  
  ### 2. `init_type`
  - **Descripción**: Tipo de inicialización de los pesos.
  - **Posibles Valores**:  `'rand'`,`'orthogonal'`, `'binorm'`, `'truc-norm'`.
  - **Comentario**: Diferentes métodos de inicialización pueden afectar la convergencia del modelo.
  
  ### 3. `init_std`
  - **Descripción**: Desviación estándar para la inicialización normal de los pesos.
  - **Posibles Valores**: Flotante (e.g., `0.01`).
  - **Comentario**: Controla la magnitud inicial de los pesos cuando se utiliza inicialización normal.
  
  ### 4. `init_mean`
  - **Descripción**: Media para la inicialización normal de los pesos.
  - **Posibles Valores**: Flotante (e.g., `0`).
  - **Comentario**: Establece la media de los pesos iniciales en una distribución normal.
  
  ### 5. `input_size`
  - **Descripción**: Tamaño de la entrada.
  - **Posibles Valores**: Entero (e.g., `10`).
  - **Comentario**: Define la dimensionalidad de los datos de entrada.
  
  ### 6. `n_internal_units`
  - **Descripción**: Tamaño del reservorio, indicando el número de unidades internas o nodos en el reservorio.
  - **Posibles Valores**: Entero (e.g., `480`).
  - **Comentario**: Un número mayor de unidades internas puede aumentar la capacidad del modelo para capturar dinámicas complejas, pero también incrementa el costo computacional.
  
  ### 7. `spectral_radius`
  - **Descripción**: El mayor valor propio del reservorio.
  - **Posibles Valores**: Flotante (e.g., `0.59`).
  - **Comentario**: Es una medida de la dispersión de las activaciones en el reservorio y puede afectar las propiedades dinámicas del reservorio.
  
  ### 8. `leak`
  - **Descripción**: Cantidad de fuga en la actualización del estado del reservorio.
  - **Posibles Valores**: Flotante entre `0` y `1` (e.g., `0.4`).
  - **Comentario**: Controla cuánta información del estado anterior del reservorio se mantiene en cada iteración. Un valor menor que 1 introduce un decaimiento en el estado del reservorio, afectando la dinámica y la capacidad de memoria del reservorio.
  
  ### 9. `connectivity`
  - **Descripción**: Porcentaje de conexiones no nulas en el reservorio.
  - **Posibles Valores**: Flotante entre `0` y `1` (e.g., `0.6`).
  - **Comentario**: Controla la dispersión del reservorio.
  
  ### 10. `input_scaling`
  - **Descripción**: Escala de los pesos de entrada.
  - **Posibles Valores**: Flotante (e.g., `0.1`).
  - **Comentario**: Controla la fuerza de la señal de entrada.
  
  ### 11. `noise_level`
  - **Descripción**: Nivel de ruido en la actualización del estado del reservorio.
  - **Posibles Valores**: Flotante (e.g., `0.1`).
  - **Comentario**: Introduce perturbaciones aleatorias en la dinámica del reservorio.
  
  ### 12. `n_drop`
  - **Descripción**: Estados transitorios a eliminar.
  - **Posibles Valores**: Entero (e.g., `100`).
  - **Comentario**: Los estados iniciales del reservorio a menudo están afectados por las condiciones iniciales y pueden no ser representativos de la verdadera dinámica del reservorio.
  
  ### 13. `washout`
  - **Descripción**: Método de lavado del reservorio.
  - **Posibles Valores**: `'init'`, `'rand'`.
  - **Comentario**: Controla cómo se maneja el estado inicial del reservorio.
  
  ### 14. `use_input_bias`
  - **Descripción**: Si se usa sesgo en la capa de entrada.
  - **Posibles Valores**: `True`, `False`.
  - **Comentario**

