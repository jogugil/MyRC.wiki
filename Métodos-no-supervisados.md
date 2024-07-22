<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

Para este apartado, primero trabajaremos con todos los canales del EEG de cada sujeto. Posteriormente, repetiremos el modelo no supervisado con un dataset de canales filtrados para ver si mejora la distinción entre jóvenes adultos y mayores. Al igual que con los datos sintéticos, cargamos los datos reales ya procesados y calculamos la matriz de similitud a partir de los estados de salida del RC. Con esta matriz, probamos los métodos de clustering y evaluamos los resultados.

La matriz de similitud obtenida a partir de la salida del modelo RC-ESN se presenta en la figura 1. Observamos que se cumple una de las hipótesis iniciales, donde se distinguen dos agrupaciones claras en la diagonal correspondientes a jóvenes adultos y mayores. Además, se aprecia una mayor homogeneidad entre los mayores y una variabilidad más amplia en la actividad entre los jóvenes. Este hallazgo cuestiona la idea de la mayor plasticidad neuronal en los jóvenes, que genera diferencias en la actividad neuronal dentro de este grupo según sus actividades diarias y experiencias. Las posibles diferencias entre los mayores deberían atribuirse a los procesos de envejecimiento, aunque aún así muestran una mayor homogeneidad en comparación.

<div align="center">
    <img src="https://github.com/user-attachments/assets/f94217d3-99ae-403b-bb52-30e098c6aea3" width="65%">
<p><strong>Figura 1:</strong> Matriz de similitud de datos reales preprocesados y con eliminación de artefactos.</p>
</div>
 


La agrupación obtenida con Kmeans utilizando la salida del RC-ESN para estos datos reales se muestra en la figura 2, con un valor de precisión (accuracy) de 0.72 como se indica en la figura 3.

<div align="center">
    <img src="https://github.com/user-attachments/assets/8f8e535f-b0f4-43f8-bf2c-711862c0c2b4" width="65%">
<p><strong>Figura 2:</strong> Matriz de confusión de datos reales con eliminación de artefactos.</p>
</div>
 

<div align="center">
    <img src="https://github.com/user-attachments/assets/af9b879c-c054-43cd-9ecc-8ddcce8d92a2" width="75%">
<p><strong>Figura 3:</strong>  Métricas de agrupación de datos reales con eliminación de artefactos mediante Kmeans.</p>
</div>
 


El valor de 0.72 para la precisión (accuracy) en la agrupación de jóvenes y mayores utilizando la salida del modelo RC-ESN sugiere que este modelo es capaz de capturar patrones distintivos en la dinámica temporal de las series de EEG procesadas. Esta precisión indica que, en general, el modelo puede distinguir con una precisión razonable entre los patrones neuronales asociados con los grupos de jóvenes y mayores.

Esta capacidad es fundamental en aplicaciones de análisis de EEG, donde la identificación precisa de patrones neuronales puede ofrecer información crucial sobre las diferencias en la actividad cerebral entre grupos demográficos. Un valor de 0.74 refuerza la utilidad del modelo RC-ESN en la clasificación y agrupación de datos EEG, proporcionando una herramienta efectiva para investigaciones que buscan entender cómo varían los patrones neuronales con la edad.

Como mencionamos anteriormente, podemos trabajar con la representación interna obtenida mediante una regresión ridge para evaluar la importancia de los estados. En este caso, agrupamos a los sujetos según su actividad neuronal común. Observamos que, para los valores de los parámetros de configuración utilizados, el análisis mediante la representación interna no arrojó resultados tan favorables en el caso no supervisado, como se evidencia en la matriz de confusión (figura 4) y las métricas obtenidas, donde el máximo accuracy alcanzado fue de 0.60 (figura 5). Esto subraya la alta sensibilidad del modelo RC-ESN a los hiperparámetros, los cuales deben ajustarse adecuadamente para cada línea de investigación.

<div align="center">
    <img src="https://github.com/user-attachments/assets/7e859e27-3e11-495b-a0fe-5f39deb077ae" width="75%">
<p><strong>Figura 4:</strong>  Matriz de confusión de agrupamiento por Kmeans de la representación interna de los estados del RC-ESN por ridge.</p>
</div>
 


<div align="center">
    <img src="https://github.com/user-attachments/assets/7771ab74-760d-4601-a13e-2a46370f2840" width="75%">
<p><strong>Figura 5:</strong>  Métricas del agrupamiento por Kmeans para la representación interna de los estados del RC-ESN mediante ridge.</p>
</div>
 


Enfoquémonos ahora en los canales del hemisferio izquierdo del cerebro. Este enfoque es crucial debido a que en esta región se encuentran funciones cognitivas críticas que tienden a deteriorarse con el envejecimiento, como el lenguaje, la memoria verbal y habilidades numéricas. Estos aspectos son fundamentales para comprender el impacto del proceso de envejecimiento en la dinámica cerebral. A continuación, exploraremos los resultados obtenidos al analizar específicamente estos canales, buscando entender cómo la dinámica temporal de las series de EEG refleja cambios en estas capacidades cognitivas críticas.

En la matriz de similitud (figura 6) observamos una tendencia similar a la mencionada anteriormente. Se forman dos agrupamientos distintos en la diagonal: uno para los adultos jóvenes y otro para los adultos mayores. Sin embargo, la similitud entre los sujetos mayores es más homogénea que entre los sujetos jóvenes. Es importante destacar que en este caso la similitud es menor en comparación con la obtenida al considerar todos los canales de EEG. Esto puede explicarse ya que la dinámica temporal de la actividad cerebral es altamente compleja y puede involucrar interacciones complejas y no lineales entre diferentes regiones cerebrales. Al considerar todos los canales, se capturan estas interacciones de manera más completa, lo que podría resultar en una similitud más alta entre los sujetos.

<div align="center">
    <img src="https://github.com/user-attachments/assets/8271d87b-0471-4eb3-9f36-bc44441b9480" width="50%">
<p><strong>Figura 6:</strong> Matriz de similitud de los canales del hemisferio izquierdo.</p>
</div>
 

<div align="center">
    <img src="https://github.com/user-attachments/assets/54b6abae-cf5b-41ae-a8dc-cd093626d571" width="65%">
<p><strong>Figura 7:</strong> Matriz de confusión de agrupamiento mediante Kmeans para los estados internos de los canales del hemisferio izquierdo.</p>
</div>
 

Vemos también una alta precisión (figura 7) en la agrupación de este caso, lo cual era esperable dado que ya obteníamos una precisión aceptable con todos los canales. En la matriz de confusión (figura 8), observamos que en este caso la agrupación de los adultos jóvenes es mejor que la de los mayores. Esto podría explicarse por las diferencias en el proceso de envejecimiento entre los sujetos, que afectan la capacidad de generar patrones distintivos relacionados con la edad.

<div align="center">
    <img src="https://github.com/user-attachments/assets/47e14ef9-40e5-4f6f-be74-4e300c26aa9e" width="70%">
<p><strong>Figura 8:</strong> Métricas del agrupamiento de los estados RC-ESN de los canales del hemisferio izquierdo con Kmeans.</p>
</div>
 


Es importante mencionar que se han llevado a cabo muchas más pruebas de las que se muestran en esta memoria, las cuales pueden reproducirse utilizando los notebooks y scripts disponibles en el repositorio del proyecto en GitHub. Sin embargo, por motivos de simplicidad y claridad, hemos optado por presentar solo algunos ejemplos representativos. No obstante, es fundamental destacar que el verdadero objetivo del proyecto es la construcción del framework que facilita su utilización y la exploración de diversas líneas de investigación en el futuro, con sus respectivas opciones de configuración.

### Gráficos de recurrencia

Los resultados de las gráficas de recurrencia para los datos reales entre jóvenes y mayores se presentan en la figura 9. A partir de estos gráficos, se observan diferencias significativas. Los jóvenes adultos muestran gráficos de recurrencia más densos y oscuros en comparación con los mayores. Esta mayor densidad sugiere una actividad cerebral más coherente y regular en los jóvenes, reflejando patrones de actividad más uniformes y predecibles. En contraste, los gráficos de recurrencia de los mayores muestran menor densidad o mayor claridad, indicando una actividad cerebral más variable y menos predecible, con más cambios en los estados neuronales.

Estas diferencias pueden estar relacionadas con la complejidad y conectividad en las representaciones mentales y procesos cognitivos de los jóvenes. La mayor coherencia observada en los gráficos más oscuros de los jóvenes sugiere una mayor sincronización en la actividad neuronal, lo cual podría implicar una mayor eficiencia en la comunicación entre áreas cerebrales. Esto podría asociarse con procesos cognitivos más eficientes y una menor propensión a la distracción o desviación de la atención, en comparación con los mayores, cuya actividad cerebral muestra más variabilidad.

Estos hallazgos subrayan la importancia de considerar la edad como un factor crucial en la comprensión de cómo evolucionan y organizan los procesos cognitivos a lo largo de la vida. Esto puede traducirse en una mayor eficiencia para procesar información de manera rápida y precisa en los adultos jóvenes, así como en un mejor control motor para movimientos coordinados y precisos. Además, la estabilidad en los patrones de actividad cerebral puede influir en la estabilidad emocional y en la capacidad para regular las respuestas emocionales y comportamentales ante situaciones cambiantes. Asimismo, la regularidad en la actividad neuronal puede facilitar la comprensión y la adaptación a nuevos contextos y desafíos, contribuyendo a mantener una respuesta adaptativa y flexible.

<div align="center">
    <img src="https://github.com/user-attachments/assets/3f1e6f8a-43af-4029-8f3c-c43f67e249c9" width="50%">
<p><strong>Figura 9:</strong> Gráficas de recurrencia entre jóvenes y mayores.</p>
</div>
 


### Potencial de memoria

El resultado del potencial de memoria de los datos reales de jóvenes adultos y mayores se muestra en la figura 10. Se observa una variabilidad significativa en el potencial de memoria entre los grupos de jóvenes y mayores. Esta variabilidad se manifiesta en una mayor dispersión de los valores del potencial de memoria para los mayores, lo que sugiere una menor capacidad para retener y utilizar la información a lo largo del tiempo en comparación con los jóvenes.

<div align="center">
    <img src="https://github.com/user-attachments/assets/54437116-af99-4415-894d-693cde703c62" width="75%">
<p><strong>Figura 10:</strong> Potencial de memoria entre jóvenes y mayores.</p>
</div> 

