<!-- Enlace de vuelta al índice con una imagen, alineado a la derecha -->
<p align="right">
    <a href="https://github.com/jogugil/MyRC/wiki">
        <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr"> 

# ¿Qué es una relación Funcional?

Una relación funcional en el contexto de la neurociencia, y más específicamente en estudios con interfaces cerebro-computadora (BCI), se refiere a la manera en que diferentes regiones del cerebro interactúan y se coordinan para realizar funciones específicas. Estas relaciones funcionales se basan en la sincronización, coherencia o el acoplamiento de la actividad neuronal entre diferentes áreas del cerebro, indicando que estas regiones están trabajando juntas para realizar una tarea o función determinada.

Una relación funcional se puede determinar mediante diferentes caracteristicas:

- **Sincronización**: Cuando dos o más regiones cerebrales muestran patrones de actividad que se alinean temporalmente. Esto puede ser medido a través de la correlación de las señales eléctricas registradas por los electrodos de un BCI. La sincronización puede ser en frecuencias específicas (por ejemplo, ondas alfa, beta, gamma) y puede reflejar procesos como la atención, la memoria y el procesamiento sensorial.

- **Acoplamiento**: Se refiere a cómo la actividad en una región cerebral puede influir o estar influenciada por la actividad en otra región. Esto puede ser medido mediante análisis de causalidad como el análisis de Granger o la coherencia. El acoplamiento funcional puede ser direccional, indicando que una región cerebral está liderando o modulando la actividad de otra.

- **Conectividad Funcional**: Este término más amplio abarca todas las formas de interacciones funcionales entre regiones cerebrales. Puede ser evaluado a través de diferentes técnicas de análisis, incluyendo la correlación y la covarianza, así como métodos más complejos como la correlación cruzada, la coherencia espectral, y la descomposición en modos independientes (ICA).

Existen diferentes métodos o métricas para determinar esta relacion funcional:

- **Correlación**: Como se mencionó anteriormente, la correlación mide la relación lineal entre dos señales de electrodos. Una alta correlación sugiere que las regiones cerebrales asociadas están sincronizadas.

- **Covarianza**: Aunque más dependiente de la escala de las señales, la covarianza también puede indicar cómo varían conjuntamente las señales de los electrodos.

- **Coherencia**: Analiza la relación entre dos señales en el dominio de la frecuencia, proporcionando información sobre la sincronización en bandas de frecuencia específicas.

- **Análisis de Granger**: Evalúa la causalidad temporal entre dos señales, indicando si la actividad en una región cerebral puede predecir la actividad en otra.

## Ejemplos de Relaciones Funcionales

- **Relación entre áreas sensoriales y motoras**: Durante la ejecución de movimientos, las áreas motoras del cerebro (como la corteza motora) se sincronizan con áreas sensoriales (como la corteza somatosensorial) para coordinar la percepción y la acción.

- **Relación entre el hipocampo y la corteza prefrontal**: En tareas de memoria, el hipocampo (involucrado en la formación de nuevas memorias) muestra conectividad funcional con la corteza prefrontal (involucrada en funciones ejecutivas y toma de decisiones).

- **Redes de atención**:  La corteza parietal posterior y la corteza prefrontal dorsolateral pueden mostrar una alta sincronización durante tareas que requieren atención sostenida, reflejando su trabajo conjunto para mantener el enfoque en la tarea.

## Importancia de las Relaciones Funcionales

Entender las relaciones funcionales es crucial para varios campos:

- **Neurociencia cognitiva**: Para comprender cómo diferentes partes del cerebro colaboran para realizar funciones complejas como la memoria, la percepción y la toma de decisiones.

- **Medicina**: Para identificar disfunciones en la conectividad funcional en condiciones neurológicas y psiquiátricas, como la esquizofrenia, el Alzheimer y los trastornos del espectro autista.

- **BCI**: Para mejorar el diseño de sistemas que interpretan señales cerebrales y permiten el control de dispositivos externos, facilitando la comunicación y el control para personas con discapacidades.
 
# ¿Estudio de la Correlación vs Covarianza entre Electrodos en un BCI?

La correlación y la covarianza entre electrodos en un BCI (Brain-Computer Interface) son dos medidas estadísticas relacionadas pero distintas que pueden proporcionar información sobre la interconexión y la actividad entre regiones neuronales. Veamos cada una de ellas y qué tipo de información pueden ofrecer:

- **Correlación entre Electrodos**: La correlación mide la relación lineal entre dos señales. Es decir, comprueba la existencia de una conexiones funcional entre las diferentes regiones de estudio. Además, nos indica si existe una sincronización/desincronización entre dichas regiones. Por tanto, la correlación nos está indicando al relaciones estructurales entre las diferentes zonas cerebrales y la existencia de redes neuronales internas. Cada ren neuronal o relación estructural esta asociada a una función neuronal o varias. Es una medida adimensional que varía entre -1 y 1, donde:

  - **1** Una correlación perfecta positiva indica que cuando una señal aumenta, la otra también lo hace en la misma proporción. Una alta correlación positiva entre dos electrodos sugiere que las regiones cerebrales correspondientes están sincronizadas o presentan una actividad similar. Esto puede reflejar una conexión estructural subyacente, lo que sugiere que estas regiones participan conjuntamente en una o varias funciones neuronales, facilitando la circulación y ejecución de procesos funcionales en el cerebro. Es importante considerar que esta relación puede ser directa, es decir, ambas regiones se activan simultáneamente en respuesta a un mismo evento. Alternativamente, la relación puede ser causal, en la que la activación de una región desencadena la posterior activación de otra región con la que está conectada.


  - **-1** Una correlación perfecta negativa indica que cuando una señal aumenta, la otra disminuye de manera proporcional. En el contexto de la actividad cerebral, una correlación negativa sugiere que las dos regiones involucradas están funcionando de manera antagónica o desincronizada. Esto podría significar varias cosas:

       * 1. **Inhibición mutua**: Una región cerebral podría estar inhibiendo la actividad de la otra. Por ejemplo, si una región está activa, podría estar suprimiendo o regulando la actividad de la otra, lo que refleja una interacción funcional antagonista entre ambas.

       * 2. **Diferentes roles funcionales**: Las dos regiones podrían estar involucradas en funciones opuestas o complementarias. Mientras una región se activa para realizar una función específica, la otra podría desactivarse para permitir el enfoque en la primera tarea, lo que indicaría que no necesitan estar activas simultáneamente.

       * 3. **Desincronización**: La correlación negativa también puede reflejar que las dos regiones no están sincronizadas en sus actividades neuronales. Esto podría ser normal en algunos casos (cuando cada región procesa diferentes tipos de información o participa en tareas separadas), o podría señalar una disfunción si la sincronización es necesaria para una tarea particular.

       * 4. **Control de equilibrio**: En ciertos procesos neuronales, la correlación negativa puede ser una forma de control del equilibrio entre la activación y la inhibición en el cerebro, ayudando a mantener un funcionamiento regulado y evitando una sobrecarga de actividad en ciertas áreas.


  - **0** indica que no hay una relación lineal entre las señales. Una correlación cercana a cero indica que no hay una relación lineal clara entre las señales de los dos electrodos.

- **Covarianza entre Electrodos**: La covarianza mide cómo varían juntas dos señales. Es una medida de magnitud que puede tomar cualquier valor real y no está normalizada como la correlación. Si existe relación significativa entre las señales de los dos electrodos (**Variación conjunta**) puede darse una covarianza positiva (las señales tienden a aumentar juntas) que  refleja conexiones entre las regiones cerebrales, pero no necesariamente una conexión funcional directa. Mientras que una covarianza negativa indica que una señal tiende a aumentar cuando la otra disminuye. 
En este estudio debemos tener en cuenta la influencia de la escala de las señales. Señales con mayores magnitudes pueden mostrar una mayor covarianza incluso si la relación no es fuerte. Y por tanto, darnos información errónea, no necesariamente indica una relación lineal fuerte. Esto es importante. La covarianza está influenciada por la magnitud de las señales, lo que puede generar una mayor covarianza si las señales tienen una amplitud elevada, incluso si la relación no es fuerte. Esto puede llevar a interpretaciones equivocadas, ya que una alta covarianza no implica necesariamente una relación lineal fuerte o significativa.

Teniendo en cuenta lo anterior, podeos utilizar la **Correlación** cuando queramos verificar la fuerza y la dirección de la relación lineal entre las señales de dos electrodos, independiente de la escala de las señales. Mientras que usaríamos la **Covarianza** para identificar variaciones conjuntas sin normalizar las señales, pero es menos intuitiva para interpretar relaciones directas entre señales de diferente escala.

# ¿Por qué usar un procesamiento de señales EEG mediante Reservoir Computing y no quedarnos sólo con el estudio de Correlación & covarianza?

El estudio de la correlación y, por ende, de la relación funcional entre señales EEG y el procesamiento de señales EEG mediante un modelo de reservoir computing (RC) son dos enfoques distintos que sirven para diferentes propósitos y tienen metodologías diferentes. 

El estudio de la correlación y la relación funcional entre regiones cerebrales se centra en entender cómo se conectan y comunican diferentes áreas del cerebro, proporcionando una visión integral de la arquitectura funcional del cerebro. Este enfoque permite identificar patrones de actividad sincrónica o antagónica entre regiones, lo que puede revelar conexiones estructurales y funcionales significativas.

Por otro lado, el procesamiento de señales EEG mediante Reservoir Computing (RC) se orienta hacia aplicaciones prácticas específicas. RC utiliza técnicas avanzadas de aprendizaje automático para interpretar las señales EEG y aplicarlas en tareas concretas, como la predicción de estados cognitivos o el control de interfaces cerebrales.

Ambas metodologías son complementarias. El análisis de correlaciones y relaciones funcionales ofrece una base teórica para entender las conexiones cerebrales, mientras que RC aplica este conocimiento para resolver problemas prácticos y desarrollar aplicaciones innovadoras. Usadas en conjunto, estas metodologías proporcionan una comprensión más completa del funcionamiento cerebral y permiten aplicar esta comprensión de manera efectiva en aplicaciones prácticas.

## Estudio comparativo

- **Estudio de Correlación**: Se centra en entender cómo se relacionan las señales entre diferentes electrodos, reflejando la conectividad funcional entre regiones del cerebro. Nos iddentifica patrones de sincronización y acoplamiento entre las señales EEG. Se basa en el uso de métricas como la correlación, covarianza, coherencia y análisis de Granger para evaluar las relaciones entre señales. Estas métricas indican cómo las variaciones en una señal EEG pueden estar relacionadas con las variaciones en otra. Este tipo de estudio se suele aplicar en:

 + **Neurociencia Cognitiva**: Comprender la sincronización y acoplamiento funcional entre diferentes regiones cerebrales durante tareas cognitivas.
 + **Medicina**: Identificar alteraciones en la conectividad funcional en trastornos neurológicos y psiquiátricos.
 + **Investigación Básica**: Explorar los principios fundamentales de la conectividad cerebral y sus dinámicas.

- **Estudio de Procesamiento de señales EEG mediante Reservoir Computing**: Este etudio se centra en el hecho de procesar secuencias de datos temporales como las señales EEG para extraer información relevante para tareas específicas, como la clasificación de estados mentales, la predicción de eventos o el control de dispositivos en sistemas BCI. Se basa en el uso de una red recurrente con una arquitectura especial (reservoir) que consiste en una gran cantidad de neuronas conectadas aleatoriamente, donde las conexiones y pesos no se entrenan. El proceado por **Reservoir** transforma la señal de entrada en una alta dimensión, creando una representación rica en dinámicas temporal complejas. .  Este tipo de estudio se suele aplicar en:
 
 + **BCI**: Interpretar señales EEG y controlar dispositivos externos. RC es útil para tareas que requieren rápida adaptación a variaciones temporales en las señales EEG.
 + **Predicción Temporal**: Predecir eventos futuros basados en patrones temporales en las señales EEG.
 + **Clasificación**: Clasificar diferentes estados mentales o emocionales basados en las señales EEG.


## Ejemplos Prácticos

- **Estudio de Tareas Cognitivas**: Medir la correlación entre señales EEG de diferentes electrodos mientras un sujeto realiza una tarea de memoria para entender cómo se sincronizan las regiones cerebrales implicadas.

 
<div align="center">
    <img src="https://github.com/user-attachments/assets/59e2db1f-a1e3-4040-b6bd-0e88c714c40c" alt="Correlación Electrodos Sujeto Mayor" width="65%">
<p><strong>Figura 1:</strong>Correlación Electrodos jóven adulto.</p>
</div>
<div align="center">
    <img src="https://github.com/user-attachments/assets/b3902893-e283-441b-970a-faf0cd2fb04a" alt="Correlación Electrodos Sujeto Mayor" width="65%">
<p><strong>Figura 2:</strong> Correlación Electrodos Sujeto Mayor.</p>
</div>

Los análisis realizados muestran que se identifican más interacciones y relaciones entre electrodos/canales en sujetos jóvenes adultos que en sujetos mayores. Este hallazgo sugiere que la conectividad funcional en el cerebro, medida a través de las señales EEG, tiende a ser más robusta y compleja en individuos más jóvenes. En otras palabras, el cerebro de los jóvenes adultos parece mostrar una mayor cantidad de comunicación y coordinación entre diferentes regiones cerebrales en comparación con los adultos mayores. Esto puede reflejar una mayor plasticidad neuronal y una red de conectividad más activa en los jóvenes, lo cual es consistente con la literatura que indica que la conectividad cerebral puede disminuir con la edad. Estos resultados tienen implicaciones importantes para el diseño de interfaces cerebro-computadora (BCI) y otras tecnologías relacionadas, ya que pueden requerir ajustes para optimizar su funcionamiento en diferentes grupos etarios.

-**estudio de actividad neuronal en reposo**: se analizan las señales EEG de un sujeto mientras está en un estado de reposo sin realizar ninguna tarea específica. Este análisis permite identificar patrones de conectividad y actividad cerebral subyacente que están presentes en ausencia de estímulos externos o tareas cognitivas. Utilizando técnicas como el **Reservoir Computing (RC)**, se pueden captar las dinámicas temporales y no lineales de la actividad neuronal en reposo, proporcionando una visión detallada de la organización funcional del cerebro en este estado basal. Se puede realizar unm estudio comparativo de diferentes sujetos mediate la matriz de similitud que nos proporciona los estados internos del RC-ESN.
 
<div align="center">
    <img src="https://github.com/user-attachments/assets/a286ecda-6f01-46b9-af1d-eaaf4bdfd225" alt="Estudio de Actividad Neuronal en Reposo" width="65%">
<p><strong>Figura 3:</strong> Estudio de Actividad Neuronal en Reposo.</p>
</div>
El análisis de la actividad neuronal en reposo basado en los patrones de dinámica temporal, se identifica claramente dos grupos: jóvenes adultos y mayores, con los primeros mostrando una mayor heterogeneidad neuronal, lo que indica una conectividad más dinámica y eficiente, mientras que los mayores exhiben una similitud más homogénea en sus patrones de conectividad, reflejando una menor variabilidad y posiblemente una reducción de la eficiencia funcional. 
En los jóvenes adultos, la conectividad neuronal es más heterogénea debido a que el cerebro está influenciado por una amplia gama de experiencias individuales y contextos diferentes. Esto lleva a una variabilidad en la eficiencia de las interacciones neuronales, ya que las conexiones entre regiones cerebrales pueden diferir considerablemente entre individuos debido a sus experiencias y contextos únicos.
En contraste, los adultos mayores muestran una conectividad neuronal más homogénea, lo que refleja una eficiencia más uniforme en las interacciones neuronales. Esto puede ser resultado de una reducción general en la actividad funcional y la reorganización de las redes neuronales asociada con el envejecimiento, lo cual tiende a estabilizar los patrones de conectividad y reducir la variabilidad entre individuos.

- **Control de Prótesis**: Utilizar un modelo de RC para procesar señales EEG y generar comandos en tiempo real para controlar una prótesis robótica basada en las intenciones del usuario. 

- **Estados neuronales**:  Clasificar diferentes estados mentales, como relajación y concentración, a partir de señales EEG en tiempo real mediante el resultado del procesamiento del RC-ESN a las señales EEG de cada sujeto y el uso de un modelo de aprendizaje automatico supervisado como capa de readout.
