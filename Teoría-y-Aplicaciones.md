<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

## Echo State Networks (ESN) y DeepESN

Los Echo State Networks (ESN) son una clase de redes neuronales recurrentes que se utilizan en el campo de Reservoir Computing. La principal característica de los ESN es la distinción entre el reservorio y la salida leída. El reservorio consiste en una gran red de neuronas recurrentes con conexiones aleatorias y fijas, mientras que solo los pesos de salida son entrenables. Esta estructura permite que el reservorio proyecte las señales de entrada en un espacio de alta dimensión no lineal, capturando dinámicas temporales complejas.

El principio clave detrás de los ESN es el "echo state property", que asegura que el estado del reservorio es una función del historial de entradas. Esto significa que, con el tiempo, los efectos de los estados iniciales se desvanecen, permitiendo que el sistema dependa solo de la secuencia de entradas recientes. Esta propiedad es crucial para la estabilidad y capacidad de memoria del modelo, permitiendo manejar secuencias temporales largas.

## Modelos Profundos de Reservoir Computing

Los modelos profundos de Reservoir Computing (deep RC) extienden el concepto básico de los ESN agregando múltiples capas de reservorios. Cada capa procesa las salidas de la capa anterior, permitiendo la extracción de características más abstractas y complejas a través de la red. Esta estructura jerárquica mejora la capacidad del modelo para capturar patrones temporales y no lineales en los datos.

<p align="center">
  <img src="https://github.com/jogugil/MyRC/assets/15160072/ba457b14-1ed1-4ddf-b2b3-4b8df825851c" alt="imagen 1">
</p>

En un deep ESN, cada capa tiene su propio conjunto de neuronas y conexiones recurrentes. Las salidas de cada capa se utilizan como entradas para la siguiente, creando una cascada de procesamiento de señales. Esta arquitectura permite que cada capa del reservorio capture diferentes aspectos de la dinámica temporal, lo que resulta en una representación más rica y compleja de los datos de entrada.

## Ecuaciones de las Capas Internas


<p align="center">
  <img src="https://github.com/jogugil/MyRC/assets/15160072/84ff6c2c-0926-4d35-a774-da1ecf57ecc3" alt="imagen 2">
</p>


### Capa de Entrada

La primera capa de un deep ESN recibe la entrada original $ \mathbf{u}(t) $. La entrada se transforma a través de la capa de entrada con pesos $\mathbf{W}_{in} $:

$$ \mathbf{x}^{(1)}(t) = \tanh(\mathbf{W}_{in} \mathbf{u}(t) + \mathbf{W}^{(1)} \mathbf{x}^{(1)}(t-1)) $$

### Capas Internas

Para cada capa $l $ en un deep ESN, donde $ l = 2, \ldots, L $ y $ L$ es el número total de capas, la dinámica de cada capa interna se define como:

$$ \mathbf{x}^{(l)}(t) = \tanh(\mathbf{W}^{(l)} \mathbf{x}^{(l)}(t-1) + \mathbf{W}_{fb}^{(l)} \mathbf{x}^{(l-1)}(t)) $$

- $ \mathbf{W}^{(l)} $ son los pesos recurrentes dentro de la capa $ l $.
- $\mathbf{W}_{fb}^{(l)} $ son los pesos de retroalimentación desde la capa $ l-1 $a la capa $ l $.

### Capa de Readout

Después de procesar las capas internas, la salida final se obtiene mediante una capa de readout que combina los estados de todas las capas internas:

$$\mathbf{y}(t) = \mathbf{W}_{out} \begin{bmatrix} \mathbf{x}^{(1)}(t) \\ \mathbf{x}^{(2)}(t) \\ \vdots \\ \mathbf{x}^{(L)}(t) \end{bmatrix} $$

- $\mathbf{W}_{out}$ son los pesos de la capa de readout, que se entrenan para mapear los estados de las capas internas a la salida deseada.

## Consideraciones Deep ESN

Implementar deep ESN implica varias consideraciones computacionales y de diseño. Una de las principales ventajas es la modularidad del sistema, donde cada capa de reservorio puede ser diseñada y ajustada independientemente. Además, la estructura de deep ESN facilita la paralelización y la implementación en hardware especializado, como FPGAs o GPUs, mejorando la eficiencia y velocidad del modelo.

El entrenamiento de deep ESN sigue siendo eficiente en términos de cómputo, ya que solo los pesos de salida requieren ajuste. Esto contrasta con otras redes profundas donde todas las conexiones son entrenables, lo que demanda mayores recursos computacionales. Sin embargo, diseñar la arquitectura de un deep ESN, incluyendo la configuración de cada capa del reservorio y la conexión entre capas, requiere una cuidadosa selección de hiperparámetros y técnicas de regularización para asegurar un rendimiento óptimo.
