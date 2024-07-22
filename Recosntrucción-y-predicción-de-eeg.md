<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">


Con los estados internos obtenidos para cada sujeto al final del procesamiento del RC, reconstruiremos la señal resultante para cada canal del EEG de cada sujeto. Lo ideal es que las señales sean lo más parecidas posibles, demostrando que el RC es capaz de capturar la dinámica temporal de las series procesadas, logrando una reconstrucción muy similar. Es importante tener en cuenta que en los datos sintéticos hemos añadido ruido, y deseamos estudiar la robustez del RC ante dicho ruido.

Utilizaremos un procedimiento similar para calcular las predicciones de una porción futura de la señal. Para ello, predecimos el segmento temporal deseado, utilizando como valor Y la porción temporal de la señal original. Es decir, tomaremos una señal original de un cierto canal y la dividiremos en datos de entrenamiento y predicción. Con la parte de entrenamiento entrenaremos un modelo de Machine Learning, utilizando la porción de predicción como y\_true para la posterior predicción. 

Para reconstruir el EEG de cada sujeto, hemos optado por realizar una simple regresión Ridge. Una vez entrenado, con os parámetros que devuelve la regresión podemos reconstruir las señales de cada canal y con la función predict predicaremos la porción de señal original que hemos cortado para dicho cometido. 

Evaluaremos la calidad de la reconstrucción de manera visual, representando en una gráfica tanto la señal original como la señal reconstruida (Figura \ref{fig:recons-signal}). Posteriormente, utilizaremos el RMSE y la coherencia como métricas. Se espera un RMSE bajo y una alta coherencia en la reconstrucción, lo cual indicaría que el RC ha capturado correctamente los patrones dinámicos de las series temporales procesadas.

<img src="https://github.com/user-attachments/assets/7c78fae1-ed8b-48b7-a2c4-8129030e7ce6" alt="recoinstrucción canales Sujeto 0" width="26" height="26">
 
Visualmente vemos que la reconstrucción es casi perfecta, viendo como la señal reconstruida se solapa con la original. En teoría, cuando usemos datos reales, y debido a la gran cantidad de ruido presente en los datos EEG y las interacciones entre canales (electrodos) del BCI, las señales al reconstruirse no deben ser del todo perfectas. Aunque en los datos sintéticos hemos introducido ruido, y dos procesos que simulan la dinámica temporal y la interacción entre canales, se pueden encontrar de forma rápida los hiperparámetros óptimos para obtener una predicción casi perfecta. En los casos de datos reales veremos que esta situación es idílica y tenemos muchísimos dolores de cabeza, primero para encontrar los hiperparámetros adecuados y segundo par obtener unos resultados tan óptimos 

Aunque vemos visualmente un solapamiento casi perfecto (Figura \ref{fig:recons-signal}) , utilizaremos una métrica para comparar series temporales como es la \textbf{coherencia}. La coherencia es una medida estadística que evalúa la relación lineal y la sincronización temporal entre dos series temporales. En el contexto del EEG (Electroencefalografía), aunque se suele aplicar para determinar la sincronización o relación lineal entre las señales de dos canales diferentes en un mismo EEG, lo cual es crucial para entender cómo diferentes regiones del cerebro están interactuando durante actividades cognitivas específicas. En nuestro caso la utilizaremos para comparar la señal original con la reconstruida y comprobar el porcentaje de fidelidad de la reconstrucción. Y por tanto, calcular la bondad del modelo RC\_ESN para obtener los patrones de las señales que permitan una reconstrucción y predicción óptima. La coherencia de los canales del EEG del sujeto seleccionado  se muestra en la (Figura \ref{fig:coherencia}). 

\begin{figure}[H]
    \centering
    \includegraphics[width=0.5\linewidth]{matrix_coherencia_sinteticos_imagen.png}
    \caption{Matriz Coherencia para la reconstrucción de los datos sintéticos}
    \label{fig:coherencia}
\end{figure}

Vemos que la coherencia no llega a ser perfecta, esto se debe al ruido e interacciones entre los canales. Utilizaremos dicha métrica también para el caso de los datos reales.