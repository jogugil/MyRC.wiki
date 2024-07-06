## API y Módulos

### Clases y Funciones Auxiliares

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


