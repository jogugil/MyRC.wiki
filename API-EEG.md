<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

La librería `eeg.py` contiene toda la funcionalidad necesaria para el tratamiento, manipulación y preprocesado de las señales EEG. Notar quedicha librería necesita,a a su vez, de un conjunto de librerías base que deben estar instaladas previamente en el sistema. Las más destacadas son:

- Librerías `MNE` y `yasa` que son librerías específicas para el preprocesado de señales EEG.
- Las librerías python  `scipy' y `sklearn` para el tratamiento y manipulación de señales digitales.
- Las liberías python `matplotlib.pyplot` y `seaborn` para representar gráficamente las señales.
- Las libería python `numpy` y `pandas` para el tratamiento y manipulación de los datos.
- La librería `toch` para trabajar con tensores.

La lectura y manipulación de los ficheros que contienen los datos de EEG para cada sujeto se realiza mediante la librería MNE [\[link\]](https://mne.tools/stable/index.html). Se ha desarrollado una clase específica, llamada `EEG_Data`, que se encarga de manejar los datos crudos del fichero, conocidos como datos "raw". Esta clase incluye funciones básicas para la lectura, filtrado y eliminación de artefactos, utilizando internamente el API de `MNE` o `yasa` para llevar a cabo las acciones necesarias y cumplir con los objetivos de cada función implementada. Además, se han implementado funciones que actúan como "wrappers" sobre las funciones de esta clase, permitiendo a los investigadores menos familiarizados con la programación orientada a objetos utilizar las funcionalidades simplemente llamando a las funciones necesarias, sin necesidad de profundizar en conceptos avanzados de programación.



  A continuación, se presentan la clase con las funciones base y las funciones auxiliares que presenta el módulo `eeg.py`.

![Clase EEG_Data con lo atributos internos y sus métodos](https://github.com/user-attachments/assets/8345a6cb-aff0-4875-9754-81158f6d4a84)

Además de esta clase, este módulo `eeg.py` contiene las funciones auxiliares para trabajar con la clase de forma más simple:

1. **visualize_eeg_data_mne (eeg_instance)**
    - **Descripción:** Esta función se utiliza para visualizar los datos EEG utilizando la biblioteca MNE.

2. **read_eeg_data (directory, entity_subject, count_sub, verbose = True)**
    - **Descripción:** Lee los datos EEG desde un directorio específico y según las entidades y el conteo de sujetos especificados.

3. **read_random_eeg_files(directory, entity_subject, count_subj, verbose=True)**
    - **Descripción:** Lee archivos EEG aleatorios desde un directorio, basándose en las entidades y el conteo de sujetos.

4. **create_dataset (directory, label, count_subj, verbose = True)**
    - **Descripción:** Crea un conjunto de datos a partir de los archivos EEG en el directorio especificado, etiquetándolos según el parámetro proporcionado.

5. **flatten_representations(internal_representations)**
    - **Descripción:** Aplana las representaciones internas de los datos EEG para un procesamiento más sencillo.

6. **extract_features(internal_representations)**
    - **Descripción:** Extrae características relevantes de las representaciones internas de los datos EEG.

7. **load_data (direct_Younger = "./Younger", direct_Older = './Older', n_y_subject = 12, n_o_subject = 12, verbose = True)**
    - **Descripción:** Carga los datos desde dos directorios diferentes, uno para sujetos más jóvenes y otro para sujetos más mayores, con un número especificado de sujetos de cada grupo.

8. **assing_channels_dt (dt_subject, all_channels, eeg_channels, eog_channels, exg_channels, exg_type = 'emg')**
    - **Descripción:** Asigna los diferentes canales de datos (EEG, EOG, EXG) a cada sujeto de acuerdo a los parámetros especificados.

9. **filtering_dt (dt_subject, cut_low = 16, n_decim = 2)**
    - **Descripción:** Filtra los datos de EEG para eliminar ruido y artefactos, con parámetros de corte y decimación.

10. **ica_artifact (dt_subject)**
    - **Descripción:** Aplica el análisis de componentes independientes (ICA) para eliminar artefactos de los datos EEG.

11. **create_3d_matrix (dataset, num_subjects, exclude_bads = ["EXG5", "EXG6", "EXG7", "EXG8", "UP", "DOWN", "LEFT","RIGHT","Status"])**
    - **Descripción:** Crea una matriz tridimensional a partir del conjunto de datos EEG, excluyendo los canales especificados como malos.

12. **generate_ar_process(coeffs, n_samples)**
    - **Descripción:** Añade un sistema autorregresivo a los datos sintéticos por bandas de ondas de frecuencia. Se pasan como atributos los coeficientes para el sistema autorregresivo a crear y el número de muestras de las señales.

13. **generate_gaussian_process(mean, cov, n_samples)**
    - **Descripción:** Añade un proceso gaussiano a los datos sintéticos por banda de ondas de frecuencia. Se pasa como atributo la media, la matriz de covarianzas del proceso y el número de muestras de las señales.

14. **generate_synthetic_eeg_data(n_subjects_per_group, n_samples_per_subject, n_channels, sr)**
    - **Descripción:** Crea un EEG para cada sujeto joven o adulto, creando señales de ondas de frecuencia tipo para cada canal del EEG. Se distingue entre joven y adulto creando una onda beta diferenciada entre jóvenes y adultos. Se pasa el número de sujetos por clase joven adulto o mayor, el número de muestras para cada señal de cada canal, el número de canales y la frecuencia de muestreo de las señales. En esta función se incluye un proceso autorregresivo para simular la dinámica temporal de las señales EEG, un proceso gaussiano para modelar la correlación entre canales, además de ruido gaussiano por las interacciones entre canales.

15. **generate_groups_synthetic_data_with_bands (n_subjects_per_group, n_samples_per_subject, n_channels, sr)**
    - **Descripción:** Crea datos sintéticos generando un EEG por sujeto. Se distingue entre joven adulto y Mayor modificando la onda beta en los jóvenes. En este caso no se añade un proceso autorregresivo ni un proceso gaussiano. Sólo se añade a las señales por canal un ruido blanco.

16. **create_coherence_original_vs_reconstructed(eeg_o, eeg_r, fs=512, nperseg=256, banda=None)**
    - **Descripción:** Calcula la coherencia entre las señales EEG originales y las reconstruidas canal por canal, y genera gráficos de coherencia para cada canal.

17. **create_coherence_matrix(eeg_o, eeg_r, fs=512, nperseg=256)**
    - **Descripción:** Calcula la matriz de coherencia entre las señales EEG originales y reconstruidas canal por canal.

18. **evaluate_clustering(labels, labels_pred)**
    - **Descripción:** Calcula y muestra varias métricas de evaluación para el clustering, incluyendo la matriz de confusión, frecuencia, precisión, recall, F1 score, ROC AUC score y la curva ROC. También muestra el reporte de clasificación.

## Reservoir Computing Echo State Network (RC ESN)

La idea es dividir la implementación del Reservoir Computing (RC) en dos objetos: uno que defina la arquitectura base de un RC y otro que implemente la lógica específica de un Echo State Network (ESN). De esta manera, si queremos modificar la lógica para procesar la entrada de otra forma, podríamos hacerlo fácilmente. Además, si deseamos explorar arquitecturas más complejas como deepESN, esta estructura modular nos permitirá adaptarnos sin grandes cambios.

Para lograr esto, crearemos dos clases independientes. Una clase definirá un objeto que mantenga la arquitectura básica de cualquier RC, con una capa de entrada, una capa interna o reservorio, y una capa de salida. La segunda clase instanciará un objeto ESN, que permitirá que el RC se comporte como un ESN, procesando la información como una serie temporal y capturando su dinámica temporal. De esta forma, en el futuro, podremos modificar la lógica del reservorio interno sin afectar la arquitectura estándar del RC.

## Opciones y razones

1. **Separación de la arquitectura y la lógica**
    - Mantener la arquitectura y la lógica separadas facilita la modificación y mejora de cada parte sin afectar la otra. Esto promueve la reutilización del código y permite ajustes específicos de manera eficiente.

2. **Modularidad**
    - Crear una implementación modular permite explorar y desarrollar arquitecturas más complejas, como DeepESN, sin realizar grandes cambios en el código base. La modularidad es clave para la escalabilidad y el mantenimiento del sistema. Esta forma de implementación facilita la creación de una arquitectura profunda de ESN denominada DeepESN (ver Apéndice *DeepESN*).

3. **Facilidad de adaptación**
    - Al tener la lógica de procesamiento separada, se puede cambiar cómo se procesan las entradas sin alterar la estructura general del RC. Esto es útil para experimentar con diferentes métodos de procesamiento y mejorar el rendimiento del sistema.

4. **Instanciación de objetos específicos**
    - Instanciar un objeto específico para ESN asegura que el sistema se comporte según los principios del ESN, capturando la dinámica temporal de las series de datos. Esto también facilita la futura implementación de otros tipos de RC sin reescribir toda la arquitectura.

5. **Mantenimiento de la arquitectura estándar**
    - Tener una arquitectura estándar y estable permite que cualquier cambio en la lógica del reservorio interno no afecte el funcionamiento general del RC. Esto es crucial para mantener la integridad del sistema.

Tanto la clase MyESN como MyRC y el módulo tensorPCA.py se incluye en un módulo creado para ello denominado `MyRC.py`. Dicho módulo `MyRC.py` requiere los siguientes paquetes de Python para su correcto funcionamiento. Asegúrate de que todos ellos estén instalados antes de ejecutar el módulo:

- `torch`
- `torch.nn`
- `torch.optim`
- `torch.nn.init`
- `re`
- `os`
- `time`
- `random`
- `numpy` (`np`)
- `seaborn` (`sns`)
- `networkx` (`nx`)
- `matplotlib.pyplot` (`plt`)
- `sklearn.svm.SVC`
- `scipy.io.loadmat`
- `sklearn.manifold.TSNE`
- `sklearn.decomposition.PCA`
- `sklearn.linear_model.Ridge`
- `scipy.spatial.distance.cdist`
- `sklearn.multiclass.OneVsRestClassifier`
- `sklearn.neural_network.MLPClassifier`
- `sklearn.metrics.accuracy_score`
- `sklearn.metrics.f1_score`
- `sklearn.metrics.multilabel_confusion_matrix`
- `sklearn.metrics.precision_score`
- `sklearn.metrics.recall_score`
- `sklearn.metrics.roc_auc_score`
- `sklearn.metrics.roc_curve`
- `sklearn.metrics.classification_report`
- `scipy.spatial.distance.pdist`
- `scipy.spatial.distance.squareform`
- `base.tensorPCA`
- `from pyunicorn.timeseries.recurrence_plot import RecurrencePlot`

Este módulo proporciona una arquitectura flexible para la implementación de RC, permitiendo modificaciones y mejoras en la lógica del procesamiento de señales sin afectar la estructura general del sistema. Esto es especialmente útil para la investigación y desarrollo en el campo del aprendizaje automático y la neurociencia.

## Apéndice DeepESN

Para llevar esta implementación un paso más allá, podríamos considerar la arquitectura de un DeepESN. Un DeepESN consta de múltiples capas de reservorios, cada una de las cuales captura diferentes niveles de temporalidad en las señales. La modularidad y la separación de la lógica en nuestra implementación permiten fácilmente la adaptación de una arquitectura DeepESN en el futuro.

La arquitectura DeepESN se puede implementar añadiendo capas adicionales de reservorios y ajustando los parámetros de cada capa para capturar diferentes dinámicas temporales. Este enfoque ha demostrado ser eficaz en diversas aplicaciones, incluyendo el procesamiento de señales temporales complejas como las EEG.
