## Párrafo Introductorio

El proceso desarrollado para el uso de Reservoir Computing (RC) sobre los datos de jóvenes, adultos y mayores en un método no supervisado se detalla a continuación. Este enfoque combina técnicas avanzadas de procesamiento de señales y algoritmos de aprendizaje automático para identificar patrones y agrupar sujetos en función de sus similitudes neuronales.

## Sección Completa Corregida

### 1. Recolección de Señales EEG
- Tenemos señales EEG de 47 sujetos, en concreto 23 sujetos jóvenes y 24 sujetos mayores. Estas señales reflejan la actividad eléctrica del cerebro y son utilizadas para estudiar su funcionamiento.

### 2. Procesamiento con Reservoir Computing

- Realizamos un preprocesado previo de las señales, filtrando la señal y eliminando artefactos con el método ICA (Este último método se aplica de forma opcional y se testean los resultados sin eliminación de artefactos y eliminando artefactos).

- Posteriormente, se utiliza el modelo de Reservoir Computing, que es una técnica de aprendizaje automático para procesar las señales EEG. Esta técnica es particularmente buena para manejar datos secuenciales y temporales, como las señales EEG.

- Al procesar las señales EEG con Reservoir Computing, se obtienen estados neuronales. Estos estados son representaciones de la dinámica de las señales EEG en un espacio de características de alta dimensión.

### 3. Cálculo de la Distancia Coseno

- Convertimos los estados neuronales en una matriz tridimensional, donde cada dimensión puede representar el tiempo, los diferentes electrodos y los sujetos.

- Calculamos la distancia coseno entre los estados neuronales de los diferentes sujetos. La distancia coseno mide la similitud entre dos vectores en un espacio de alta dimensión. En este caso, permite cuantificar cuán similares son los estados neuronales entre los diferentes sujetos.

- Al hacer esto, se obtiene una matriz de similitud, donde cada elemento de la matriz representa la similitud entre dos sujetos.

### 4. Clusterización con K-means

- Utilizamos la matriz de similitud como entrada para un algoritmo de K-means. K-means es un método de clustering que agrupa sujetos en clusters basados en la similitud de sus estados neuronales.

- El objetivo de K-means es dividir a los sujetos en K grupos (clusters) de tal manera que los sujetos dentro de cada grupo sean lo más similares posible entre sí en términos de sus estados neuronales.

## Interpretación en Términos de Neurociencia [Volver al Inicio](#párrafo-introductorio)

### Similitud de Estados Neuronales

- La matriz de similitud calculada permite identificar qué sujetos tienen patrones de actividad cerebral similares. Esta información es útil para entender cómo diferentes individuos pueden tener respuestas neuronales parecidas bajo ciertas condiciones experimentales o estímulos.

### Agrupamientos de Sujetos                                                                       [Volver al Inicio](#párrafo-introductorio)

- Al aplicar K-means a la matriz de similitud, se identifican subgrupos de sujetos con patrones de actividad cerebral similares. Esto puede ayudar a descubrir diferentes subtipos de respuestas neuronales en la población estudiada.

- Por ejemplo, podrías encontrar que ciertos grupos de sujetos tienen respuestas neuronales parecidas durante una tarea cognitiva específica, lo que podría indicar que estos sujetos comparten ciertas características neurofisiológicas o comportamentales.

## Opciones y Razones [Volver al Inicio](#párrafo-introductorio)

### Usar Otros Métodos de Similaridad 

- Podrías considerar el uso de otras métricas de similitud, como la distancia Euclidiana o la correlación de Pearson, dependiendo de qué aspecto de la similitud neuronal sea más relevante para tu estudio. Hemos comprobado que la distancia coseno es la que mejores resultados nos aporta para la resolución del problema.

- La distancia coseno es adecuada para medir la orientación entre vectores, pero otras métricas podrían captar diferentes aspectos de la similitud.

### Probar Diferentes Algoritmos de Clustering

- Además de K-means, podrías usar otros algoritmos de clustering como DBSCAN o el clustering jerárquico, que pueden capturar diferentes estructuras en los datos y podrían ser más adecuados dependiendo de la naturaleza de tus datos.

- K-means asume que los clusters son esféricos y de tamaño similar, lo cual puede no ser cierto para datos neurocientíficos complejos.

Notar que se han probado otros métodos como el clustering jerárquico, obteniendo peores resultados debido a la rigidez del método, y DBSCAN, que es muy sensible a sus hiperparámetros, lo que complica aún más la resolución de agrupamiento de los sujetos por métodos no supervisados. Además de K-means, hemos probado mixturas gaussianas obteniendo las métricas asociadas y comparables con K-means, que se muestran en los resultados.

También se han desarrollado otras funciones auxiliares con modelos de manifold como ISomap, LLE o UMAP. Además, hemos creado también una representación visual con t-SNE. Los resultados obtenidos en todos los casos son muy similares a los obtenidos con K-means, por ello mostramos K-means, dejando las funciones auxiliares desarrolladas en las librerías Python implementadas por si alguien desea utilizar dichos métodos.

### Usar Estados Neuronales de Reservoir Computing en vez de Matriz de Similitud

    En lugar de calcular la matriz de similitud usando la distancia coseno entre los estados neuronales, podríamos directamente usar los estados neuronales obtenidos por Reservoir Computing para realizar la clusterización con K-means. Esto implica agrupar los sujetos según la similitud de sus estados internos generados por el modelo de Reservoir Computing, en lugar de basarse en la similitud calculada a partir de la distancia coseno entre pares de sujetos.

    - Razón: Los estados neuronales capturan directamente la representación interna de las dinámicas de las señales EEG procesadas por Reservoir Computing. Esto podría ofrecer una representación más precisa de las características neurofisiológicas subyacentes en comparación con la matriz de similitud basada en distancia coseno, que puede no capturar todas las complejidades de los datos neuronales.

#### Interpretación en Términos de Neurociencia

    Similitud de Estados Neuronales: En este caso, los clusters obtenidos representan grupos de sujetos cuyos estados neuronales internos, generados por Reservoir Computing, son similares entre sí. Esta información permite identificar subgrupos con patrones neuronales internos comunes, indicando posibles correlaciones con características neurofisiológicas compartidas.

    Agrupamientos de Sujetos: Los clusters ahora no solo agrupan sujetos basados en similitud superficial (como en la matriz de similitud), sino que reflejan agrupaciones de sujetos con perfiles neuronales internos similares. Por ejemplo, podríamos descubrir que ciertos grupos de sujetos comparten patrones neuronales característicos durante ciertas actividades cognitivas, lo que podría implicar correlaciones más profundas con funciones cerebrales específicas.

#### Para implementar esta opción alternativa, adaptaríamos el flujo de trabajo de la siguiente manera:

    - Obtención de Estados Neuronales: Utilizar Reservoir Computing para generar estados neuronales a partir de las señales EEG de cada sujeto.

    - Clusterización con K-means: Aplicar K-means directamente a los estados neuronales obtenidos para agrupar a los sujetos en clusters basados en la similitud de sus perfiles neuronales internos.

    - Evaluación: Evaluar los clusters obtenidos utilizando métricas de validación interna como el índice de silueta para asegurar la robustez y coherencia de los grupos identificados.

Este enfoque no solo podría ofrecer una perspectiva más precisa y detallada de las similitudes neuronales entre sujetos, sino que también podría proporcionar insights más profundos sobre las variaciones neurofisiológicas dentro de la población estudiada.


### Validación de Clusters [Volver al Inicio](#párrafo-introductorio)

- Es importante validar los clusters obtenidos. Podrías usar métodos de validación interna como el índice de silueta o métodos de validación externa si tienes información adicional sobre los sujetos que podría correlacionarse con los clusters encontrados.

- Validar los clusters te ayudará a asegurarte de que los grupos identificados son robustos y significativos.

## Diagrama de Procesos en Formato Markdown [Volver al Inicio](#párrafo-introductorio)

```mermaid
graph TD
    A[Recolección de Señales EEG] --> B[Preprocesamiento]
    B --> C[Reservoir Computing]
    C --> D[Obtención de Estados Neuronales]
    D --> E[Cálculo de Distancia Coseno]
    E --> F[Matriz de Similitud]
    F --> G[Clusterización con K-means]
    G --> H[Interpretación de Resultados]

```mermaid
graph TD
    A[Recolección de Señales EEG] --> B[Preprocesamiento]
    B --> C[Reservoir Computing]
    C --> D1[Obtención de Estados Neuronales]
    D1 --> E1[Clusterización con K-means usando Estados Neuronales]
    C --> D2[Cálculo de Distancia Coseno]
    D2 --> E2[Clusterización con K-means usando Matriz de Similitud]
    E1 --> F[Interpretación de Resultados]
    E2 --> F