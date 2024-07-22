<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">
Se utiliza la librería `scikit-optimize`. La librería scikit-optimize proporciona herramientas avanzadas para la optimización de hiperparámetros mediante técnicas de optimización secuencial basadas en modelos probabilísticos. Entre estas herramientas, destaca la función gp_minimize, la cual se fundamenta en la optimización bayesiana utilizando procesos gaussianos para explorar de manera eficiente el espacio de búsqueda de los hiperparámetros. Este enfoque se basa en la construcción de un modelo probabilístico de la función objetivo (generalmente una métrica de rendimiento como la precisión o el error) y utiliza la información obtenida de las evaluaciones previas para dirigir la búsqueda hacia regiones prometedoras del espacio de hiperparámetros.
    
Esta librería se basa en las función `gp_minimize` que realiza una búsqueda adaptativa iterativa, ajustando continuamente el modelo probabilístico a medida que se realizan nuevas evaluaciones de la función objetivo. De este modo, no solo explora de manera sistemática el espacio de hiperparámetros, sino que también aprovecha la incertidumbre del modelo para equilibrar la exploración (buscar nuevas áreas) y la explotación (buscar áreas con buenos resultados previos). Esto permite encontrar configuraciones de hiperparámetros que optimicen el rendimiento del modelo, incluso en espacios de búsqueda complejos y de alta dimensionalidad. A esta función se le pasa el espacio y dominio de los posibles valores para cada uno de los hiperparámetros a encontrar y la función de evaluación. Esta función de evaluación devolverá el valor de la métrica asociada al clústering realizado en cada instante con los valores de los parámetros encontrados en ese momento. Por lo que de todos los parámetros asociados al diccionario de configuración creado para el API del modelo RC. Se escogen aquellos que se desean evaluar y se crea un espacio de dominios de posibles valores:
    

```python
         space = [
                Real(0.1, 0.5, name='spectral_radius'),
                Real(0.1, 0.9, name='leak'),
                Real(0.1, 1.0, name='input_scaling'),
                Integer(100, 1000, name='n_internal_units'),
                Integer(2, 10, name='n_dim')
            ]
```

 Un ejemplo de script centrado en esta técnica se tiene en el archivo **rc_bayes_v00.py** almacenado en el proyecto MyRC de Github (<a href="https://github.com/jogugil/MyRC">https://github.com/jogugil/MyRC</a>). 
    
Otra opción de algoritmos con probabilidad bayesiana para la búsqueda de los valores óptimos de los hiperparámetros del modelo es usar la librería `optuna`, Un ejemplo subido a la web del proyecto en GitHub es `myrc_parameter_search`. Este notebook busca los ficheros de Youngers y Olders a partir del valor de los parámetros de configuración del entorno (se aplica el método ICA para eliminar artefactos o no se aplica, se utiliza extracción de características o se usa las señales EEG directamente, etc..). Una vez cardas las señales EEG preprocesadas se aplica el algoritmo de probabilidad bayesiana para encontrar aquellos valores óptimos para ciertos hiperparámetros para la capa interna del modelo RC-ESN. Esta librería es más rápida y necesita menos memoria RAM para su uso, lo que le hace ser más eficiente y eficaz par dicho cometido. 

```python
  config = {
        'seed':0,
        'init_type':trial.suggest_categorical('init_type', ['orthogonal', 'trunc_normal', 'binorm']),
        'init_std':trial.suggest_float('init_std', 0.01, 0.05, log = True),
        'init_mean':0,
        'input_size': X.shape[2],
        'n_internal_units': X.shape[2]*10,
        'spectral_radius': trial.suggest_float('spectral_radius', 0.96, 1.00),
        'leak': trial.suggest_float('leak', 0.38, 0.96),
        'input_scaling': 0.10,
        'nonlinearity': trial.suggest_categorical('nonlinearity', ['relu', 'tanh']),
        'connectivity': trial.suggest_float('connectivity', 0.1, 0.5),
        'noise_level': trial.suggest_float('noise_level', 0.1, 10.00),
        'n_drop': trial.suggest_int('n_drop', 0, 100) if trial.suggest_categorical('n_drop_present', [True, False]) else None,
        'washout':'init',
        'w_ridge_embedding':trial.suggest_float('w_ridge_embedding', 10.0, 20.0, log = True),
        'mts_rep': trial.suggest_categorical('mts_rep', ['reservoir', 'output', 'id','last','mean','state']),
        'bidir':'True', # trial.suggest_categorical('bidir', ['True', 'False']),
        'circle': False,
        'dimred_method':  trial.suggest_categorical('dimred_method', ['tenpca', None]),
        'n_dim': trial.suggest_int('n_dim', 30, 75) if trial.suggest_categorical('dimred_method', ['tenpca', None]) == 'tenpca' else 30,
        'use_input_bias':True,
        'use_input_layer':'True', #trial.suggest_categorical('use_input_layer', ['True', 'False']),
        'readout_type': None,
        'threshold':0.3,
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
        'plasticity_synaptic':None, # 'hebb'.'oja', 'covariance','bcm'
        'theta_m':0.01,
        'learning_rate':0.1,
        'plasticity_intrinsic':None, # 'excitability', 'activation_function'
        'new_activation_function':'tanh',
        'excitability_factor':0.01,
        'device': 'cpu'
    }
```