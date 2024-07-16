<p>En este enfoque, desarrollamos un modelo de aprendizaje no supervisado utilizando la representación interna del modelo RC\_ESN para obtener clústers basados en los patrones de la dinámica temporal de las señales de EEG de cada sujeto. El objetivo es identificar clústers que agrupen a sujetos jóvenes adultos y mayores de manera homogénea.</p>

<p>Primero, calculamos la distancia coseno y representamos la matriz de similitud de la representación interna del RC para cada sujeto, como se muestra en la Figura <strong>Matriz Similitud representación interna del RC\_ESN</strong>:</p>

<div style="center">
    <img src="matriz_similitud_sinteticos_clust_image.png" alt="Matriz Similitud representación interna del RC\_ESN" style="width: 50%;"/>
</div>

<p>La matriz de similitud revela dos agrupamientos distintos a lo largo de la diagonal, separando claramente a los sujetos jóvenes adultos de los mayores. Esto indica que el modelo RC\_ESN es efectivo para distinguir las dinámicas temporales únicas entre estos grupos de edad.</p>

<p>Además de la visualización de la matriz de similitud, empleamos técnicas de clustering jerárquico y k-means para evaluar la capacidad del modelo de separar estos grupos, como se muestra en las Figuras <strong>Denograma del Clúster jerárquico</strong> y <strong>Matriz Confusión Resultados de clúster jerárquico sobre datos sintéticos</strong>:</p>

<div style="center">
    <img src="denogrma_sinteticos_jerarquico_clust_image.png" alt="Denograma del Clúster jerárquico para los datos EEG sintéticos" style="width: 50%;"/>
    <img src="confusion_matriz_sinteticos_Clust_image.png" alt="Matriz Confusión Resultados de clúster jerárquico sobre datos sintéticos" style="width: 50%;"/>
</div>

<p>Los resultados muestran una clasificación perfecta con precisión, recall y F1-score de 1.00 para ambas clases (jóvenes adultos y mayores), indicando una separación clara y efectiva de los grupos basada en las características de las señales EEG.</p>

<p>Además, utilizamos t-SNE para representar las dos componentes principales de los datos sintéticos y evaluamos la varianza explicada por estas componentes, como se muestra en la Figura <strong>Resultado T-SNE de datos sintéticos para las dos componentes</strong>:</p>

<div style="center">
    <img src="tsne_clust_sinteticos_imagen.png" alt="Resultado T-SNE de datos sintéticos para las dos componentes" style="width: 50%;"/>
</div>

<p>Con un Coeficiente de Silhouette promedio de 0.9275074, se evidencia que los clústers formados poseen una estructura interna cohesiva y están adecuadamente distanciados unos de otros en el espacio de características.</p>

<p>Para visualizar patrones distintivos entre jóvenes adultos y mayores capturados por la representación interna del modelo RC\_ESN, utilizamos gráficos de recurrencia como se muestra en la Figura <strong>Gráficos de recurrencia para los datos sintéticos</strong>:</p>

<div style="center">
    <img src="graf_recurrencia_image.png" alt="Gráficos de recurrencia para los datos sintéticos" style="width: 80%;"/>
</div>

<p>Observamos que los gráficos entre los sujetos de cada grupo son algo heterogéneos, lo que indica diferencias en la actividad neuronal entre los jóvenes y un envejecimiento variado entre los mayores. Estos resultados son fundamentales para nuestra investigación en datos reales, permitiendo identificar patrones de envejecimiento neuronal distintos.</p>

<p>Finalmente, calculamos el potencial de memoria de las representaciones de series temporales multivariadas para evaluar la capacidad de las representaciones para retener patrones a lo largo del tiempo, como se muestra en la Figura <strong>Potencial de memoria jóvenes vs mayores</strong>:</p>

<div style="center">
    <img src="potencial_memoria_imagen.png" alt="Potencial de memoria jóvenes vs mayores" style="width: 85%;"/>
</div>

<p>Estos análisis destacan cómo las diferencias en la memoria potencial reflejan características individuales y cambios generacionales en la actividad cerebral, ofreciendo perspectivas importantes sobre el envejecimiento cognitivo y la diversidad funcional del cerebro.</p>
