<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

# `ExtractFeatures` Module Documentation

## Overview

The `ExtractFeatures` module is designed for extracting various features from EEG signals. The module provides methods to perform wavelet transformations, calculate statistical features, and apply different feature selection techniques.

## Class: `ExtractFeatures`

### Methods

#### `__init__()`

Initializes an `ExtractFeatures` object and sets the creation date to the current datetime.

#### `add_features(self, nombre_columna, caracteristica)`

Adds features to the internal DataFrame (`features_df`).

**Parameters:**
- `nombre_columna` (str): The name of the column to add.
- `caracteristica` (pd.Series or np.ndarray): The feature values to add.

#### `get_paper_features(self)`

Returns the DataFrame containing all the extracted features.

**Returns:**
- `pd.DataFrame`: The DataFrame with all extracted features.

#### `wavelet_transform(self, data, wavelet, channels, level=3)`

Performs wavelet transformation on the given data using the specified wavelet.

**Parameters:**
- `data` (np.ndarray): The input signal data.
- `wavelet` (function): The wavelet transform function from `pywt` or custom.
- `channels` (list of str): The list of channel names.
- `level` (int, optional): The level of wavelet decomposition. Default is 3.

**Returns:**
- `pd.DataFrame`: DataFrame containing wavelet transform features.

#### `wavelets_to_df(self, res_swt, channels, level=3)`

Converts the wavelet transformation results to a DataFrame.

**Parameters:**
- `res_swt` (list of np.ndarray): The results from the wavelet transform.
- `channels` (list of str): The list of channel names.
- `level` (int, optional): The level of wavelet decomposition. Default is 3.

**Returns:**
- `pd.DataFrame`: DataFrame with wavelet features.

#### `PeaktoPeak(self, psg_signal, channels)`

Calculates the peak-to-peak amplitude for each channel.

**Parameters:**
- `psg_signal` (np.ndarray): The input signal data.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with peak-to-peak amplitude features.

#### `PeaktoPeak_to_df(self, res_PeaktoPeak, channels)`

Converts peak-to-peak results to a DataFrame.

**Parameters:**
- `res_PeaktoPeak` (np.ndarray): The results of peak-to-peak calculations.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with peak-to-peak features.

#### `Entropy(self, data, channels)`

Calculates the entropy of the signal.

**Parameters:**
- `data` (np.ndarray): The input signal data.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with entropy features.

#### `Entropy_to_df(self, res_entropy, channels)`

Converts entropy results to a DataFrame.

**Parameters:**
- `res_entropy` (np.ndarray): The results of entropy calculations.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with entropy features.

#### `RSP(self, psg_signal, channels)`

Calculates Relative Spectral Power (RSP) features.

**Parameters:**
- `psg_signal` (np.ndarray): The input signal data.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with RSP features.

#### `RSP_to_df(self, res_rsp, channels)`

Converts RSP results to a DataFrame.

**Parameters:**
- `res_rsp` (np.ndarray): The results of RSP calculations.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with RSP features.

#### `Hjorth_Parameters(self, psg_signal, channels)`

Calculates Hjorth parameters: Activity, Mobility, and Complexity.

**Parameters:**
- `psg_signal` (np.ndarray): The input signal data.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with Hjorth parameters.

#### `Hjorth_Parameters_to_df(self, res_HJorth, channels)`

Converts Hjorth parameters results to a DataFrame.

**Parameters:**
- `res_HJorth` (np.ndarray): The results of Hjorth parameter calculations.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with Hjorth parameters.

#### `Harmonic(self, psg_signal, channels)`

Calculates harmonic parameters including central frequency, bandwidth, and spectral value at the central frequency.

**Parameters:**
- `psg_signal` (np.ndarray): The input signal data.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with harmonic parameters.

#### `Harmonic_to_df(self, res_harmonic, channels)`

Converts harmonic results to a DataFrame.

**Parameters:**
- `res_harmonic` (np.ndarray): The results of harmonic calculations.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with harmonic parameters.

#### `CoefAR(self, psg_signal, channels)`

Calculates autoregressive (AR) coefficients.

**Parameters:**
- `psg_signal` (np.ndarray): The input signal data.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with AR coefficients.

#### `CoefAR_to_df(self, res_coefAR, channels)`

Converts AR coefficients results to a DataFrame.

**Parameters:**
- `res_coefAR` (np.ndarray): The results of AR coefficient calculations.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with AR coefficients.

#### `Percentil(self, psg_signal, channels)`

Calculates percentile features (25th, 50th, 75th percentiles).

**Parameters:**
- `psg_signal` (np.ndarray): The input signal data.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with percentile features.

#### `Percentil_to_df(self, res_percent, channels)`

Converts percentile results to a DataFrame.

**Parameters:**
- `res_percent` (np.ndarray): The results of percentile calculations.
- `channels` (list of str): The list of channel names.

**Returns:**
- `pd.DataFrame`: DataFrame with percentile features.

#### `extract_paper_features(self, eeg_resam, eeg_names, eeg_eog_resam, eeg_eog_names, level=3)`

Extracts various features from the EEG signals and combines them into a single DataFrame.

**Parameters:**
- `eeg_resam` (np.ndarray): Resampled EEG data.
- `eeg_names` (list of str): Names of the EEG channels.
- `eeg_eog_resam` (np.ndarray): Resampled EEG and EOG data.
- `eeg_eog_names` (list of str): Names of the EEG and EOG channels.
- `level` (int, optional): Wavelet decomposition level. Default is 3.

**Returns:**
- `pd.DataFrame`: DataFrame with all extracted features.

#### `normalice_matrix_features(self, df_features)`

Normalizes the features in the DataFrame to the range [0, 1].

**Parameters:**
- `df_features` (pd.DataFrame): The DataFrame with features to normalize.

**Returns:**
- `pd.DataFrame`: Normalized DataFrame.

#### `remove_constant_features(self, X, threshold=0.001)`

Removes features with very low variance.

**Parameters:**
- `X` (np.ndarray): The matrix of features.
- `threshold` (float, optional): Minimum variance threshold. Default is 0.001.

**Returns:**
- `X_filtrado` (np.ndarray): Filtered feature matrix.
- `indices_eliminados` (list of int): Indices of the removed features.

#### `select_features(self, features, labels, func_select=mutual_info_classif)`

Selects the most relevant features based on a feature selection function and cross-validation.

**Parameters:**
- `features` (np.ndarray): The matrix of features.
- `labels` (np.ndarray): The vector of labels.
- `func_select` (function, optional): Feature selection function. Default is `mutual_info_classif`.

**Returns:**
- `selected_features` (np.ndarray): Indices of selected features.

#### `jaccard_similarity(self, set1, set2)`

Calculates the Jaccard similarity between two sets.

**Parameters:**
- `set1` (set): The first set.
- `set2` (set): The second set.

**Returns:**
- `float`: Jaccard similarity coefficient.

#### `dice_similarity(self, set1, set2)`

Calculates the Dice similarity between two sets.

**Parameters:**
- `set1` (set): The first set.
- `set2` (set): The second set.

**Returns:**
- `float`: Dice similarity coefficient.

#### `consensus_metric(self, subject_selections)`

Calculates a consensus metric based on feature selections across multiple subjects.

**Parameters:**
- `subject_selections` (list of lists): List of feature selections from different subjects.

**Returns:**
- `list`: Consensus metric for feature selection.

#### `select_features_by_consensus(self, features_list, threshold=14)`

Selects features based on consensus across multiple feature selection lists.

**Parameters:**
- `features_list` (list of lists): List of feature selections from different subjects.
- `threshold` (int, optional): Minimum number of subjects that must select a feature. Default is 14.

**Returns:**
- `list`: Indices of selected features by consensus.

#### `select_features_with_rfe(self, X, y, num_features=10)`

Selects features using Recursive Feature Elimination (RFE).

**Parameters:**
- `X` (np.ndarray): The matrix of features.
- `y` (np.ndarray): The vector of labels.
- `num_features` (int, optional): Number of features to select. Default is 10.

**Returns:**
- `list`: Indices of selected features.

## Example Usage

```python
import numpy as np
import pandas as pd
from ExtractFeatures import ExtractFeatures

# Initialize the feature extractor
extractor = ExtractFeatures()

# Create a sample 3D matrix of EEG signals (subjects x channels x samples)
eeg_data = np.random.rand(10, 5, 1000)  # 10 subjects, 5 channels, 1000 samples
eeg_names = [f'Channel_{i}' for i in range(5)]

# Create a sample 3D matrix of EOG signals
eeg_eog_data = np.random.rand(10, 5, 1000)  # Same dimensions as EEG data
eeg_eog_names = [f'Channel_{i}' for i in range(5)]

# Extract features
features_df = extractor.extract_paper_features(eeg_data, eeg_names, eeg_eog_data, eeg_eog_names)

# Normalize features
normalized_features_df = extractor.normalice_matrix_features(features_df)

print(normalized_features_df)
```