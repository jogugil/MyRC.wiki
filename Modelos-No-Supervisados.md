Este enfoque combina técnicas avanzadas de procesamiento de señales y algoritmos de aprendizaje automático para identificar patrones y agrupar sujetos en función de sus similitudes neuronales.

### 1. Recolección de Señales EEG
- Tenemos señales EEG de 47 sujetos, en concreto 23 sujetos jóvenes y 24 sujetos mayores. Estas señales reflejan la actividad eléctrica del cerebro y son utilizadas para estudiar su funcionamiento.

### 2. Procesamiento con Reservoir Computing

- Realizamos un preprocesado previo de las señales, filtrando la señal y eliminando artefactos con el método ICA (Este último método se aplica de forma opcional y se testean los resultados sin eliminación de artefactos y eliminando artefactos).

- Posteriormente, utilizamos el modelo de Reservoir Computing, que es una técnica de aprendizaje automático para procesar las señales EEG. Esta técnica es particularmente buena para manejar datos secuenciales y temporales, como las señales EEG.

- Al procesar las señales EEG con Reservoir Computing, obtenemos estados neuronales. Estos estados son representaciones de la dinámica de las señales EEG en un espacio de características de alta dimensión.

### 3. Cálculo de la Distancia Coseno

- Convertimos los estados neuronales en una matriz tridimensional, donde cada dimensión puede representar el tiempo, los diferentes electrodos y los sujetos.

- Calculamos la distancia coseno entre los estados neuronales de los diferentes sujetos. La distancia coseno mide la similitud entre dos vectores en un espacio de alta dimensión. En este caso, permite cuantificar cuán similares son los estados neuronales entre los diferentes sujetos.

- Al hacer esto, obtenemos una matriz de similitud, donde cada elemento de la matriz representa la similitud entre dos sujetos.

### 4. Clusterización con K-means

- Utilizamos la matriz de similitud como entrada para un algoritmo de K-means. K-means es un método de clustering que agrupa sujetos en clusters basados en la similitud de sus estados neuronales.

- El objetivo de K-means es dividir a los sujetos en K grupos (clusters) de tal manera que los sujetos dentro de cada grupo sean lo más similares posible entre sí en términos de sus estados neuronales.

## Interpretación en Términos de Neurociencia [Volver al Inicio](#párrafo-introductorio)

### Similitud de Estados Neuronales

- La matriz de similitud calculada permite identificar qué sujetos tienen patrones de actividad cerebral similares. Esta información es útil para entender cómo diferentes individuos pueden tener respuestas neuronales parecidas bajo ciertas condiciones experimentales o estímulos.

### Agrupamientos de Sujetos [Volver al Inicio](#párrafo-introductorio)

- Al aplicar K-means a la matriz de similitud, identificamos subgrupos de sujetos con patrones de actividad cerebral similares. Esto puede ayudar a descubrir diferentes subtipos de respuestas neuronales en la población estudiada.

- Por ejemplo, podríamos encontrar que ciertos grupos de sujetos tienen respuestas neuronales parecidas durante una tarea cognitiva específica, lo que podría indicar que estos sujetos comparten ciertas características neurofisiológicas o comportamentales.

## Opciones y Razones [Volver al Inicio](#párrafo-introductorio)

### Usar Otros Métodos de Similaridad 

- Podríamos considerar el uso de otras métricas de similitud, como la distancia Euclidiana o la correlación de Pearson, dependiendo de qué aspecto de la similitud neuronal sea más relevante para nuestro estudio. Hemos comprobado que la distancia coseno es la que mejores resultados nos aporta para la resolución del problema.

- La distancia coseno es adecuada para medir la orientación entre vectores, pero otras métricas podrían captar diferentes aspectos de la similitud.

### Probar Diferentes Algoritmos de Clustering

- Además de K-means, podríamos usar otros algoritmos de clustering como DBSCAN o el clustering jerárquico, que pueden capturar diferentes estructuras en los datos y podrían ser más adecuados dependiendo de la naturaleza de nuestros datos.

- K-means asume que los clusters son esféricos y de tamaño similar, lo cual puede no ser cierto para datos neurocientíficos complejos.

Notar que hemos probado otros métodos como el clustering jerárquico, obteniendo peores resultados debido a la rigidez del método, y DBSCAN, que es muy sensible a sus hiperparámetros, lo que complica aún más la resolución de agrupamiento de los sujetos por métodos no supervisados. Además de K-means, hemos probado mixturas gaussianas obteniendo las métricas asociadas y comparables con K-means, que se muestran en los resultados.

También hemos desarrollado otras funciones auxiliares con modelos de manifold como ISomap, LLE o UMAP. Además, hemos creado también una representación visual con t-SNE. Los resultados obtenidos en todos los casos son muy similares a los obtenidos con K-means, por ello mostramos K-means, dejando las funciones auxiliares desarrolladas en las librerías Python implementadas por si alguien desea utilizar dichos métodos.

### Usar Estados Neuronales de Reservoir Computing en vez de Matriz de Similitud

En lugar de calcular la matriz de similitud usando la distancia coseno entre los estados neuronales, podríamos directamente usar los estados neuronales obtenidos por Reservoir Computing para realizar la clusterización con K-means. Esto implica agrupar los sujetos según la similitud de sus estados internos generados por el modelo de Reservoir Computing, en lugar de basarse en la similitud calculada a partir de la distancia coseno entre pares de sujetos.

- Razón: Los estados neuronales capturan directamente la representación interna de las dinámicas de las señales EEG procesadas por Reservoir Computing. Esto podría ofrecer una representación más precisa de las características neurofisiológicas subyacentes en comparación con la matriz de similitud basada en distancia coseno, que puede no capturar todas las complejidades de los datos neuronales.

#### Interpretación en Términos de Neurociencia

Similitud de Estados Neuronales: En este caso, los clusters obtenidos representan grupos de sujetos cuyos estados neuronales internos, generados por Reservoir Computing, son similares entre sí. Esta información permite identificar subgrupos con patrones neuronales internos comunes, indicando posibles correlaciones con características neurofisiológicas compartidas.

Agrupamientos de Sujetos: Los clusters ahora no solo agrupan sujetos basados en similitud superficial (como en la matriz de similitud), sino que reflejan agrupaciones de sujetos con perfiles neuronales internos similares. Por ejemplo, podríamos descubrir que ciertos grupos de sujetos comparten patrones neuronales característicos durante ciertas actividades cognitivas, lo que podría implicar correlaciones más profundas con funciones cerebrales específicas.

#### Para implementar esta opción alternativa, adaptaríamos el flujo de trabajo de la siguiente manera:

- *Obtención de Estados Neuronales:* Utilizar Reservoir Computing para generar estados neuronales a partir de las señales EEG de cada sujeto.

- *Clusterización con K-means:* Aplicar K-means directamente a los estados neuronales obtenidos para agrupar a los sujetos en clusters basados en la similitud de sus perfiles neuronales internos.

- *Evaluación:* Evaluar los clusters obtenidos utilizando métricas de validación interna como el índice de silueta para asegurar la robustez y coherencia de los grupos identificados.

Este enfoque no solo podría ofrecer una perspectiva más precisa y detallada de las similitudes neuronales entre sujetos, sino que también podría proporcionar insights más profundos sobre las variaciones neurofisiológicas dentro de la población estudiada.

### Validación de Clusters [Volver al Inicio](#párrafo-introductorio)

- Es importante validar los clusters obtenidos. Podríamos usar métodos de validación interna como el índice de silueta o métodos de validación externa si tenemos información adicional sobre los sujetos que podría correlacionarse con los clusters encontrados.

- Validar los clusters nos ayudará a asegurarnos de que los grupos identificados son robustos y significativos.


## Diagrama de Procesos No Supervisado [Volver al Inicio](#párrafo-introductorio)

```mermaid
graph TD
    A[Recolección de Señales EEG] --> B[Preprocesamiento];
    B --> C[Reservoir Computing];
    C --> D[Estados_Neuronales((mts_state, mts_inter, mts_hilbert))];
    D --> Tratamiento_EstadosE1[Tratamiento de Estados Neuronales];
    Tratamiento_EstadosE1 --> Aplicacion_No_SupervisadoF1[Aplicación modelo No Supervisado (K-means) en Estados Neuronales];
    Aplicacion_No_SupervisadoF1 --> Calculo_MetricasG1[Cálculo de Métricas y Evaluación del Modelo];
    Calculo_MetricasG1 --> InterpretacionH1[Interpretación de Resultados];
    InterpretacionH1 --> FinalI1[Final];

    D --> Calculo_DistanciaE2[Calculo de Distancia y Matriz de Similitud];
    Calculo_DistanciaE2 --> Aplicacion_No_SupervisadoF2[Aplicación modelo No Supervisado (K-means) en Matriz de Similitud];
    Aplicacion_No_SupervisadoF2 --> Calculo_MetricasG2[Cálculo de Métricas y Evaluación del Modelo];
    Calculo_MetricasG2 --> InterpretacionH2[Interpretación de Resultados];
    InterpretacionH2 --> FinalI2[Final];
```
#### Opción 1: Utilizar MyRC directamente para clustering

En esta opción, utilizaremos MyRC para realizar el clustering directamente sobre los datos de entrada. Para ello, ajustaremos MyRC y luego aplicaremos métodos de clustering sobre los estados internos obtenidos.

A continuación se presenta un ejemplo de cómo utilizar MyRC para clustering en Python:

```python
num_input = X.shapoe [2] # número de canales o variables
config_clus = {
        'seed':0,
        'init_type':'trunc_normal',
        'init_std': 0.012494058057292,
        'init_mean':0,
        'input_size': num_input,
        'n_internal_units': num_input*10,
        'spectral_radius': 0.9768062091353779,
        'leak': 0.40015445670967714,
        'input_scaling': 0.10,
        'nonlinearity': 'tanh',
        'connectivity': 0.4987369354144345,
        'noise_level': 0.4168006437937484,
        'n_drop': None,
        'washout':'init',
        'w_ridge_embedding':13.914659707761514,
        'mts_rep': 'output',
        'bidir': True,
        'circle': False,
        'dimred_method': None,
        'n_dim': 10,
        'use_input_bias':True,
        'use_input_layer': True,
        'readout_type': None,
        'threshold':0.3,
        'svm_kernel': 'linear',
        'svm_gamma': 0.005,
        'svm_C': 5.0,
        'w_ridge': 5.0,
        'w_l2': 0.01,
        'num_epochs': 2000,
        'mlp_layout': (10, 10),
        'mlp_batch_size': 32,
        'mlp_learning_rate': 0.01,
        'mlp_learning_rate_type': 'constant',
        'plasticity_synaptic':None, # 'hebb'.'oja', 'covariance','bcm'
        'theta_m':0.01,
        'learning_rate':0.1,
        'plasticity_intrinsic':None, # 'excitability', 'activation_function'
        'new_activation_function':'tanh',
        'excitability_factor':0.01,
        'device': 'cpu'
    }
# Configuración y ajuste de MyESN para obtener estados internos
model_clus = MyESN(config_clus)
model_clus.plot_spectral_graph()

# Normalización de los datos de entrada
X_normalized = standardize_eeg_signals_opt(X)


# Instanciar y ajustar el modelo MyRC
my_rc_clus = MyRC(model_clus, config_clus)
result_rc = my_rc_clus.fit(X_normalized)

# Obtener los resultados deseados
rc_state   = result_rc [0]  # Estados internos del modelo
input_repr = result_rc [2]  # Representación del estado interno segun la opción escogida en mts_rep y reducida si se usa tensorpca

mts_state   = rc_state.reshape(rc_state.shape[0], -1)  #  Pasmoa al formato adecuado
mts_inter   = input_repr
mts_hilbert = enviroment_hilbert (mts_state)

# Obtener los estados internos y aplicar clustering (ejemplo con K-means)
# Pdemos aplicar k.means a diferentes aspectos : 
# mts_state: estudiamos los patrones internos de la dinamica temporal de la activacion asociadas a las neuronas iternas
# mts_inter: idem pero mediante la representación de estos estados internos por ridge, media de transitorios, último transitorio
# mts_hilbert: optenemos la envolvente de actividad de las neuronas

# Ademñs, en vez de trabajar con los estados internos o la dinamica temporal podríamos obtener la similitud entre sujetos
# y trabajar con dicha similitud. En este caso trabajaríamos sosbre la similitud entre estados neuronasles de lso sujetos
similarity_matrix_state = cosine_similarity (mts_state)
np.fill_diagonal(similarity_matrix, 0)

similarity_matrix_inter = cosine_similarity (mts_inter)
np.fill_diagonal(similarity_matrix, 0)

similarity_matrix_hilbert = cosine_similarity (mts_hilbert)
np.fill_diagonal(similarity_matrix, 0)

# Puedes seleccionar una via de estudio: 
#   Estados internos: mts_state, mts_inter o mts_hilbert
#   Similitud: similarity_matrix_state, similarity_matrix_inter, similarity_matrix_hilbert

# Por ejemplo, escogemos estados internos: mts_state
 
from sklearn.cluster import KMeans
kmeans   = KMeans(n_clusters=5, random_state=0)
kmeans.fit_trasnform(mts_state)
clusters = kmeans.labesl_

# Resultados de clustering
print(clusters)
labels_pred = clusters
accuracy_value = accuracy_score (labels, labels_pred)
precision = precision_score (labels, labels_pred, average = 'weighted')
recall    = recall_score (labels, labels_pred, average = 'weighted')
f1        = f1_score (labels, labels_pred, average = 'weighted')

cm = confusion_matrix (labels, labels_pred)

# Puedes evaluar e interprestar ls resultados obtenidos.


```