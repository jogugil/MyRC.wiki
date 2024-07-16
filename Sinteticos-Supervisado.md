Como se discutió anteriormente, en el proceso de clasificación mediante modelos supervisados, se aplica la capa de readout del modelo RC-ESN. Se han implementado varios modelos base que se pueden parametrizar con la configuración del reservoir. Es importante destacar que, para los datos sintéticos, se ha utilizado el modelo MLP para la clasificación, cuyos resultados detallados se encuentran en el notebook [`synthetic_eeg_v10.ipynb`](https://github.com/jogugil/MyRC). En el caso de los datos reales, se procederá primero con el modelo Ridge y posteriormente con el modelo MLP. Como en cualquier enfoque supervisado, es crucial probar y validar los hiperparámetros del RC-ESN para obtener representaciones internas adecuadas, que se utilizarán en el entrenamiento y la validación de la capa de readout. Los resultados detallados están disponibles en el notebook [`channel_selector_models.ipynb`](https://github.com/jogugil/MyRC).

### Readout: Regresión Ridge

Primero, dividimos los datos en conjuntos de entrenamiento y prueba. En este caso, utilizamos 28 sujetos (jóvenes adultos y mayores) para el entrenamiento y 19 sujetos para la prueba, basados en sus señales EEG respectivas. La clasificación de estos 19 sujetos resultó en una matriz de confusión que muestra una precisión cercana al 80% (Figura 1) y métricas detalladas en la Tabla 1, obtenidas sin una optimización exhaustiva de los hiperparámetros del RC-ESN ni de la capa de readout. La curva ROC correspondiente se presenta en la Figura 2.
 
<div align="center">
    <img src="https://github.com/user-attachments/assets/278d3b2e-96cb-4cb2-8dad-272798252b79" width="75%">
    <p><strong>Figura 1:</strong> Matriz de confusión para la clasificación de sujetos jóvenes adultos vs. mayores mediante regresión ridge en el RC-ESN.</p>
</div>

<div align="center">
    <table>
        <tr>
            <th>Clase</th>
            <th>Precisión</th>
            <th>Recall</th>
            <th>F1-score</th>
            <th>Soporte</th>
        </tr>
        <tr>
            <td>0</td>
            <td>0.67</td>
            <td>0.86</td>
            <td>0.75</td>
            <td>7</td>
        </tr>
        <tr>
            <td>1</td>
            <td>0.90</td>
            <td>0.75</td>
            <td>0.82</td>
            <td>12</td>
        </tr>
        <tr>
            <td><strong>Exactitud</strong></td>
            <td colspan="4" align="center">0.79</td>
        </tr>
        <tr>
            <td><strong>Promedio macro</strong></td>
            <td>0.78</td>
            <td>0.80</td>
            <td>0.78</td>
            <td>19</td>
        </tr>
        <tr>
            <td><strong>Promedio ponderado</strong></td>
            <td>0.81</td>
            <td>0.79</td>
            <td>0.79</td>
            <td>19</td>
        </tr>
    </table>
    <p><strong>Tabla 1:</strong> Informe de evaluación del modelo RC-ESN con readout MLP para la clasificación de sujetos entre jóvenes adultos y mayores.</p>
</div>


<div align="center">
    <img src="https://github.com/user-attachments/assets/aec290e5-5a09-4ef0-97cb-18f53e0ef37f" alt="Curva ROC para la clasificación de sujetos jóvenes adultos vs. mayores mediante regresión ridge en el RC-ESN" style="width: 75%;" />
    <p><strong>Figura 1:</strong> Curva ROC para la clasificación de sujetos jóvenes adultos vs. mayores mediante regresión ridge en el RC-ESN.</p>
</div>


Basándonos en los resultados obtenidos al emplear la capa de readout con el modelo Ridge en el RC-ESN para la clasificación de sujetos jóvenes adultos y mayores a partir de señales EEG, podemos concluir que el modelo es capaz de distinguir eficazmente entre estas categorías basado en las características extraídas de las señales cerebrales. Este enfoque combina la capacidad de representación del RC-ESN con la eficacia de la clasificación del modelo Ridge, mostrando promesas significativas para aplicaciones en neurociencia cognitiva y clínica.

### Readout: MLP (Multi-Layer Perceptron)

En este caso, configuramos el parámetro `readout_type` como `'mlp'`, lo que implica el uso de los siguientes parámetros asociados a esta capa de readout: `'mlp_num_epochs', 'mlp_batch_size', 'mlp_learning_rate', 'mlp_learning_rate_type', 'mlp_layout', 'mlp_w_l2'`.

Al igual que con el modelo de regresión ridge, logramos una clasificación efectiva con alta precisión (0.78%), incluso sin optimizar exhaustivamente los parámetros mencionados. Las Figuras \ref{fig:cm-real-mlp} y \ref{fig:roc-real-mlp} muestran la matriz de confusión y la curva ROC respectivamente, evidenciando métricas elevadas que indican la eficacia del modelo RC-ESN junto con MLP para discernir entre sujetos jóvenes adultos y mayores basándose en la dinámica temporal de las señales EEG.

 
<div align="center">
    <img src="https://github.com/user-attachments/assets/7d265317-5760-4de8-859a-77a8be5e0310" alt="Matriz de confusión para la clasificación mediante MLP en el RC-ESN de sujetos jóvenes adultos vs. mayores" style="width: 75%;" />
    <p><strong>Figura 1:</strong> Matriz de confusión para la clasificación mediante MLP en el RC-ESN de sujetos jóvenes adultos vs. mayores.</p>
</div>
<table align="center" style="width:75%">
  <tr>
    <th>Clase</th>
    <th>Precisión</th>
    <th>Recall</th>
    <th>F1-score</th>
    <th>Soporte</th>
  </tr>
  <tr>
    <td>0</td>
    <td>0.80</td>
    <td>0.57</td>
    <td>0.67</td>
    <td>7</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0.79</td>
    <td>0.92</td>
    <td>0.85</td>
    <td>12</td>
  </tr>
  <tr>
    <td><strong>Exactitud</strong></td>
    <td colspan="4" align="center">0.79</td>
  </tr>
  <tr>
    <td><strong>Promedio macro</strong></td>
    <td>0.79</td>
    <td>0.74</td>
    <td>0.76</td>
    <td>19</td>
  </tr>
  <tr>
    <td><strong>Promedio ponderado</strong></td>
    <td>0.79</td>
    <td>0.79</td>
    <td>0.78</td>
    <td>19</td>
  </tr>
</table>
<p align="center"><strong>Tabla 1:</strong> Informe de resultados del modelo RC-ESN con readout MLP para la clasificación de sujetos entre jóvenes adultos y mayores.</p>

 
<div style="text-align:center;">
  <img src="https://github.com/user-attachments/assets/ce4518c0-4a37-4394-a5ba-27d3b0359372" alt="Curva ROC para la clasificación mediante MLP en el RC-ESN de sujetos jóvenes adultos vs. mayores" style="width:75%;">
  <p><strong>Figura 1:</strong> Curva ROC para la clasificación mediante MLP en el RC-ESN de sujetos jóvenes adultos vs. mayores.</p>
</div>

Es fundamental destacar que la configuración de los parámetros de la capa de readout MLP desempeña un papel crucial en la mejora del rendimiento del modelo. Parámetros como `mlp_num_epochs` determinan la cantidad de épocas de entrenamiento, influenciando la capacidad de generalización del modelo. `mlp_batch_size` afecta la eficiencia del entrenamiento y la estabilidad de la convergencia, mientras que `mlp_learning_rate` y `mlp_learning_rate_type` son esenciales para ajustar el modelo a los datos. La arquitectura de la red (`mlp_layout`) y la regularización L2 (`mlp_w_l2`) también son decisivas para la captura de patrones complejos y la prevención del sobreajuste.

Estos resultados (Tabla \ref{tab:classification_report}) subrayan la eficacia del modelo RC-ESN con readout MLP para la clasificación de señales EEG de sujetos de diferentes grupos de edad. La precisión alcanzada y las métricas derivadas de la matriz de confusión (Figura \ref{fig:cm-real-mlp}) y la curva ROC (Figura \ref{fig:roc-real-mlp}) validan la robustez del enfoque propuesto, destacando su potencial en aplicaciones de neurociencia y medicina para diagnóstico y seguimiento de condiciones neurológicas.
