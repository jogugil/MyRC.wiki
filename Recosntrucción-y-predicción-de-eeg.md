<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">


Con los estados internos obtenidos para cada sujeto al final del procesamiento del RC, reconstruiremos la señal resultante para cada canal del EEG de cada sujeto. Lo ideal es que las señales sean lo más parecidas posibles, demostrando que el RC es capaz de capturar la dinámica temporal de las series procesadas, logrando una reconstrucción muy similar. Es importante tener en cuenta que en los datos sintéticos hemos añadido ruido, y deseamos estudiar la robustez del RC ante dicho ruido.
 

Para reconstruir la señal de cada canal del EEG para cada sujeto, utilizamos los estados internos obtenidos del procesamiento del modelo RC. Idealmente, la señal reconstruida debe ser lo más similar posible a la señal original. Esto se puede expresar matemáticamente como minimizar la diferencia entre la señal reconstruida $\hat{S}(t)$ y la señal original $S(t)$. La diferencia se mide generalmente usando la raíz del error cuadrático medio (RMSE):

$$
\text{RMSE} = \sqrt{\frac{1}{N} \sum_{t=1}^N \left( S(t) - \hat{S}(t) \right)^2}
$$

donde $N$ es el número total de puntos en la señal.

**Predicción de Señales Futuras:**

Para la predicción de una porción futura de la señal, se divide la señal original en datos de entrenamiento $X_{\text{train}}$ y una porción a predecir $Y_{\text{true}}$. Usamos los datos de entrenamiento para entrenar un modelo de Machine Learning. La predicción $\hat{Y}$ de la porción futura se realiza utilizando el modelo entrenado. Matemáticamente, esto puede representarse como:

$$
\hat{Y} = f(X_{\text{train}})
$$

donde $f$ es el modelo entrenado y $\hat{Y}$ es la predicción.

**Regresión Ridge:**

Para la reconstrucción, utilizamos la regresión Ridge para ajustar el modelo a los datos. La regresión Ridge minimiza la siguiente función de costo:

$$
J(\theta) = \frac{1}{2} \sum_{i=1}^N \left( S(t_i) - \hat{S}(t_i) \right)^2 + \lambda \sum_{j=1}^M \theta_j^2
$$

donde $\lambda$ es el parámetro de regularización que controla la complejidad del modelo, $\theta$ son los parámetros del modelo, y $M$ es el número de parámetros.


Visualmente vemos que la reconstrucción es casi perfecta, viendo como la señal reconstruida se solapa con la original. En teoría, cuando usemos datos reales, y debido a la gran cantidad de ruido presente en los datos EEG y las interacciones entre canales (electrodos) del BCI, las señales al reconstruirse no deben ser del todo perfectas. Aunque en los datos sintéticos hemos introducido ruido, y dos procesos que simulan la dinámica temporal y la interacción entre canales, se pueden encontrar de forma rápida los hiperparámetros óptimos para obtener una predicción casi perfecta. En los casos de datos reales veremos que esta situación es idílica y tenemos muchísimos dolores de cabeza, primero para encontrar los hiperparámetros adecuados y segundo par obtener unos resultados tan óptimos 

<p align="center">
<img src="https://github.com/user-attachments/assets/7c78fae1-ed8b-48b7-a2c4-8129030e7ce6" alt="reconstrucción canales Sujeto 0">
</p>

**Evaluación de la Calidad:**

La calidad de la reconstrucción se evalúa visualmente y con métricas cuantitativas. La métrica RMSE se utiliza para medir la precisión de la reconstrucción, y la coherencia mide la correlación entre las señales reconstruidas y originales. Se espera que un RMSE bajo y una alta coherencia indiquen que el modelo RC ha capturado correctamente los patrones dinámicos de las señales temporales:

$$
\text{Coherencia} = \frac{\text{Cov}(S(t), \hat{S}(t))}{\sqrt{\text{Var}(S(t)) \text{Var}(\hat{S}(t))}}
$$

donde:
- $\text{Cov}(S(t), \hat{S}(t))$ es la covarianza entre las señales $S(t)$ y $\hat{S}(t)$.
- $\text{Var}(S(t))$ es la varianza de la señal original $S(t)$.
- $\text{Var}(\hat{S}(t)$ es la varianza de la señal reconstruida $\hat{S}(t)$.

Aunque vemos visualmente un solapamiento casi perfecto, utilizaremos una métrica para comparar series temporales como es la \textbf{coherencia}. La coherencia es una medida estadística que evalúa la relación lineal y la sincronización temporal entre dos series temporales. En el contexto del EEG (Electroencefalografía), aunque se suele aplicar para determinar la sincronización o relación lineal entre las señales de dos canales diferentes en un mismo EEG, lo cual es crucial para entender cómo diferentes regiones del cerebro están interactuando durante actividades cognitivas específicas. En nuestro caso la utilizaremos para comparar la señal original con la reconstruida y comprobar el porcentaje de fidelidad de la reconstrucción. Y por tanto, calcular la bondad del modelo RC\_ESN para obtener los patrones de las señales que permitan una reconstrucción y predicción óptima. La coherencia de los canales del EEG del sujeto seleccionado  se muestra en la  figura. 


<p align="center">
<img src="https://github.com/user-attachments/assets/50c245ee-5595-4d53-8194-1582000c41f1" alt="Matriz Coherencia para la reconstrucción de los datos sintéticos">
</p>
 

Vemos que la coherencia no llega a ser perfecta, esto se debe al ruido e interacciones entre los canales. Utilizaremos dicha métrica también para el caso de los datos reales.