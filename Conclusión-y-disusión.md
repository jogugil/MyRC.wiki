<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

Tras el análisis y aplicación del modelo RC_ESN en el procesamiento de datos EEG de jóvenes adultos y mayores, se pueden extraer las siguientes conclusiones:

- **Robustez ante ruido:** El modelo RC_ESN demostró ser robusto ante la presencia de ruido en los datos EEG, lo cual es crucial dado el entorno variable y a menudo ruidoso de las mediciones cerebrales.
- **Obtención dinámica temporal de series temporales:** El RC_ESN permitió obtener de manera efectiva la dinámica temporal de las series temporales de datos EEG, capturando cambios y tendencias significativas a lo largo del tiempo.
- **No se necesita obtención de features (temporales/frecuenciales):** Una ventaja notable del RC_ESN es su capacidad para trabajar directamente con los datos crudos sin necesidad de extracción previa de características temporales o frecuenciales, simplificando así el proceso de análisis.
- **Menor capacidad computacional requerida:** Comparado con otros enfoques más complejos, el RC_ESN demostró requerir menos capacidad computacional, lo cual es beneficioso para aplicaciones en tiempo real o en sistemas con recursos limitados.
- **Facilidad de implementación:** La implementación del RC_ESN resultó relativamente sencilla y directa, lo cual facilita su adopción en diferentes contextos y por usuarios con distintos niveles de experiencia en procesamiento de señales EEG.
- **Gran sensibilidad ante valores de hiperparámetros:** Es importante destacar que el desempeño del RC_ESN está altamente influenciado por la configuración de sus hiperparámetros, lo cual requiere un ajuste cuidadoso para optimizar su rendimiento.
- **Dependencia del tipo de dato y características específicas:** El rendimiento del RC_ESN mostró ser sensible tanto al tipo de datos EEG utilizados como a las características específicas de los mismos, subrayando la importancia de adaptar el modelo a las particularidades del problema de estudio.

El modelo RC_ESN ofrece varias ventajas significativas para el procesamiento de datos EEG en diferentes grupos de edad, aunque es crucial considerar sus sensibilidades y requerimientos específicos para maximizar su eficacia en aplicaciones prácticas.

## Discusión

En línea con los resultados obtenidos, podemos ratificar que **aunque la configuración del modelo RC-ESN puede ser compleja, su capacidad para captar las dinámicas temporales de la actividad neuronal lo convierte en una herramienta valiosa para la investigación neurocientífica**. La utilización de algoritmos de búsqueda de valores óptimos, como los algoritmos genéticos o algoritmos basados en probabilidad bayesiana, permite mejorar las prestaciones del modelo RC-ESN, potenciando su aplicabilidad en diversos estudios.

A lo largo del trabajo, hemos observado puntos explicativos que **fortalecen las hipótesis y estudios propuestos por la neurociencia, desentrañando cómo el cerebro interactúa en las diferentes áreas y cómo el envejecimiento afecta la funcionalidad cognitiva**. En este sentido, se ha detectado una **menor plasticidad y actividad neuronal**, así como una **disminución de la funcionalidad cognitiva a medida que los sujetos envejecen**. Estas conclusiones se ratifican con las diferencias observadas en el potencial de memoria, donde dicho potencial es más homogéneo en los sujetos mayores y más variable en los jóvenes. Hay que recordar que **un potencial de memoria homogéneo en los mayores indica una reducción en la flexibilidad cognitiva, mientras que la variabilidad en los jóvenes refleja una mayor capacidad de adaptación y aprendizaje**.

Otro aspecto interesante se encuentra en las gráficas de recurrencia. Aunque las gráficas de recurrencia de los dos grupos de sujetos (jóvenes y mayores) aparecen densas, son más densas en los sujetos jóvenes que en los mayores. Tener gráficas de recurrencia densas significa que hay una mayor cantidad de patrones repetitivos en la actividad neuronal, lo cual es indicativo de una **mayor plasticidad y capacidad de formación de redes neuronales**. La menor densidad en los sujetos mayores sugiere una **reducción en la capacidad de formar y mantener estas redes**, alineándose con las conclusiones sobre la **disminución de la funcionalidad cognitiva y la menor plasticidad neuronal** observada en este grupo. Estas observaciones son consistentes con el **envejecimiento cerebral y su impacto en la actividad neuronal**.

En conjunto, **el uso del modelo RC-ESN no solo permite caracterizar y diferenciar patrones de actividad cerebral en función de la edad, sino que también ofrece insights sobre cómo estos patrones pueden influir en la función cognitiva y adaptativa a lo largo de la vida**. Estos hallazgos son cruciales para **entender el impacto del envejecimiento en el cerebro y abrir nuevas vías de investigación para mitigar sus efectos**.

**El desarrollo del framework abre varias líneas de investigación futuras**. Es necesario estudiar el impacto de la reducción de dimensionalidad en los estados internos para determinar su influencia en la precisión y eficiencia de los modelos. Además, es esencial identificar la representación interna más adecuada para cada problema, los canales de EEG que muestran mayor deterioro cognitivo con la edad, y los modelos de aprendizaje automático que mejor detectan las diferencias entre grupos. Optimizar estos aspectos podría mejorar la efectividad de las técnicas en entornos de rehabilitación cognitiva. Futuras investigaciones deben centrarse en optimizar los modelos, explorar sus aplicaciones en rehabilitación y envejecimiento, evaluar técnicas de reducción de dimensionalidad e identificar los mejores enfoques de aprendizaje automático, áreas prometedoras para avances en neurociencia y computación.

Aunque el uso del modelo RC-ESN tiene ventajas, presenta un aspecto negativo: la variabilidad en los puntos de aleatoriedad, tanto en la inicialización de los pesos internos del RC-ESN como en los modelos de aprendizaje automático utilizados para la clasificación o agrupación de los estados del RC-ESN. Esta variabilidad puede dificultar el logro de los objetivos propuestos. Para mitigar este problema, se pueden aplicar dos alternativas:

## 1. Configuración adecuada de los hiperparámetros:

### a. Densidad de la matriz de pesos internos (Internal Weight Matrix Density). Controla el número de conexiones no nulas dentro del reservorio.

La densidad afecta la estructura de la red interna. Una baja densidad introduce más aleatoriedad en la dinámica del reservorio, mientras que una alta densidad puede crear patrones más predecibles.

### b. Escala de los pesos internos (Spectral Radius): Es el valor máximo del radio espectral (el valor absoluto del mayor autovalor) de la matriz de pesos internos. Controla la estabilidad de las dinámicas del reservorio.

Un radio espectral cercano a 1 mantiene el equilibrio entre dinámicas caóticas y estables. Valores mayores tienden a amplificar la aleatoriedad en las transiciones de estados, afectando la memoria y capacidad de predicción.

### c. Distribución de los pesos internos (Distribution of Internal Weights): Define cómo se distribuyen los valores de los pesos internos, normalmente siguiendo distribuciones como la normal, uniforme, o incluso distribuciones específicas como la binomial.

La elección de la distribución afecta directamente la variabilidad de los pesos. Por ejemplo, una distribución normal centrada en cero genera pesos positivos y negativos balanceados, lo que añade un nivel de simetría y aleatoriedad a la red.

### d. Escala de los pesos de entrada (Input Scaling): Ajusta la magnitud de los pesos de la capa de entrada, escalando el impacto de los inputs en los nodos del reservorio.
Un escalado mayor puede aumentar la aleatoriedad en las respuestas de los nodos del reservorio, mientras que un escalado menor puede suavizar las dinámicas, haciendo al sistema menos sensible a las entradas.

### e. Bias de los nodos del reservorio: Es un término adicional agregado a los estados de los nodos que puede ser aleatorio o fijo.

Introducir un bias aleatorio a cada nodo del reservorio puede modificar las dinámicas internas, agregando una capa adicional de complejidad y variabilidad en la respuesta de la red.

### f. Distribución y rango de los pesos de entrada: Una distribución aleatoria, como la normal o uniforme, con un rango amplio, aumentará la diversidad de influencias iniciales en los nodos del reservorio.

Estos hiperparámetros deben ser cuidadosamente ajustados para balancear la complejidad y la capacidad de generalización del modelo.

## 2. Fijar la semilla de alestoriedad tanto en operaciones como en el uso de tensores. O por contra, se podría realiza un estudio de diferentes ejecuciones buscando la mejor inicialización tanto para lls pesos de la capabinterna como de entrada.

Otra estrategía sería utilizar mecanismos como algoritlos geneticos para lanoptimozación de la inicialización de losnpesos y los valores de los hiperparámetros y así una estructura la la dinámica interna del RC-ESN óptima.