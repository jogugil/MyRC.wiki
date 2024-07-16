<p>Como mencionamos anteriormente, vamos a reconstruir las señales EEG de cada sujeto utilizando los estados internos obtenidos al final del procesamiento del RC. El objetivo es demostrar que el RC es capaz de capturar la dinámica temporal de las series procesadas, incluso frente al ruido añadido en los datos sintéticos.</p>

<p>Para reconstruir el EEG de cada sujeto, empleamos una regresión Ridge. Posteriormente, evaluamos la calidad de la reconstrucción visualmente y con métricas como el RMSE y la coherencia. La Figura <strong>Reconstrucción señales del EEG del sujeto 0</strong> muestra un ejemplo visual de la reconstrucción.</p>

<div style="text-align: center;">
    <img src="Reconstruc_Sint_image.png" alt="Reconstrucción señales del EEG del sujeto 0" style="width: 50%;"/>
</div>

<p>Visualmente observamos un solapamiento casi perfecto entre la señal original y la reconstruida. Esto es un buen indicio de que el RC ha capturado adecuadamente los patrones dinámicos de las señales EEG.</p>

<p>En los datos sintéticos, donde hemos introducido ruido y simulado interacciones entre canales, es esperable obtener reconstrucciones casi perfectas. Sin embargo, en datos reales, debido al ruido inherente y las complejas interacciones entre los canales del EEG, esperamos más desafíos tanto en la búsqueda de hiperparámetros óptimos como en la calidad de la reconstrucción.</p>

<p>Además de la evaluación visual, utilizaremos la coherencia como métrica para comparar la fidelidad de la reconstrucción. La coherencia evalúa la relación lineal y la sincronización temporal entre dos series temporales, lo cual es crucial para entender las interacciones entre diferentes regiones del cerebro.</p>

<div style="text-align: center;">
    <img src="matrix_coherencia_sinteticos_imagen.png" alt="Matriz Coherencia para la reconstrucción de los datos sintéticos" style="width: 50%;"/>
</div>

<p>Observamos que la coherencia no es perfecta, lo cual es esperable debido al ruido y las interacciones entre canales. Esta métrica nos permite cuantificar la bondad del modelo RC-ESN en la captura de patrones que facilitan una reconstrucción precisa y una predicción efectiva de las señales EEG.</p>
