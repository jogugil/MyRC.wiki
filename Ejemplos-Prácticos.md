# Implementación y Uso DeepMyRC

En el módulo *myrc.py* se implementa la clase *MyDeepRC* basada en las dos clases implementads en el mismo módulo {*MyESN*,*MyRC*}. Por tanto, al igual que la clase *MyRC* se configura mediante el diccionario *config*, la clase DeepMyRC tambien se configurará con un mismo diccionario añadiendo tantos componentes de joperparñametros como capas internas ESN se deseen tener. 


Un ejemplo de uso e implementación de la clase DeepRC se muestra a continuación:


```python
deep_esn_config = {
    'seed': 1,
    'layers': [
        {  'init_type':'orthogonal',
            'init_std':0.01,
            'init_mean':0,
            'input_size': 10,
            'n_internal_units': 480,
            'spectral_radius': 0.4,
            'leak': 0.8,
            'input_scaling': 1.0,
            'connectivity': 0.5,
            'noise_level': 0.01,
            'nonlinearity': 'relu',
            'use_input_bias': True,
            'use_input_layer': True,
            'circle': False,
            'plasticity_synaptic':None,
            'theta_m':0.01,
            'plasticity_intrinsic':None,
            'learning_rate':0.9,
            'new_activation_function':'tanh',
            'excitability_factor':0.01,
            'device':'cpu'
        },
        { 'init_type':'orthogonal',
            'init_std':0.01,
            'init_mean':0,
            'input_size': 480,
            'n_internal_units': 240,
            'spectral_radius': 0.6,
            'leak': 0.5,
            'input_scaling': 1.0,
            'connectivity': 0.4,
            'noise_level': 0.1,
            'nonlinearity': 'relu',
            'use_input_bias': True,
            'use_input_layer': True,
            'circle': False,
            'plasticity_synaptic':None,
            'theta_m':0.01,
            'plasticity_intrinsic':None,
            'learning_rate':0.9,
            'new_activation_function':'tanh',
            'excitability_factor':0.01,
            'device':'cpu'
        },
        { 'init_type':'orthogonal',
            'init_std':0.01,
            'init_mean':0,
            'input_size': 240,
            'n_internal_units': 120,
            'spectral_radius': 0.4,
            'leak': 0.5,
            'input_scaling': 1.0,
            'connectivity': 0.8,
            'noise_level': 0.1,
            'nonlinearity': 'relu',
            'use_input_bias': True,
            'use_input_layer': True,
            'circle': False,
            'plasticity_synaptic':None,
            'theta_m':0.01,
            'plasticity_intrinsic':None,
            'learning_rate':0.9,
            'new_activation_function':'tanh',
            'excitability_factor':0.01,
            'device':'cpu'
        }
    ],
    'nonlinearity': 'tanh',  # 'relu','tanh' para mlp
    'use_input_bias': True,
    'readout_type': None,  # Ridge regression
    'w_ridge': 5.0,
    'n_drop': None,
    'washout':'init',
    'mts_rep':'reservoir',
    'learning_rate': 0.1,
    'random_state': 1,
    'bidir': False,
    'circle': False,
    'dimred_method': 'tenpca',
    'n_dim': 44,
    'threshold':0.5,
    'svm_kernel': 'linear',
    'svm_gamma': 0.005,
    'mlp_layout': (100, 100),
    'num_epochs': 2000,
    'mlp_batch_size':32,
    'mlp_learning_rate':0.01,
    'mlp_learning_rate_type':'constant', # 'constant' or 'adaptive'
    'w_l2': 0.001,
    'max_depth':12,
    'n_estimators':100,
    'w_ridge_embedding':10.0,
    'device':'cpu'
}
import numpy as np

deep_rc = MyDeepRC (deep_esn_config)
# EStado de cada capa interna del RC, estados de la ultima capa interna dle RC, estado con reducción dimensionalidad, Representacion interna del RC, Readout
states_per_layer, final_states, red_states, input_repr, output_rc_layer = deep_rc.fit(Xo)
print ('******************FIN Entrenamiento Deep RC*************')
print('output_rc_layer:', output_rc_layer.shape)
print('final_states:', final_states.shape)
print('states_per_layer:', len(states_per_layer))
print('states_per_layer:', states_per_layer[0].shape)
print('red_states:', red_states.shape)
print('input_repr:', input_repr.shape)

```