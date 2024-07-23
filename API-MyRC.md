<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">
 
En nuestro framework para trabajar con el módulo de Reservoir Computing (RC) usando Echo State Networks (ESN), hemos dividido la funcionalidad en dos clases principales: `MyESN` y `MyRC`. La clase `MyESN` implementa la capa interna del RC, manejando las dinámicas del reservorio y actualizando sus estados basados en las entradas y el estado anterior. Por otro lado, la clase `MyRC` se encarga de la lógica general del RC, gestionando el flujo de datos, aplicando configuraciones específicas y entrenando el modelo para diversas tareas.

Dividir el framework en dos clases proporciona varias ventajas. Primero, permite una modularidad que facilita la construcción de arquitecturas RC profundas (deep RC) utilizando múltiples capas de ESN. Segundo, esta separación ofrece la flexibilidad para cambiar la lógica interna de la capa interna, permitiendo implementar otros tipos de reservorios en lugar de ESN, como Liquid State Machines o Random Projection Reservoirs. Esta estructura modular hace que el framework sea extensible y adaptable a diferentes tipos de aplicaciones y necesidades de investigación.

#### Clase MyESN

La clase `MyESN` implementa la capa interna del RC, específicamente el ESN. Esta clase se encarga de manejar las dinámicas del reservorio y actualizar sus estados basados en las entradas y el estado anterior. A continuación, se detallan sus componentes y funciones principales:

**Componentes Principales de `MyESN`**:

- **Configuración Inicial**:
  - `__init__`: El constructor inicializa los parámetros de la red, define la estructura del reservorio y establece los parámetros de la plasticidad sináptica e intrínseca.

- **Inicialización de Pesos**:
  - `_initialize_weights`: Método para inicializar los pesos del reservorio basado en la configuración especificada.

- **Pesos del Reservorio Espectral**:
  - `_spectral_reservoir_weights`: Normaliza la matriz de pesos del reservorio para asegurar que el radio espectral sea adecuado para la estabilidad de la red.
  - `_spectral_reservoir_weights_circ`: Variante para inicializar los pesos del reservorio con una topología circular.

- **Método `forward`**:
  - `forward`: Este método calcula el estado del reservorio en el tiempo \( t \) basado en la entrada y el estado previo. Aplica la función de activación no lineal y actualiza el estado del reservorio considerando la fuga y el ruido. Si se ha habilitado la plasticidad sináptica o intrínseca, se aplican los ajustes correspondientes.

#### Clase MyRC

La clase `MyRC` gestiona la lógica general del RC utilizando la capa interna del ESN definida por `MyESN`. Esta clase se encarga de manejar el flujo de datos, aplicar las configuraciones especificadas y entrenar el modelo para tareas específicas.

**Componentes Principales de `MyRC`**:

- **Configuración Inicial**:
  - `__init__`: El constructor inicializa el objeto `MyESN` con la configuración especificada y define los parámetros de entrenamiento y las opciones de reducción de dimensionalidad.

- **Método `fit (train)`**:
  - `train`: Método para entrenar el modelo RC usando los datos de entrenamiento. Configura el estado inicial del reservorio, aplica la reducción de dimensionalidad si es necesario y ajusta los pesos de salida usando la técnica de lectura especificada (lineal, MLP, SVM).

- **Método `fit_evauate (evaluate)`**:
  - `evaluate`: Método para evaluar el rendimiento del modelo en los datos de prueba, calculando métricas como la precisión y la puntuación F1.


## Opciones de Configuración y Funcionalidad

La configuración del framework es altamente personalizable, permitiendo ajustar diversos parámetros que afectan el comportamiento y el rendimiento del modelo. A continuación se detallan las opciones de configuración y su funcionalidad, divididas en bloques distintivos.

### Parámetros de Configuración del Reservorio  

#### 0. Entrada de Datos y Capa de Entrada del RC: ESN 

- **`use_input_layer`**: `True` si se desea una capa de entrada tipo torch o simplemente una capa lineal.
- **`input_size`**: Tamaño del vector de entrada de datos al RC, debe coincidir con el número de canales o variables de la serie temporal.
- **`use_input_bias`**: `True` si se desea bias en la combinación lineal de la capa de entrada.
- **`input_scaling`**: Escalado de los datos de entrada.

#### 1. Hiperparámetros Relacionados con la Capa Interna del RC (ESN) 

- **`n_internal_units`**: Número de neuronas de la capa interna del ESN.
- **`bidir`**: `True` si se desea procesar los vectores de forma bidireccional (izquierda a derecha y derecha a izquierda).
- **`circle`**: `True` si las neuronas internas tienen una arquitectura circular de las interconexiones.
- **Inicialización de Pesos**:
  - **`init_type`**: Tipo de inicialización (`'trunc_normal'`, `'rand'`, `'orthogonal'`, `'binorm'`).
  - **`init_std`**: Desviación estándar para la inicialización truncada normal.
  - **`init_mean`**: Media para la inicialización truncada normal.

#### 2. Estado Interno de las Neuronas Internas del ESN 

- **`spectral_radius`**: Mayor valor propio del reservorio, afecta la estabilidad y capacidad de memoria del reservorio.
- **`leak`**: Cantidad de fuga en la actualización del estado del reservorio.
- **`nonlinearity`**: Tipo de función de activación (`'tanh'`, `'relu'`).
- **`connectivity`**: Porcentaje de conexiones no nulas en el reservorio.
- **`noise_level`**: Nivel de ruido en la actualización del estado del reservorio.

#### 3. Plasticidad Intrínseca o Sináptica en la Capa Interna del RC 

- **`plasticity_synaptic`**: Tipo de plasticidad sináptica (`'hebb'`, `'oja'`, `'covariance'`, `'bcm'`).
  - **`theta_m`**: Parámetro de la plasticidad sináptica.
  - **`learning_rate`**: Tasa de aprendizaje para la plasticidad sináptica.
- **`plasticity_intrinsic`**: Tipo de plasticidad intrínseca (`'excitability'`, `'activation_function'`).
  - **`new_activation_function`**: Nueva función de activación.
  - **`excitability_factor`**: Factor de excitabilidad.

### Parámetros de Configuración del RC

#### 4. Funcionalidad General del RC  

- **`n_drop`**: Número de estados transitorios a eliminar (`None` o un valor entero).
- **`washout`**: Método de eliminación de transitorios (`'init'` para eliminar los iniciales, `'rand'` para eliminar de forma aleatoria).
- **`mts_rep`**: Representación interna de los estados del ESN (`'reservoir'`, `'output'`, `'last'`, `'mean'`, `'id'`, `'state'`).
  - Si `mts_rep` es `'output'`, `'reservoir'`, `'last'`, `'mean'`, `'id'`, o `'state'`, se procesará la representación de los estados del ESN de manera diferente.
- **`w_ridge_embedding`**: Coeficiente de ridge para la representación `reservoir` o `output`.
- **`dimred_method`**: Método de reducción de dimensionalidad (`None`, `'pca'`, `'tenpca'`).
- **`n_dim`**: Dimensiones resultantes después de la reducción de dimensionalidad.

#### 5. Lectura y Clasificación de Resultados del RC 

- **`readout_type`**: Tipo de lectura para la clasificación (`None`, `'lin'`, `'mlp'`, `'svm'`).
  - Si `readout_type` es `'svm'`:
    - **`svm_kernel`**: Tipo de kernel SVM (`'linear'`, `'rbf'`).
    - **`svm_gamma`**: Ancho del kernel RBF.
    - **`svm_C`**: Regularización para el hiperplano SVM.
  - Si `readout_type` es `'lin'`:
    - **`w_ridge`**: Regularización de la regresión de ridge.
  - Si `readout_type` es `'mlp'`:
    - **`mlp_w_l2`**: Parámetro de regularización para norma L2 con el que se entrena el MLP.
    - **`mlp_num_epochs`**: Número de épocas para entrenar el MLP.
    - **`mlp_layout`**: Neuronas en cada capa del MLP.
    - **`mlp_batch_size`**: Tamaño del batch para el entrenamiento del MLP.
    - **`mlp_learning_rate`**: Tasa de aprendizaje del MLP.
    - **`mlp_learning_rate_type`**: Tipo de tasa de aprendizaje (`'constant'`, `'adaptive'`).

- **`threshold`**: Umbral para transformar las probabilidades de salida en clases.

- **`device`**: Dispositivo de computación (`'cpu'` por ahora, con planes futuros para incluir GPU).

### Ejemplo de Configuración Completa  

```python
config = {
    'seed': 0,
    'init_type': 'trunc_normal',
    'init_std': 0.012494058057292,
    'init_mean': 0,
    'input_size': num_input,
    'n_internal_units': num_input*10,
    'spectral_radius': 0.9768062091353779,
    'leak': 0.40015445670967714,
    'input_scaling': 0.10,
    'nonlinearity': 'tanh',
    'connectivity': 0.4987369354144345,
    'noise_level': 0.4168006437937484,
    'n_drop': None,
    'washout': 'init',
    'w_ridge_embedding': 13.914659707761514,
    'mts_rep': 'output',
    'bidir': True,
    'circle': False,
    'dimred_method': None,
    'n_dim': 10,
    'use_input_bias': True,
    'use_input_layer': True,
    'readout_type': None,
    'threshold': 0.3,
    'svm_kernel': 'linear',
    'svm_gamma': 0.005,
    'svm_C': 5.0,
    'w_ridge': 5.0,
    'mlp_w_l2': 0.01,
    'mlp_num_epochs': 2000,
    'mlp_layout': (10, 10),
    'mlp_batch_size': 32,
    'mlp_learning_rate': 0.01,
    'mlp_learning_rate_type': 'constant',
    'plasticity_synaptic': None,  # 'hebb', 'oja', 'covariance', 'bcm'
    'theta_m': 0.01,
    'learning_rate': 0.1,
    'plasticity_intrinsic': None,  # 'excitability', 'activation_function'
    'new_activation_function': 'tanh',
    'excitability_factor': 0.01,
    'device': 'cpu'
}
```
# Documentación API para `tensorPCA`

## Descripción

La clase `tensorPCA` implementa un PCA (Análisis de Componentes Principales) para datos en forma de tensor tridimensional. Reduce la dimensionalidad a lo largo de la tercera dimensión del tensor, permitiendo obtener una representación de menor tamaño con un número reducido de componentes principales.

## Clase: `tensorPCA`

### Métodos

#### `__init__(self, n_components)`
Inicializa el objeto `tensorPCA` con el número deseado de componentes principales.

**Parámetros:**
- `n_components` (int): Número de componentes principales a conservar.

**Ejemplo:**
```python
pca = tensorPCA(n_components=5)
```