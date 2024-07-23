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

 
 <p align="center">
  <img src="https://github.com/user-attachments/assets/8345a6cb-aff0-4875-9754-81158f6d4a84" alt="Clase EEG_Data con los atributos internos y sus métodos">
<br> Clase EEG_Data con lo atributos internos y sus métodos
</p>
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


Un ejemplo para realizar el preprocesado de las señales EEG que se tiene en el notebook `eeg_dateset_creator.ipynb` se m,uestra a continuación:
```python
import os           # Para operaciones del sistema de archivos.
import mne          # Para manejar señales EEG.
import sys          # Para interactuar con el sistema.
import argparse     # Para analizar los argumentos de la línea de comandos.
import numpy as np  # Para manipulación de matrices y operaciones numéricas.

from base.eeg import load_data, assing_channels_dt, filtering_dt
from base.eeg import all_channels, eeg_channels, eog_channels, exg_channels
from base.eeg import process_eeg_data_with_ica, process_eeg_data_without_ica
from base.eeg import assing_channels_dt, filtering_dt, extract_features_eeg_dataset

channel_s = ['Fp1', 'Fp2', 'F3', 'F4', 'F7', 'F8', 'Fz', 'AFz',
              'C3', 'C4', 'Cz', 'P3', 'P4', 'Pz', 'O1', 'O2', 'Oz']

channel_z = ['Oz', 'POz', 'Pz', 'CPz', 'Fpz', 'AFz', 'Fz', 'FCz', 'Cz'] # 'Iz'

channel_d = ['Fp1', 'AF7', 'AF3', 'F1', 'F3', 'F5', 'F7', 'FT7',
              'FC5', 'FC3', 'FC1', 'C1', 'C3', 'C5', 'T7', 'TP7',
              'CP5', 'CP3', 'CP1', 'P1', 'P3', 'P5', 'P7', 'P9',
              'PO7', 'PO3', 'O1', 'Oz', 'POz', 'Pz', 'CPz',
              'Fpz', 'Fp2', 'AF8', 'AF4', 'AFz', 'Fz']  # 'Iz'

channel_i = ['Oz', 'POz', 'Pz', 'CPz',
              'Fpz', 'Fp2', 'AF8', 'AF4', 'AFz', 'Fz', 'F2', 'F4',
              'F6', 'F8', 'FT8', 'FC6', 'FC4', 'FC2', 'FCz', 'Cz',
              'C2', 'C4', 'C6', 'T8', 'TP8', 'CP6', 'CP4', 'CP2',
              'P2', 'P4', 'P6', 'P8', 'P10', 'PO8', 'PO4', 'O2']  # 'Iz'

channel_eeg = ['Fp1', 'AF7', 'AF3', 'F1', 'F3', 'F5', 'F7', 'FT7',
               'FC5', 'FC3', 'FC1', 'C1', 'C3', 'C5', 'T7', 'TP7',
               'CP5', 'CP3', 'CP1', 'P1', 'P3', 'P5', 'P7', 'P9',
               'PO7', 'PO3', 'O1', 'Iz', 'Oz', 'POz', 'Pz', 'CPz',
               'Fpz', 'Fp2', 'AF8', 'AF4', 'AFz', 'Fz', 'F2', 'F4',
               'F6', 'F8', 'FT8', 'FC6', 'FC4', 'FC2', 'FCz', 'Cz',
               'C2', 'C4', 'C6', 'T8', 'TP8', 'CP6', 'CP4', 'CP2',
               'P2', 'P4', 'P6', 'P8', 'P10', 'PO8', 'PO4', 'O2']

selectChannels_options = ['s', 'z', 'd', 'i', 'eeg']
ICAflag_options        = [True, False]
feature_options        = [True, False]

def save_data (dt_eeg, type_group, selectChannels, cut_low, decim, ICAflag, featuresFlag, verbose = False):
    print (f'* save_data:dt_eeg :{dt_eeg}')
    if selectChannels is None: selectChannels = 'eeg'

    filename_prefix = f"dt_{type_group}_{selectChannels}_"

    if ICAflag:
        filename_prefix += "ICA_"

    if featuresFlag:
        filename_prefix += "features_"

    filename_suffix = f"{cut_low}_{decim}.npy"
    filename        = os.path.join("./dtset", filename_prefix + filename_suffix)


    # Verificar si el directorio "./data" existe, y crearlo si no
    if not os.path.exists ("dtset"):
      os.makedirs ("dtset")

    if verbose: print(f'Guardamos el fichero de datos:{filepath}')
    filepath = os.path.join (".", filename)
    np.save (filepath, dt_eeg)

def ica_extract (dataset_Younger, dataset_Older, cut_low, decim, selectChannels, channel_s, channel_z,
                       channel_d, channel_i, channel_eeg, featuresFlag, ICAflag, var_thresh, amp_thresh,
                       peak_thresh, ecg_thresh, verbose = False, trazas = True):

    selected_electrodes = {
        's': channel_s,
        'z': channel_z,
        'd': channel_d,
        'i': channel_i,
        'eeg': channel_eeg
    }.get (selectChannels, eeg_channels)

    dataset_RC_y = None
    dataset_RC_o = None

    if featuresFlag:
        if trazas: print(f' 3. Aplicamos Eliminación Artefactos y Extracción de características.' if ICAflag else f' 3. Extraccón de características sin aplicar Eliminación Artefactos')

        dataset_RC_y = extract_features_eeg_dataset (dataset_Younger, selected_electrodes, var_thresh = var_thresh,
                                                                amp_thresh = amp_thresh, peak_thresh = peak_thresh,
                                                                ecg_thresh = ecg_thresh, icaFlag = ICAflag, debug = True)
        # dataset_RC_y = np.transpose (dataset_RC_y, (0, 2, 1))
        if trazas: print(f'dataset_RC_y: {dataset_RC_y.shape}')

        dataset_RC_o = extract_features_eeg_dataset (dataset_Older, selected_electrodes, var_thresh = var_thresh,
                                                                amp_thresh = amp_thresh, peak_thresh = peak_thresh,
                                                                ecg_thresh = ecg_thresh, icaFlag = ICAflag, debug = True)
        # dataset_RC_o = np.transpose (dataset_RC_o, (0, 2, 1))
        if trazas: print(f'dataset_RC_o: {dataset_RC_o.shape}')
    else:
        print("* SIN EXTRACCION DE CARACTERISTICA")
        if ICAflag:
            print("* CON ELIMINACION ARTEFACTOS")
            if trazas: print(f' 3. Aplicamos Eliminación Artefactos')

            dataset_RC_y = process_eeg_data_with_ica (dataset_Younger, selected_electrodes, var_thresh = var_thresh,
                                                       amp_thresh = amp_thresh, ecg_thresh = ecg_thresh, peak_thresh = peak_thresh,
                                                       debug = verbose)
            if trazas: print(f'dataset_RC_y.shape: {dataset_RC_y.shape}')

            dataset_RC_o = process_eeg_data_with_ica (dataset_Older, selected_electrodes, var_thresh = var_thresh,
                                                      amp_thresh = amp_thresh, ecg_thresh = ecg_thresh, peak_thresh = peak_thresh,
                                                      debug = verbose)
            if trazas: print(f'dataset_RC_o.shape: {dataset_RC_o.shape}')
        else:
            print("* SIN ELIMINACION ARTEFACTOS")
            if trazas: print(f' 3. No Aplicamos Eliminación Artefactos')

            dataset_RC_y = process_eeg_data_without_ica(dataset_Younger, selected_electrodes, debug = verbose)
            if trazas: print(f'dataset_RC_y.shape: {dataset_RC_y.shape}')

            dataset_RC_o = process_eeg_data_without_ica(dataset_Older, selected_electrodes, debug = verbose)
            if trazas: print(f'dataset_RC_o.shape: {dataset_RC_o.shape}')

    return dataset_RC_y, dataset_RC_o

def preprocess_datasets (dataset_Younger, dataset_Older, all_channels, eeg_channels, eog_channels,
                         exg_channels, ex_type_channels, cut_low, decim, trazas = False):
    """
      Realiza el preprocesado de los conjuntos de datos EEG.

      Parámetros:
      -----------
        dataset_Younger : DataFrame
            Conjunto de datos de sujetos más jóvenes.
        dataset_Older : DataFrame
            Conjunto de datos de sujetos más mayores.
        all_channels : list
            Lista de todos los canales.
        eeg_channels : list
            Lista de canales EEG.
        eog_channels : list
            Lista de canales EOG.
        exg_channels : list
            Lista de canales EXG.
        ex_type_channels : list
            Tipos de canales EXG.
        cut_low : float
            Filtro de corte bajo para el preprocesado.
        decim : int
            Factor de decimación para el remuestreo.
        trazas : bool, opcional
            Si es True, imprime información de depuración. El valor predeterminado es False.

      Retorna:
      --------
        None
    """

    if trazas:
        print(f'* dataset_Younger: {dataset_Younger.shape}')
        print(f'* dataset_Older: {dataset_Older.shape}')

    if trazas:
        print(f' 2. Asignamos los canales y tipos de canales. tomamos los canales ex como canales: {ex_type_channels}')

    assing_channels_dt (dataset_Younger, all_channels, eeg_channels, eog_channels, exg_channels, exg_type = ex_type_channels)
    assing_channels_dt (dataset_Older, all_channels, eeg_channels, eog_channels, exg_channels, exg_type = ex_type_channels)

    print(' - Fase de preprocesado de datos')

    if trazas:
        print(f' 2. Aplicamos Filtrado: {cut_low} y remuestreo: {decim}')

    filtering_dt (dataset_Younger, cut_low = cut_low, n_decim = decim)
    filtering_dt (dataset_Older, cut_low = cut_low, n_decim = decim)

def process_datasets (dataset_Younger, dataset_Older, n_y_subject, n_o_subject, rand_load, ex_type_channels,
                                        cut_low, decim, channel_s, channel_z, channel_d, channel_i, channel_eeg, var_thresh,
                                        amp_thresh, ecg_thresh, peak_thresh, ICAflag, featuresFlag, selectChannels,
                                        verbose, verboseGr):


  try:

    print ("Direct Younger:", dataset_Younger.iloc [0]['EEG'].get_raw ().get_data ().shape)
    print ("Direct Older:", dataset_Older.iloc [0]['EEG'].get_raw ().get_data ().shape)
    print ("Number of younger subjects:", n_y_subject)
    print ("Number of older subjects:", n_o_subject)
    print ("ex_type_channels:", ex_type_channels)
    print ("cut_low:", cut_low)
    print ("decim:", decim)
    print ("var_thresh:", var_thresh)
    print ("amp_thresh:", amp_thresh)
    print ("ecg_thresh:", ecg_thresh)
    print ("peak_thresh:", peak_thresh)
    print ("selectChannel:", selectChannels)
    print ("ICA flag:", ICAflag)
    print ("features flag:", featuresFlag)
    print ("rand_load:", rand_load)
    print ("verbose:", verbose)
    print ("verbose:", verboseGr)

    print (' - Iniciamos la Carga de Datos y el Script')



    dataset_RC_y, dataset_RC_o = ica_extract (dataset_Younger, dataset_Older, cut_low, decim, selectChannels, channel_s, channel_z,
                                                      channel_d, channel_i, channel_eeg, featuresFlag, ICAflag, var_thresh, amp_thresh,
                                                      peak_thresh, ecg_thresh, verbose = False)

    print(f'dataset_RC_y.shape: {dataset_RC_y.shape}')
    print(f'dataset_RC_o.shape: {dataset_RC_o.shape}')

    print ('- Guardamos los datos en el directorio ./dataset')

    if verbose: print (f' 4.1. Guardamos los datos EEG preprocesados de Younger')
    save_data(dataset_RC_y, "Younger", selectChannels, cut_low, decim, ICAflag, featuresFlag, verbose)

    if verbose: print (f' 4.1. Guardamos los datos EEG preprocesados de Older')
    save_data (dataset_RC_o, "Older", selectChannels, cut_low, decim, ICAflag, featuresFlag, verbose)

  except ValueError as e:
    print(f"Error para el Scritp: {e}")
if verbose:
    print(f' 1. Cargamos los datos del numero de sujetos jovenes:{n_y_subject} y Mayores:{n_o_subject}')

# Directorios de jóvenes y mayores
direct_Younger = './Younger'  # Reemplazar 'Younger' con la ruta al directorio de los jóvenes
direct_Older   = './Older'    # Reemplazar 'Older' con la ruta al directorio de los mayores

dataset_Younger, dataset_Older = load_data(direct_Younger=direct_Younger, direct_Older=direct_Older,
                                           n_y_subject=n_y_subject, n_o_subject=n_o_subject, rand_load=rand_load,
                                           verbose=verbose, verbose_gr=verboseGr)

print(f'dataset_Younger.shape: {dataset_Younger.shape}')
print(f'dataset_Older.shape: {dataset_Older.shape}')

# Asignamos tipos de canales y filtramos las señales
preprocess_datasets(dataset_Younger, dataset_Older, all_channels, eeg_channels, eog_channels,
                     exg_channels, ex_type_channels, cut_low, decim, trazas=True)

print(f"**** Processing with selectChannels = {selectChannels} and ICAflag = {ICAflag} and featureFlag:{featuresFlag}")
process_datasets(dataset_Younger, dataset_Older, n_y_subject, n_o_subject, rand_load, ex_type_channels,
                  cut_low, decim, channel_s, channel_z, channel_d, channel_i, channel_eeg, var_thresh, amp_thresh,
                  ecg_thresh, peak_thresh, ICAflag, featuresFlag, selectChannels, verbose, verboseGr)


```