<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

Para utilizar MyRC con modelos supervisados y diferentes tipos de readouts como SVM, MLP, y regresión lineal (ridge), se sigue un proceso estándar de entrenamiento y evaluación.

## Diagrama de Procesos Supervisado 

```mermaid
graph TD
   A[Recolección de Señales EEG] --> B[Preprocesamiento]
    B --> C[Config - Reservoir Computing]
    C --> D[Obtención de Estados Neuronales]
    D --> E[mts_state, mts_inter, mts_hilbert]
    E --> F1[Tratamiento Estados Neuronales]
    F1 --> G[Selección de Readout: svm, ovr, mlp, lin,];
    G --> H[Aplicación modelo supervisado];
    H --> I[Métricas de Resultados];
    I --> J[Evaluación de Resultados];
    J --> K[Final];
    E --> F2[Cálculo de Distancia Coseno];
    F2 --> G;
     
```

### Entrenamiento con Fit [Volver al Inicio](#Modelos-Supervisados-con-Readout-en-MyRC)

Primero, se entrena el modelo MyRC utilizando el método `fit`, pasando los datos de entrenamiento (`X_train` y `y_train`):

```python
X_normalized  = standardize_eeg_signals_opt(X_train)
X_normalized_train, y_train, X_normalized_test, y_test = split_data (X_normalized, y)

# Configuración y ajuste inicial de MyESN y MyRC
model_clus = MyESN(config_clus)
model_clus.plot_spectral_graph()
 
# Instanciar y ajustar el modelo MyRC
my_rc = MyRC(model_clus, config_clus)
my_rc.fit(X_normalized_train, y_train)
```

#### Evaluación con Fit Evaluate [Volver al Inicio](#Modelos-Supervisados-con-Readout-en-MyRC)

Después de entrenar el modelo, se utiliza el método fit_evaluate para evaluar el rendimiento del modelo en datos de prueba (X_test y y_test):

```python

accuracy = my_rc.fit_evaluate(X_normalized_test, y_test)
print(f'Accuracy on test set: {accuracy}')
```
## Modelos ML Utilizados [Volver al Inicio](#Modelos-Supervisados-con-Readout-en-MyRC)

En el API de MyRC, se pueden utilizar diferentes readouts para la clasificación supervisada, cada uno con sus parámetros de configuración específicos:

- **Regresión Ridge (`readout_type='lin'`)**:
  - `w_ridge`: Regularización de la regresión de ridge.

- **SVM (`readout_type='svm'`)**:
  - `svm_kernel`: Tipo de kernel SVM ('linear', 'rbf').
  - `svm_gamma`: Ancho del kernel RBF.
  - `svm_C`: Regularización para el hiperplano SVM.

- **MLP (`readout_type='mlp'`)**:
  - `mlp_num_epochs`: Número de épocas para entrenar el MLP.
  - `mlp_w_l2`:  parámetro para controlar la norma L2 para evitar sobreajuste.
  - `mlp_layout`: Neuronas en cada capa del MLP.
  - `mlp_layout`: Neuronas en cada capa del MLP.
  - `mlp_batch_size`: Tamaño del batch para el entrenamiento del MLP.
  - `mlp_learning_rate`: Tasa de aprendizaje del MLP.
  - `mlp_learning_rate_type`: Tipo de tasa de aprendizaje ('constant', 'adaptive').

Estos readouts permiten adaptar MyRC para tareas de clasificación supervisada, ajustando los parámetros según las necesidades específicas del problema.

## Ejemplo de Uso de MyRC con Readout SVM [Volver al Inicio](#Modelos-Supervisados-con-Readout-en-MyRC)

```python
# Configuración del modelo MyESN y MyRC con readout SVM 
config_clas = {
    'seed': 1,
    'init_type': 'orthogonal',
    'init_std': 0.01,
    'init_mean': 0,
    'input_size': 10,
    'input_scaling': 0.1,
    'n_drop': None,
    'washout': 'init',
    'use_input_bias': True,
    'use_input_layer': True,
    'bidir': True,
    'dimred_method': 'tenpca',
    'n_dim': 50,
    'mts_rep': 'reservoir',
    'w_ridge_embedding': 1.0,
    'readout_type': 'svm',
    'threshold': 0.5,
    'svm_kernel': 'linear',
    'svm_gamma': 0.005,
    'svm_C': 5.0,
    'w_ridge': 5.0,
    'mlp_num_epochs': 2000,
    'mlp_layout': (100, 100),
    'mlp_batch_size': 32,
    'mlp_learning_rate': 0.01,
    'mlp_learning_rate_type': 'constant',
    'mlp_w_l2': 0.001,
    'n_internal_units': 480,
    'spectral_radius': 0.59,
    'leak': 0.4,
    'nonlinearity': 'relu',
    'connectivity': 0.6,
    'noise_level': 0.1,
    'circle': False,
    'plasticity_synaptic': None,
    'theta_m': 0.01,
    'plasticity_intrinsic': None,
    'learning_rate': 0.9,
    'new_activation_function': 'tanh',
    'excitability_factor': 0.01,
    'device': 'cpu'
}

# Instanciar un objeto MyESN y trazar el gráfico espectral
model_esn_clas = MyESN(config_clas)
model_esn_clas.plot_spectral_graph()

# Instanciar un objeto MyRC con el modelo MyESN configurado
my_rc = MyRC(model_esn_clas, config_clas)

# Entrenar el modelo MyRC con datos de entrenamiento
result_rc = my_rc.fit(X_train, y_train)
rc_state, rc_dim_states, input_repr, output_redout_layer = result_rc
print(f'output_redout_layer: {rc_state.shape}')

# Evaluar el modelo utilizando datos de prueba
report = my_rc.fit_evaluate(X_test, y_test)
print('* report:')
print(report)
print('************** FIN CLASIFICACION  ************************************')

# Resultados de la clasificación
print('Y los resultados de la clasificación:')
print(f'Accuracy: {report["accuracy"]}')
print(f'Precision: {report["precision"]}')
print(f'Recall: {report["recall"]}')
print(f'F1 Score: {report["f1-score"]}')
print(f'ROC AUC Score: {report["roc-auc-score"]}')
print('Classification Report:')
print(report["classification_report"])

```
#### Interpretación de resultados: [Volver al Inicio](#Modelos-Supervisados-con-Readout-en-MyRC)
Los resultados se muestran en este formato:

| Metric            | Value |
|-------------------|-------|
| Accuracy          | 1.0   |
| Precision         | 1.0   |
| Recall            | 1.0   |
| F1 Score          | 1.0   |
| ROC AUC Score     | 1.0   |

### Classification Report

|              | precision | recall | f1-score | support |
|--------------|-----------|--------|----------|---------|
|       0      |    1.00   |  1.00  |   1.00   |    5    |
|       1      |    1.00   |  1.00  |   1.00   |    3    |
|   micro avg   |    1.00   |  1.00  |   1.00   |    8    |
|   macro avg   |    1.00   |  1.00  |   1.00   |    8    |
| weighted avg |    1.00   |  1.00  |   1.00   |    8    |
| samples avg  |    1.00   |  1.00  |   1.00   |    8    |

## Nota sobre Opciones y Líneas de Investigación [Volver al Inicio](#Modelos-Supervisados-con-Readout-en-MyRC)

Al igual que en el caso de los modelos no supervisados, en el contexto supervisado de MyRC también existen diversas opciones y líneas de investigación dependiendo de los datos con los que se trabaje:

```python
# Preparación de los datos para análisis y clustering
mts_state = rc_state.reshape(rc_state.shape[0], -1)  # Ajuste al formato adecuado
mts_inter = input_repr
mts_hilbert = environment_hilbert(mts_state)

# Aplicación de clustering (ejemplo con K-means)
# Podemos aplicar K-means a diferentes aspectos:
# - mts_state: estudiamos los patrones internos de la dinámica temporal de la activación asociadas a las neuronas internas.
# - mts_inter: similar a mts_state pero utilizando la representación de estos estados internos.
# - mts_hilbert: obtenemos la envolvente de actividad de las neuronas.

# Además, en lugar de trabajar con los estados internos o la dinámica temporal, podríamos obtener la similitud entre sujetos
# y trabajar con dicha similitud. En este caso, trabajaríamos sobre la similitud entre estados neuronales de los sujetos.
similarity_matrix_state = cosine_similarity(mts_state)
np.fill_diagonal(similarity_matrix_state, 0)

similarity_matrix_inter = cosine_similarity(mts_inter)
np.fill_diagonal(similarity_matrix_inter, 0)

similarity_matrix_hilbert = cosine_similarity(mts_hilbert)
np.fill_diagonal(similarity_matrix_hilbert, 0)

# Puedes seleccionar una vía de estudio:
# - Estados internos: mts_state, mts_inter o mts_hilbert
# - Similitud: similarity_matrix_state, similarity_matrix_inter, similarity_matrix_hilbert
```
En este caso, ***al igual que en el enfoque no supervisado, es crucial considerar cuidadosamente qué tipo de datos se utilizan para poder evaluar correctamente los resultados y derivar conclusiones significativas y pertinentes para la discusión. Es importante seleccionar la metodología más adecuada según el tipo de análisis y los objetivos específicos del estudio.***