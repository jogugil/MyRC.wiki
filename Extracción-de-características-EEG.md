<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

# Módulo `ExtractFeatures`

## Descripción General

El módulo `ExtractFeatures` está diseñado para extraer diversas características de las señales EEG. El módulo proporciona métodos para realizar transformaciones wavelet, calcular características estadísticas y aplicar diferentes técnicas de selección de características.

## Clase: `ExtractFeatures`

### Métodos

#### `__init__()`

Inicializa un objeto `ExtractFeatures` y establece la fecha de creación en la fecha y hora actuales.

#### `add_features(self, nombre_columna, caracteristica)`

Añade características al DataFrame interno (`features_df`).

**Parámetros:**
- `nombre_columna` (str): El nombre de la columna a añadir.
- `caracteristica` (pd.Series o np.ndarray): Los valores de las características a añadir.

#### `get_paper_features(self)`

Devuelve el DataFrame que contiene todas las características extraídas.

**Retorna:**
- `pd.DataFrame`: El DataFrame con todas las características extraídas.

#### `wavelet_transform(self, data, wavelet, channels, level=3)`

Realiza la transformación wavelet en los datos proporcionados utilizando la wavelet especificada.

**Parámetros:**
- `data` (np.ndarray): Los datos de señal de entrada.
- `wavelet` (función): La función de transformación wavelet de `pywt` o personalizada.
- `channels` (lista de str): La lista de nombres de los canales.
- `level` (int, opcional): El nivel de descomposición wavelet. Por defecto es 3.

**Retorna:**
- `pd.DataFrame`: DataFrame que contiene las características de la transformación wavelet.

#### `wavelets_to_df(self, res_swt, channels, level=3)`

Convierte los resultados de la transformación wavelet a un DataFrame.

**Parámetros:**
- `res_swt` (lista de np.ndarray): Los resultados de la transformación wavelet.
- `channels` (lista de str): La lista de nombres de los canales.
- `level` (int, opcional): El nivel de descomposición wavelet. Por defecto es 3.

**Retorna:**
- `pd.DataFrame`: DataFrame con las características wavelet.

#### `PeaktoPeak(self, psg_signal, channels)`

Calcula la amplitud pico a pico para cada canal.

**Parámetros:**
- `psg_signal` (np.ndarray): Los datos de señal de entrada.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con las características de amplitud pico a pico.

#### `PeaktoPeak_to_df(self, res_PeaktoPeak, channels)`

Convierte los resultados pico a pico a un DataFrame.

**Parámetros:**
- `res_PeaktoPeak` (np.ndarray): Los resultados de los cálculos pico a pico.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con las características pico a pico.

#### `Entropy(self, data, channels)`

Calcula la entropía de la señal.

**Parámetros:**
- `data` (np.ndarray): Los datos de señal de entrada.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con las características de entropía.

#### `Entropy_to_df(self, res_entropy, channels)`

Convierte los resultados de entropía a un DataFrame.

**Parámetros:**
- `res_entropy` (np.ndarray): Los resultados de los cálculos de entropía.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con las características de entropía.

#### `RSP(self, psg_signal, channels)`

Calcula las características de Poder Espectral Relativo (RSP).

**Parámetros:**
- `psg_signal` (np.ndarray): Los datos de señal de entrada.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con las características de RSP.

#### `RSP_to_df(self, res_rsp, channels)`

Convierte los resultados de RSP a un DataFrame.

**Parámetros:**
- `res_rsp` (np.ndarray): Los resultados de los cálculos de RSP.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con las características de RSP.

#### `Hjorth_Parameters(self, psg_signal, channels)`

Calcula los parámetros de Hjorth: Actividad, Movilidad y Complejidad.

**Parámetros:**
- `psg_signal` (np.ndarray): Los datos de señal de entrada.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con los parámetros de Hjorth.

#### `Hjorth_Parameters_to_df(self, res_HJorth, channels)`

Convierte los resultados de los parámetros de Hjorth a un DataFrame.

**Parámetros:**
- `res_HJorth` (np.ndarray): Los resultados de los cálculos de los parámetros de Hjorth.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con los parámetros de Hjorth.

#### `Harmonic(self, psg_signal, channels)`

Calcula parámetros armónicos, incluyendo frecuencia central, ancho de banda y valor espectral en la frecuencia central.

**Parámetros:**
- `psg_signal` (np.ndarray): Los datos de señal de entrada.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con parámetros armónicos.

#### `Harmonic_to_df(self, res_harmonic, channels)`

Convierte los resultados armónicos a un DataFrame.

**Parámetros:**
- `res_harmonic` (np.ndarray): Los resultados de los cálculos armónicos.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con parámetros armónicos.

#### `CoefAR(self, psg_signal, channels)`

Calcula los coeficientes autoregresivos (AR).

**Parámetros:**
- `psg_signal` (np.ndarray): Los datos de señal de entrada.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con coeficientes AR.

#### `CoefAR_to_df(self, res_coefAR, channels)`

Convierte los coeficientes AR a un DataFrame.

**Parámetros:**
- `res_coefAR` (np.ndarray): Los resultados de los cálculos de coeficientes AR.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con coeficientes AR.

#### `Percentil(self, psg_signal, channels)`

Calcula características percentiles (percentiles 25, 50 y 75).

**Parámetros:**
- `psg_signal` (np.ndarray): Los datos de señal de entrada.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con características percentiles.

#### `Percentil_to_df(self, res_percent, channels)`

Convierte los resultados percentiles a un DataFrame.

**Parámetros:**
- `res_percent` (np.ndarray): Los resultados de los cálculos percentiles.
- `channels` (lista de str): La lista de nombres de los canales.

**Retorna:**
- `pd.DataFrame`: DataFrame con características percentiles.

#### `extract_paper_features(self, eeg_resam, eeg_names, eeg_eog_resam, eeg_eog_names, level=3)`

Extrae diversas características de las señales EEG y las combina en un único DataFrame.

**Parámetros:**
- `eeg_resam` (np.ndarray): Datos EEG re-muestreados.
- `eeg_names` (lista de str): Nombres de los canales EEG.
- `eeg_eog_resam` (np.ndarray): Datos EEG y EOG re-muestreados.
- `eeg_eog_names` (lista de str): Nombres de los canales EEG y EOG.
- `level` (int, opcional): Nivel de descomposición wavelet. Por defecto es 3.

**Retorna:**
- `pd.DataFrame`: DataFrame con todas las características extraídas.

#### `normalice_matrix_features(self, df_features)`

Normaliza las características en el DataFrame al rango [0, 1].

**Parámetros:**
- `df_features` (pd.DataFrame): El DataFrame con características a normalizar.

**Retorna:**
- `pd.DataFrame`: DataFrame normalizado.

#### `remove_constant_features(self, X, threshold=0.001)`

Elimina características con varianza muy baja.

**Parámetros:**
- `X` (np.ndarray): La matriz de características.
- `threshold` (float, opcional): Umbral de varianza mínima. Por defecto es 0.001.

**Retorna:**
- `X_filtrado` (np.ndarray): Matriz de características filtrada.
- `indices_eliminados` (lista de int): Índices de las características eliminadas.

#### `select_features(self, features, labels, func_select=mutual_info_classif)`

Selecciona las características más relevantes basadas en una función de selección de características y validación cruzada.

**Parámetros:**
- `features` (np.ndarray): La matriz de características.
- `labels` (np.ndarray): El vector de etiquetas.
- `func_select` (función, opcional): Función de selección de características. Por defecto es `mutual_info_classif`.

**Retorna:**
- `selected_features` (np.ndarray): Índices de características seleccionadas.

#### `jaccard_similarity(self, set1, set2)`

Calcula la similitud de Jaccard entre dos conjuntos.

**Parámetros:**
- `set1` (set): El primer conjunto.
- `set2` (set): El segundo conjunto.

**Retorna:**
- `float`: Coeficiente de similitud de Jaccard.

#### `dice_similarity(self, set1, set2)`

Calcula la similitud de Dice entre dos conjuntos.

**Parámetros:**
- `set1` (set): El primer conjunto.
- `set2` (set): El segundo conjunto.

**Retorna:**
- `float`: Coeficiente de similitud de Dice.

#### `consensus_metric(self, subject_selections)`

Calcula una métrica de consenso basada en las selecciones de características a través de múltiples sujetos.

**Parámetros:**
- `subject_selections` (lista de listas): Lista de selecciones de características de diferentes sujetos.

**Retorna:**
- `list`: Métrica de consenso para la selección de características.

#### `select_features_by_consensus(self, features_list, threshold=14)`

Selecciona características basadas en el consenso a través de múltiples listas de selección de características.

**Parámetros:**
- `features_list` (lista de listas): Lista de selecciones de características de diferentes sujetos.
- `threshold` (int, opcional): Número mínimo de sujetos que deben seleccionar una característica. Por defecto es 14.

**Retorna:**
- `list`: Índices de características seleccionadas por consenso.

#### `select_features_with_rfe(self, X, y, num_features=10)`

Selecciona características utilizando Eliminación Recursiva de Características (RFE).

**Parámetros:**
- `X` (np.ndarray): La matriz de características.
- `y` (np.ndarray): El vector de etiquetas.
- `num_features` (int, opcional): Número de características a seleccionar. Por defecto es 10.

**Retorna:**
- `list`: Índices de características seleccionadas.

## Ejemplo de Uso

```python
import numpy as np
import pandas as pd
from ExtractFeatures import ExtractFeatures

# Inicializar el extractor de características
extractor = ExtractFeatures()

# Crear una matriz 3D de ejemplo de señales EEG (sujetos x canales x muestras)
eeg_data = np.random.rand(10, 5, 1000)  # 10 sujetos, 5 canales, 1000 muestras
eeg_names = [f'Canal_{i}' para i en range(5)]

# Crear una matriz 3D de ejemplo de señales EOG
eeg_eog_data = np.random.rand(10, 5, 1000)  # Mismas dimensiones que los datos EEG
eeg_eog_names = [f'Canal_{i}' para i en range(5)]

# Extraer características
features_df = extractor.extract_paper_features(eeg_data, eeg_names, eeg_eog_data, eeg_eog_names)

# Normalizar características
normalized_features_df = extractor.normalice_matrix_features(features_df)

print(normalized_features_df)
```